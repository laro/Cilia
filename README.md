---
permalink: /
description: "Cilia: A C++-based programming language with simplified syntax, CamelCase stdlib, RAII, and templates. Documentation, examples, and comparisons."
---

<span class="float-left-75px">
  <img src="assets/images/CiliaLogo.svg" alt="Cilia Logo" width="75">
</span>

# Cilia
<p class="subtitle">Programming Language</p>

This is a collection of ideas for a programming language that is **based on C++**, but with
- **CamelCase Style**  
I'd like to have the standard library roughly in the style of Swift, Java/Kotlin, JavaScript/TypeScript, or [**Qt**](https://wiki.qt.io/Qt_Coding_Style). In addition to being my personal favourite, this could also attract many developers currently using those languages.
- **Simplified Syntax**  
Many of C++'s shortcomings stem from the fact that it inherited from C or that backwards compatibility with existing code must be guaranteed. Cilia can call into C++ (and vice versa[^1]), but is a separate language, so its _syntax_ does not need to be backwards compatible with C++.

Furthermore it is a collection of – in my opinion – quite obvious ideas. And mostly taken from other programming languages, of course.

[^1]: Only when using a compiler that supports both C++ and Cilia, of course.

> **Note**  
> Currently it is more of a **wish list**, a "thought experiment".  
> But a transpiler seems to be feasible (like Herb Sutter is doing it with Cpp2).
> In the long run one could imagine a Cilia parser/frontend, producing an AST for the common backend of an existing C++ compiler (like clang).


## Cilia by Example

- Types
    - `Int`, `Int32`, `Int64`, `Float`
- Variables
    - `Int n = 42`
    - `var n = 42`
    - `const n = 42`
    - `String[] words`
    - `Matrix<Float> M(1000, 2000, 0.0)`
    - `ContactInfo[String] contactInfoForID`
- Functions
    - `func multiply(Int a, b) -> Int { return a * b }`
    - `func print(ContactInfo a) { ... }`
    - `func concat(String a, b) -> String { return a + b }`
- Loops
    - `for i in 1..10 { ... }`
    - `for i in 0..<words.size() { ... }`
    - `for i in [5, 7, 11, 13] { ... }`
    - `for word in words { ... }`

Corresponding code for [C++](/comparison/cpp/), [Cpp2](/comparison/cpp2/), [Carbon](/comparison/carbon/), etc. is given separately.

Also see example code for [Matrix Multiply](/examples/matrix-multiply/), [Sieve of Eratosthenes](/examples/sieve-of-eratosthenes/), [QuickSort](/examples/quicksort/), and [FizzBuzz](/examples/fizzbuzz/).


## C++ with a New Syntax

Cilia is mainly a new syntax for C++, so it has the same core features:
- compiled to machine code,
- high performance & low-level control,
- statically typed,
- object-oriented (with classes, inheritance, polymorphism),
- generic programming (with templates, concepts),
- memory & resource management with [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) & smart pointers (instead of garbage collection),
- exceptions, const correctness,
- compile-time computation, coroutines, static reflection.

> **Note**  
> So in Cilia everything is as in C++, unless stated otherwise
> on these pages. Cilia by design mainly changes the syntax
> ("syntactic sugar"), not the internal mechanisms.


## CamelCase Style

Roughly in the style of Qt and Java (or JavaScript, TypeScript, Kotlin, Swift).

- All types and **classes** in **UpperCamelCase** (AKA PascalCase).
    - `Bool`, `Int`, `Int32`, `UInt`, `BigInt`, `Float`
    - `String`, `Array`, `Map`, `ForwardList`, `UnorderedMap`, `ValueType`

- **Variables**/instances/objects in **lowerCamelCase**
    - `Int i`
    - `String word`
    - `String[] words`
    - `ContactInfo[String] contactInfoForID`
    - Feel free to bend/break this rule, e.g. name matrices as `Matrix M, R, L`

- **Functions** in **lowerCamelCase**
    - `str.findFirstOf(...)`
    - `arr.shrinkToFit()`
    - `Thread.hardwareConcurrency()`

