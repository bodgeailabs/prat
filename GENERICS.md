# Generics and composition

A generic function describes a relationship between types. A contract
says which operations a value must support. Composition lets us build
new behaviour by putting existing values to work together.

## A function that works for any element type

```prat
fn first[T](items: List[T]) -> Maybe[T] {
    return items.get(0)
}

const number = first([10, 20])
const name = first(["Sam", "Jo"])
const missing = first[String]([])
```

The compiler can work out `T` from the elements in the first two calls.
The result types are `Maybe[Int]` and `Maybe[String]`. The third call
supplies `String` explicitly because the empty list gives no clues.
It returns `None`.

A call like `const answer = first([])` deserves a precise diagnostic.
The compiler should name the unknown element type and show where to
supply it. The proposed alternative is a result annotation, as in
`const answer: Maybe[Int] = first([])`.

## Carrying a type through a page of results

The same square brackets work on structs and on [enums such as
`Maybe[T]`](SYNTAX.md#optional-values).

```prat
struct Page[T] {
    items: List[T]
    next: Maybe[String]
}

fn first_on_page[T](page: Page[T]) -> Maybe[T] {
    return first(page.items)
}
```

Passing a `Page[User]` gives back a `Maybe[User]`. A `Page[Thread]`
gives back a `Maybe[Thread]`. Both use a string cursor. Only the
element type varies.
