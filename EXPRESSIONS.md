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
