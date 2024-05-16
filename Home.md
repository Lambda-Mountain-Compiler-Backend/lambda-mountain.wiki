<a href="https://github.com/andrew-johnson-4/-/wiki#mascot"> <img src="https://raw.githubusercontent.com/andrew-johnson-4/-/main/DOBY.jpg" height=200 title="Doby being a prototypical ass."> </a>

# λ☶

λ☶ (pronounced Lambda Mountain) is a compiler backend. It is a typed fragment assembler which means it generates machine object files or GNU Assembly.

Right now development is focused towards
* interoperability
* performance
* ergonomics

There is also a [Bootstrap Book](https://github.com/andrew-johnson-4/BootstrapBook) that explains the compiler internals in great detail.

### [Getting Started](https://github.com/andrew-johnson-4/-/wiki/Getting-Started)
* [Requirements](https://github.com/andrew-johnson-4/-/wiki/Getting-Started#requirements)
* [Installation](https://github.com/andrew-johnson-4/-/wiki/Getting-Started#installation)
* [Hello World](https://github.com/andrew-johnson-4/-/wiki/Getting-Started#hello-world)

### Core Concepts
#### [Unopinionated Philosophy](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy)
* [Bootstrap Features](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy#bootstrap-features-exist-to-enable-the-compiler-functionality)
* [Library Features](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy#libraries-exist-to-support-common-transformations)
* [No Hidden Layers](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy#no-hidden-layers)
* [Principle of Nominal Trust](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy#principle-of-nominal-trust)
* [Platform Support](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy#platform-support)
* [Language Standards](https://github.com/andrew-johnson-4/-/wiki/Unopinionated-Philosophy#standards)
* [Security](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Unopinionated-Philosophy#security)
#### [Declaring a Function](https://github.com/andrew-johnson-4/-/wiki/Declaring-a-Function)
* [Desugared Functions](https://github.com/andrew-johnson-4/-/wiki/Declaring-a-Function#desugared-functions)
* [Sugared Functions](https://github.com/andrew-johnson-4/-/wiki/Declaring-a-Function#desugared-functions)
#### [S-Expressions](https://github.com/andrew-johnson-4/-/wiki/S-Expressions)
* [Nil](https://github.com/andrew-johnson-4/-/wiki/S-Expressions#nil)
* [Atoms](https://github.com/andrew-johnson-4/-/wiki/S-Expressions#atoms)
* [Cons Cells](https://github.com/andrew-johnson-4/-/wiki/S-Expressions#cons-cells)
#### [Control Flow](https://github.com/andrew-johnson-4/-/wiki/Control-Flow)
* [If Statements](https://github.com/andrew-johnson-4/-/wiki/Control-Flow#if-statements)
* [Pattern Matching](https://github.com/andrew-johnson-4/-/wiki/Control-Flow#pattern-matching)
* [While Loop](https://github.com/andrew-johnson-4/-/wiki/Control-Flow#while-loop)
#### [Primitive Functions](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions)
* [Equality Comparison](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#eq-equality-comparison)
* [Boolean Negation](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#not-negation-operator)
* [Head of Cell](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#head-cons-operator)
* [Tail of Cell](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#tail-cons-operator)
* [Clone into Atom](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#clone-rope-data-operator)
* [Iterate over Atoms](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#foreach-atom-iteration-operator)
* [Iterate over Characters](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#foreach-char-iteration-operator)
* [Include an Asset File](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#include-file-packaging-directive)
* [Load a File](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#load-file-file-system-system-call)
* [Write to a File](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#write-file-file-system-system-call)
* [Get Argument Vector](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#argv-get-argument-vector)
* [Convert Integer to String](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#dump-i-integer-to-string-conversion)
* [Increment Integer](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#inc-integer-increment)
* [Decrement Integer](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#dec-integer-decrement)
* [Print S-Expression](https://github.com/andrew-johnson-4/-/wiki/Primitive-Functions#print-s-output-function)
#### [Fragments](https://github.com/andrew-johnson-4/-/wiki/Fragments)
* [Declaring a Fragment Type](https://github.com/andrew-johnson-4/-/wiki/Fragments#declaring-a-fragment-type)
#### [Types](https://github.com/andrew-johnson-4/-/wiki/Types)
* [Function Types](https://github.com/andrew-johnson-4/-/wiki/Types#function-types)
* Data Types
#### [Namespaces](https://github.com/andrew-johnson-4/-/wiki/Namespaces)
* [Function Punning](https://github.com/andrew-johnson-4/-/wiki/Namespaces#function-punning)
* [Type Punning](https://github.com/andrew-johnson-4/-/wiki/Namespaces#type-punning)
#### [Equivalence Classes](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Equivalence-Classes)
* [Operations on Classes](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Equivalence-Classes#operations-on-classes)
* [Classes of Types](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Equivalence-Classes#operations-on-classes)
* [Classes of Code Representation](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Equivalence-Classes#classes-of-code-representation)
* [Classes of Data Representation](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Equivalence-Classes#classes-of-data-representation)
* Representation Pinning for Foreign-Function Interfaces
#### [Metrics and Objective Functions](https://github.com/andrew-johnson-4/-/wiki/Metrics-and-Objective-Functions)
* [What is a Metric?](https://github.com/andrew-johnson-4/-/wiki/Metrics-and-Objective-Functions#what-is-a-metric)
* [One Expression, Multiple Metrics](https://github.com/andrew-johnson-4/-/wiki/Metrics-and-Objective-Functions#one-expression-multiple-metrics)
* [Objectives are Goals to be Minimized](https://github.com/andrew-johnson-4/-/wiki/Metrics-and-Objective-Functions#objectives-are-goals-to-be-minimized)
* [Selecting a Representation from a Class](https://github.com/andrew-johnson-4/-/wiki/Metrics-and-Objective-Functions#selecting-a-representation-from-a-class)
#### [Optimizations](https://github.com/andrew-johnson-4/-/wiki/Optimizations)
* [Unused Value Elimination](https://github.com/andrew-johnson-4/-/wiki/Optimizations#unused-value-elimination)
* [Tail Block Pattern](https://github.com/andrew-johnson-4/-/wiki/Optimizations#tail-block-pattern)
#### [Versions and Release Train Schedule](https://github.com/andrew-johnson-4/-/wiki/Compiler-Versions-and-Release-Schedule)
* [Bootstrap Compiler](https://github.com/andrew-johnson-4/-/wiki/Compiler-Versions-and-Release-Schedule#bootstrap-compiler)
* [Production Compiler](https://github.com/andrew-johnson-4/-/wiki/Compiler-Versions-and-Release-Schedule#production-compiler)
* [Release Schedule](https://github.com/andrew-johnson-4/-/wiki/Compiler-Versions-and-Release-Schedule#release-schedule)
* [Semantic Versioning](https://github.com/andrew-johnson-4/-/wiki/Compiler-Versions-and-Release-Schedule#semantic-versioning)
#### [Irregular Syntax](https://github.com/andrew-johnson-4/-/wiki/Irregular-Syntax)
* [Globally Bound Identifiers](https://github.com/andrew-johnson-4/-/wiki/Irregular-Syntax#globally-bound-identifiers)
* [Function Application](https://github.com/andrew-johnson-4/-/wiki/Irregular-Syntax#sometimes-application-is-cons-construction)
#### [Internal Compiler Concepts](https://github.com/andrew-johnson-4/-/wiki/Internal-Compiler-Concepts)
* [eval-soft](https://github.com/andrew-johnson-4/-/wiki/Internal-Compiler-Concepts#eval-soft)
* [eval-hard](https://github.com/andrew-johnson-4/-/wiki/Internal-Compiler-Concepts#eval-hard)
#### [Data Representation](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Data-Representation)
* [Storage Schemes](https://github.com/andrew-johnson-4/lambda-mountain/wiki/Data-Representation#storage-schemes)
#### [Scope of Project](https://github.com/andrew-johnson-4/-/wiki/Scope-of-Project)
* [Role in Larger Build Processes](https://github.com/andrew-johnson-4/-/wiki/Scope-of-Project#role-in-larger-build-processes)


### Mascot

Doby was a donkey that refused to cross a bridge on the way back from a camping trek.
He was left for dead in the rough wilderness with winter approaching.
Somehow he survived the whole winter under that bridge and was discovered by the game warden the next year.