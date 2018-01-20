## High level goals

I'm working on Rio for multiple reasons. One is because other languages don't provide what I want:

- Fast compiling
- Native execution
- Low-level coding support
- Very C friendly, ideally C++ friendly
- No GC
- Modern ownership, borrow, and move semantics
- Liberal license
- Small standard library
- Generics
- Syntax that I don't hate

Non-goals:

- Perfect memory safety
- Perfect type safety

Unsure:

- What kind of macro story?


## Reddit discussion

https://www.reddit.com/r/ProgrammingLanguages/comments/7q8m4m/systems_language_that_compiles_fast_and_has_no_gc/


## Could-be contenders

### Ada (GNAT)

Open:

- How's the compile speed?
- What's the memory management story here?


### C

Cons:

- No good lifecycle management
- No generics


### C#

Cons:

- Has GC


### C++

Pros:

- Easy C interop

Cons:

- Compiles slow
- Unwieldy, with almost no safety help


### Carp

Cons:

- Lisp syntax
- Early in development

Workarounds:

- What would it be like to build a different syntax on Carp?


### Cone


### Crystal

Cons:

- Compiles slow
- Has GC


### D

Pros:

- Compiles fast
- Option for GC-less

Open:

- How is the current state for managing memory without GC?


### Epoch


### Free Pascal

Pros:

- I've heard it compiles fast

Open:

- What's the memory management story?


### Go

Pros:

- Compiles fast

Cons:

- Has GC
- No generics


### Haskell


### Jai

Cons:

- Not available publicly
- No memory management story


### Kai


### Kitten


### Kotlin Native

Cons:

- Has reference counting for now
- No indication of plans for ownership models


### Nim

Pros:

- Compiles fast
- Compiles through C

Cons:

- Has GC
- Uses indentation for blocks

Workarounds:

- Hack to support explicit block ends? (The already have flexible naming conventions ...)
- Hack to avoid GC and give other ownership semantics?


### Oberon


### OCaml


### Odin


### Pony


### Rust

Cons:

- Compiles slow
- Lifetimes too hard to get right

Workarounds:

- Maybe non-lexical lifetimes with help some


### Vala

Pros:

- Well-defined meanings in C

Cons:

- Reference counted
- Tied to GObject


### Terra


### Zig