- **Global constants** in **UpperCamelCase**.
    - `Pi`, `SpeedOfLight`, `Euler` (feel free to bend/break this rule, e.g. define a constant `const e = Euler`)
    - Constant-like keywords
        - `True`, `False`
        - `NullPtr`
        - `NaN`, `Infinity`
    - But keep _local_ constants in lowerCamelCase:  
        - `const Int lastIndex = 100` instead of ~~`const Int LastIndex = 100`~~

- Namespaces fully lowercase
    - `cilia`
    - `cilia::gui`, `cilia::cli`
    - `cilia::linalg`, `cilia::geometry`
    - Helps to differentiate between classes and namespaces.


### Acronyms and Initialisms

Commonly all-uppercase acronyms and initialisms (e.g. `ID`, `IO`, `HTTP`, `XML`, `RGB`) follow [Swift-style capitalization](https://www.swift.org/documentation/api-design-guidelines/#general-conventions).

In UpperCamelCase, acronyms remain fully uppercase:
- `UserID`, `IOStream`, `HTTPResponse`, `XMLWriter`, `RGBColor`

In lowerCamelCase, acronyms at the beginning of a name are fully lowercase, while acronyms elsewhere remain fully uppercase:
- `userID`, `ioStream`, `httpResponse`, `xmlWriter`, `rgbColor`  
- `sendHTTP()`, `saveXML()`, `saveRGB()`

> **Note**  
> I just can't stand "Id"[^2], "Io"[^3], or "Rgba".  
> So kudos to Swift for bringing back this classic C++ style. Fashion repeats itself.

[^2]: Unless referring to Freud's psychoanalytic concept of ['id, ego and superego'](https://en.wikipedia.org/wiki/Id,_ego_and_superego).
[^3]: Unless referring to Jupiter's moon [Io](https://en.wikipedia.org/wiki/Io_(moon)).


## Simplifications

### Const Reference as Default Parameter Passing

`multiply(Image img, Float factor, Float constant)` passes the img as const reference.


### Simpler `for`-Loop Syntax

`for i in 1..10 { ... }` instead of `for (int i = 1; i <= 10; ++i) { ... }`.


### Simpler/Clearer Keywords

C++ has a "tradition" of complicated names, keywords or reuse of keywords, simply as to avoid compatibility problems with old code, which may have used one of the new keywords as name (of a variable, function, class, or namespace). Cilia uses simpler, clearer keywords.

Cilia has
- `var` instead of ~~`auto`~~ in variable declarations
- `func` instead of ~~`auto`~~ in function declarations
- `type` instead of ~~`typename`~~
- `await` instead of ~~`co_await`~~
- `yield` instead of ~~`co_yield`~~
- `return` instead of ~~`co_return`~~

<!-- -->
- `Int` instead of `int`, `long`/`long long`, `size_t`, `ssize_t`/`ptrdiff_t`
- `Int32` instead of `int32_t` or `qint32`


### Avoiding Keywords ~~`typename`~~ or ~~`template`~~

No ~~`typename`~~/`type` or ~~`template`~~ disambiguators are needed for dependent names in [templates](/advanced/templates/).


### Short Smart Pointer Syntax

`T+` instead of `std::unique_ptr<T>`, `T^` instead of `std::shared_ptr<T>`, `T-` instead of `std::weak_ptr<T>`.


### No Trailing Semicolons

For better readability.  
When we are at it, after a quick look at Python, Kotlin, Swift, JavaScript, Julia.
- Typically a statement or expression ends with the end of a line.
- Multiline expressions:
    - Explicitly via `\` at end of line,
        - there is no whitespace after this continuation backslash allowed
        - (as in Python).
    - Up to closing of `(...)` or `[...]`
        - (also as in Python).
- Multiple expressions in a single line _are_ separated by semicolon.  
  `x += offset; y += offset`
- Only in REPL:
    - Trailing semicolon used to suppress evaluation output,  
      as in Matlab, Python, Julia.
    - See [cling](https://root.cern/cling/)
