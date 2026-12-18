# Operators and expressions

The [CPU monitor](SYNTAX.md#functions-blocks-and-returns) can describe
its two display states in one line.

```prat
fn status(load: Float, limit: Float = 0.9) -> String {
    return "busy" if load >= limit else "normal"
}

assert_equal(status(0.90), "busy")
assert_equal(status(0.85), "normal")
assert_equal(status(0.85, limit=0.80), "busy")
```

## Choosing a value

Write `value if condition else alternative`. Evaluate the condition
first, then evaluate only the selected expression. Both branches must
fit the expected result type. The `else` is required.

The whole expression supplies one value to `return`. The same expression
can initialise a binding. A function that produces a result still needs
an explicit `return`. Use ordinary braced blocks when a branch needs
several statements.

## Combining conditions

Use `and`, `or` and `not` with `Bool` values. For example, the monitor
might suppress alerts during maintenance.

```prat
fn should_alert(load: Float, limit: Float, muted: Bool) -> Bool {
    return load >= limit and not muted
}

assert(should_alert(0.95, 0.90, false))
assert(not should_alert(0.95, 0.90, true))
```

Evaluate the left operand first. A false left operand settles `and`.
A true left operand settles `or`. In either case, skip the right operand
entirely, including any calls it contains.

```prat
fn may_register(registration_open: Bool, has_invite: fn() -> Bool) -> Bool {
    return registration_open or has_invite()
}
```

With open registration, the invite check never runs. A callback that
returns `Bool | StoreError` would need [explicit error handling](EFFECTS.md#explicit-returns-and-local-handling)
before its result could serve as a condition.

**Proposed condition rule.** Require a `Bool` everywhere a condition is
expected. Write `if count > 0` to test a count. Use [`match`](SYNTAX.md#optional-values)
to inspect a `Maybe`. This keeps `None` distinct from `Some(false)`.

## Arithmetic

Division follows the operand types. With two integers, `/` gives an
integer quotient. Convert both operands to `Float` for a fraction.

```prat
const busy = 3
const total = 4
assert_equal(busy / total, 0)
assert_equal(Float(busy) / Float(total), 0.75)
```

The conversion belongs before the division. `Float(busy / total)`
produces `0.0` because the integer division already discarded the
fraction. A [CPU load](SYNTAX.md#functions-blocks-and-returns) needs
the fractional result.

**Proposed arithmetic rules.** Use `+`, `-` and `*` for addition,
subtraction and multiplication. Use `%` for integer remainder. Truncate
integer division towards zero, so `-7 / 3` gives `-2` and `-7 % 3`
gives `-1`. Require an explicit conversion when mixing an integer
variable with a floating-point variable. A literal can take its
[type from context](SYNTAX.md#everyday-types).

Write `count += 1` to update a `let`. The update follows the same
arithmetic rules as `count = count + 1`. Assignment is a statement.

### What happens when arithmetic can fail?

**Open question.** The monitor has already collected two tick counts.
It wants a whole percentage for a terminal display. Three busy ticks
out of four should give `75`. The order of operations matters.

```prat
error LoadError {
    NoTicks
    InvalidSample
    ScaleOverflow
}

fn busy_percent(busy: U64, total: U64) -> U64 | LoadError {
    if total == 0 {
        return NoTicks
    }
    if busy > total {
        return InvalidSample
    }

    const scaled = busy * 100
    if scaled is Overflow {
        return ScaleOverflow
    }
    return scaled / total
}
```

This sketch tries **typed arithmetic errors**. Under this proposal
`busy * 100` can produce `U64 | Overflow`. The explicit return handles
the error locally. The earlier guard proves `total` is non-zero, so
unsigned division on the final line has a plain `U64` result. The
[elapsed time calculation](EFFECTS.md#declaring-error-values) already
guards its unsigned subtraction in a similar way.

| Busy ticks | Total ticks | Result in this sketch |
| --- | --- | --- |
| `3` | `4` | `75` |
| `0` | `0` | `NoTicks` |
| `5` | `4` | `InvalidSample` |
| `200000000000000000` | `200000000000000000` | `ScaleOverflow` even though the mathematical answer is `100` |

Dividing first loses the fraction in `3 / 4`. Multiplying first can
exceed `U64`. A wider intermediate could avoid the overflow but would
still leave us with the general language question.

An alternative is to spell the fallible operation `checked_mul(busy, 100)`
and keep the same `if scaled is Overflow` branch. With that design,
ordinary arithmetic could stop the program on overflow or division by
zero. That makes a missed check a runtime failure.

### What the same rule costs in a loop

The [streaming filter](SYNTAX.md#local-bindings) currently writes
`count += 1`. A stream has no known upper bound. If an unchecked
increment could produce an error value, the filter could use this
longer form to leave the old count intact on failure.

```prat
fn count_errors(records: Records) -> Int | Overflow {
    let count = 0
    for record in records {
        if record.level == "error" {
            const next = count + 1
            if next is Overflow {
                return next
            }
            count = next
        }
    }
    return count
}
```

Here `Overflow` stands for a proposed arithmetic error type. The typed
design makes the failure visible in the signature. It also needs a
predictable rule for when a guard removes an error from the result type.
Changing compiler optimisation settings must never change which programs
type-check. Both designs remain open.

## Comparing values

Use `==` and `!=` for equality, and `<`, `<=`, `>` and `>=` for ordering.
Use [`is`](SYNTAX.md#unions-and-type-narrowing) to test the type of a
value. A single `=` in `if level = "error"` is a mistake. The compiler
should suggest `==`.

```prat
const first = UserId(42)
const second = UserId(42)
assert(first == second)
assert(first != UserId(43))
```

The [distinct ID types](SYNTAX.md#distinct-domain-types) matter here.
Reject `first == OrderId(42)` and `first == 42` at compile time.
Returning `false` would hide a mix-up in the caller.

**Proposed equality rules.** Compare ordinary values of the same type.
Compare lists and arrays in order, sets by membership and maps by their
key-value pairs. Structs compare field by field. Enum values must have
the same variant and equal payloads. Each part must support equality.
Function values and resource handles have no general equality operator.
Ordering is a separate operation. Being able to compare two IDs for
equality gives no reason to sort them by their backing integers.

## String interpolation

Put the value to display between braces in a double-quoted string.
The [greeting](SYNTAX.md#immediate-and-deferred-calls) uses `"{name}"`.
The monitor can format a whole line the same way.

```prat
fn summary(core: Int, load: Float) -> String {
    const state = status(load)
    return "CPU {core} is {state}"
}

assert_equal(summary(2, 0.95), "CPU 2 is busy")
```

**Proposed first version.** Allow names and field access such as
`"{user.name}"`. Write `"{{name}}"` to display the literal text `{name}`.
Keep calculations and calls on their own lines, as with `status(load)`
above. A request to display an unsupported type should point to the
placeholder and suggest choosing a field or formatting the value first.

## Reading a mixed expression

**Proposed precedence**, from tightest to loosest, follows the examples
above.

| Level | Operators |
| --- | --- |
| Calls and field access | `f(x)`, `user.name` |
| Numeric sign | unary `-` |
| Multiplication and division | `*`, `/`, `%` |
| Addition and subtraction | `+`, `-` |
| Comparisons and type tests | `==`, `!=`, `<`, `<=`, `>`, `>=`, `is` |
| Logical negation | `not` |
| Conjunction | `and` |
| Disjunction | `or` |
| Conditional expression | `value if condition else alternative` |

Arithmetic at the same level groups left to right. Write `a < b and b < c`
for two comparisons. Use parentheses to make a different grouping clear.
For example, `not (muted or paused)` requires both flags to be false.
