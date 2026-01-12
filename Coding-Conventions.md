There are a few conventions used internally for compiler development and tacitly endorsed for community usage.
Some of these are quite unique and may seem foreign or strange.

### Library Card System

LM is designed from the ground up to work well with diff based version control mechanisms such as `git`.
A Library Card System is a community development coordination system where each file is only permitted to be checked out by N users at a time.
This helps prevent merge conflicts and coordinate development that occurs over shared code fragments.

### Index Header Files

An Index is a normal header file that contains only `import` statements.
An Index can be used to group functionality into "packages" despite packages not being an explicit language feature in LM.
Examples of Indexes in the compiler would be `LIB/default.lm` or `LIB/default-minimal.lm`.

### Unit Files

A Unit File is an LM program fragment that defines an individual globally bound term such as a function.
If each function definition is given its own separate file then diff version control may work better than otherwise.
Proper usage of both the Library Card System and Unit Files will prevent 100% of merge conflicts.

### Full Words > Abbreviations

Full descriptive language is preferred over abbreviations whenever possible: `TypeContext` instead of `TContext`.

### Plural > Singular

Singular noun form is preferred over plural form: `mk-thing` instead of `mk-things`.

### Simple Present Tense, Base Form

Simple present tense is preferred over other verb tenses: `write, read, identify, normalize`.

Verbs should not be conjugated for function and method names: `sort` instead of `sorted`.

### Methods > Functions

Only use functions when a new *thing* is created; if the *thing* is being manipulated then use a method.

### Constructors

Constructors use functional language naming conventions `mk-thing`.

### Data Structures Are Private

Internal data structures should never be exposed directly through the API.

### To Each His Own Convention

LM Core is for compiling code.
LM Core is not for enforcing coding standards.
There is a plugin system in LM to add additional lint steps; please use these, but don't ask for your convention to become core.
If it doesn't affect the meaning of code, then it doesn't belong in core.

### Everything Is A Function (λ)

The Lambda Calculus is cool because it can do literally anything with only function terms.
The Lambda Mountain project aims to extend this design philosophy to the entire development stack.

### No Function Should Do More Than ~8 Things (☶)

Punning is cool and powerful, but also potentially disorienting and duplicitous.

### Symbols Reserved for Placeholders in Tests etc.

The single letter type names A-Z should never be used in standard libraries.
Similarly the single letter identifier names a-z should never be used in an exported namespace.

### Switching Types Is Context Switching

In the hashtable library there is a `.lookup` method that takes a key and a default value.
There is also a `[]` indexing operation that returns a `Maybe` type.
The `.lookup` method is a very simple function that just calls `.get-or` on the result of `[]` key access.

The reason that this method exists is to avoid the concept of `Maybe` entirely.
Mentally it is easier to think about just `Hashtable -> key` than to introduce the conept of `Hashtable -> Maybe -> key`.

The reason that types are a heavy concept in LSTS is that they are not just a single type but an entire namespace.
So mentally loading `Maybe` loads all of its methods too.
* `Maybe<t>`
* `.get-or : (t?, t) -> t;`
* `.get-or-panic : t? -> t;`
* ...

### Prefer Methods Before Adverbs When Possible

```
(a and b).sigmoid
```

is better than

```
a and b @sigmoid
```

because elaborators should only be used as a last resort.