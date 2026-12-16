# The Prat philosophy

We want writing fast, safe software to feel as straightforward as writing a
script. We take our cues from Python for readability, Rust for safety and
native performance, and Effect for making failures and dependencies part of
a function's contract.

**You should be able to start with a few lines of Prat and stay in Prat
when the job gets difficult.**

These are design goals. We'll use them to judge language proposals as we
work towards a specification.

## Three programs we ought to be able to write

**An HTTP API.** Register a user, store their details and send a welcome
email. It should be easy to read the steps in order. It should be just as
easy to spot the awkward case where the database write succeeds and the
email fails. The caller needs to know the account exists before it decides
what to retry.

**A CPU monitor.** Read counters from the operating system, take samples
at regular intervals and update a terminal. We should be able to control
how much memory each sample uses, test the timing without waiting for a
real clock and leave the terminal in good order when the user quits.

**A rewrite of `jq`.** Parse a query, read JSON from a pipe and write the
results as they become available. A filter that selects one field from
each record should be able to process a stream much larger than memory.
A query that sorts the entire input should make the extra cost apparent.

All three are ordinary Prat programs. If one needs a second language to do
its interesting work, we have more designing to do.

## Write for the reader

Someone familiar with Python should be able to follow the main path through
a Prat program on first reading. Favour a small set of consistent rules,
ordinary function calls and a clear order of execution. A loop is a perfectly
respectable way to get something done.

Give people useful ways to model a problem. An order ID and a user ID may
both fit in an integer, but passing one in place of the other should be a
mistake the compiler can catch. Once we've checked that an email address is
valid, its type should carry that fact for the rest of its journey.

**Infer what's local. Be explicit about what others rely on.** We want
static typing with few annotations. The compiler should infer types
and effects wherever it can. At a public boundary, it should
check the implementation against a declared contract. Editing a private
helper shouldn't silently change what callers must provide or handle.

## Make consequences part of the contract

For any function, a reader should be able to ask the compiler four questions.

| Question | For a function that samples CPU counters |
| --- | --- |
| What goes in? | The processor to sample |
| What comes back? | A timestamped snapshot of its counters |
| How can it fail? | The processor has gone offline or access was denied |
| What does it need to do its work? | Read access to the counters and a clock |

Effects belong in the language. The compiler should track interactions with
the outside world through every layer of calls. Expected failures have types,
so a caller can handle some and explicitly return the rest.

**Dependency injection belongs to application code.** Developers can pass
arguments, group dependencies in structs, use a library or choose another
approach. Prat checks the types and tracks external effects. Choosing
implementations and managing their lifetimes is up to the application.

That gives us a useful way to divide up the monitor. Sampling needs access
to the machine. Calculating utilisation from two snapshots is arithmetic.
Displaying the result needs a terminal. We should be able to test the
arithmetic with two values and run the whole monitor against a simulated
clock, recorded counters and an in-memory display.

Code that the compiler can't check, such as a call into a foreign library,
needs a clearly marked boundary. A reader should know where the compiler's
guarantees end and what they're being asked to trust.

## Make the safe path the easy one

Start with immutable values and make mutation deliberate. Represent missing
data explicitly. When a value can take several forms, help the programmer
account for every case. Check what we can at compile time and keep necessary
runtime checks when a proof depends on data we haven't seen yet.

**Ordinary data has [value semantics](OWNERSHIP.md).** If you assign a
list to a second name and edit it, the original stays the same. The
rule holds even for a list inside a struct. The compiler manages the
storage needed to make that true.

Safe Prat should rule out dangling references, use-after-free and data
races. A ten-line script deserves the same guarantees as a database.

**Every task has an owner.** With [structured concurrency](CONCURRENCY.md#structured-concurrency),
a parent waits for its children to finish and clean up before it can
finish itself. Cancellation travels down the task tree. Files, sockets
and other resources should be released on every way out, including
failure and cancellation.

## Let the programmer account for the cost

We aim for Rust-class performance, ahead-of-time native compilation and
no mandatory tracing garbage collector. A command-line filter that reads
one record at a time shouldn't have to ship a task scheduler.

Start with the clearest version of a program. When measurements show a
problem, it should be possible to find allocations, copies and blocking
operations, then take control of storage, data layout or scheduling where
it matters. The rest of the program should still read the same way.

A streaming JSON filter might keep a small field from a large record.
The field must keep its value as the filter reads the next record. The
tools should show whether keeping it copied bytes or kept a whole
buffer alive, so the developer can account for the memory cost.

## Give humans and agents the same facts

Human developers and AI agents should be able to inspect, change and verify
a Prat program using the same compiler. An editor, a terminal and an agent
should agree about what a change means.

Suppose an agent adds a network call to the CPU monitor. A reviewer should
be able to trace the new requirement from the public contract to the call
that introduced it. The agent should get the same explanation as structured
data, with a stable diagnostic identifier and precise source locations. Both
should be able to recheck the affected code quickly.

Distinguish what the compiler can prove, what it thinks might happen and
what a particular run measured. A possible allocation and a million
allocations in yesterday's benchmark are different pieces of information.

Diagnostics should explain the problem plainly and suggest a way forward.
We've already called the language Prat. There's no need to call the
programmer one.

## How we decide

When two designs compete, try them on the same small piece of real work.
Read the happy path, introduce a failure, then change a dependency or make
the input a hundred times bigger.

- Can a new reader still tell what happens and in what order?
- Can the compiler explain what changed for callers?
- Does the easy version preserve safety as the program grows?
- Can we see the cost and take control of it where necessary?
- Can a person and an agent independently verify the change?

If both designs pass, take the one with fewer rules to remember.
