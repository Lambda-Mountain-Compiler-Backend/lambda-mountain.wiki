If you want to write a plugin for LM, then it may be necessary to interface with compiler objects.
These APIs presented here are stable and will be supported by their nominal type signature.

If something is not present here in the type signature, then it may not be stable.
For example, destructuring types used in these functions may be unstable.

# Apply

Simple function application can be fairly complicated when considering all of the various inference rules present in the type system.
The "apply" set of functions take function types and argument types to produce return types, providing a unified interface for inference.

```
let apply(functions-type: Type, arguments-type: Type): Type;
```

# Type Constructors

Ground types have short-hand constructors.

```
let t1(tag: CString, p1: Type): Type;
let t2(tag: CString, p1: Type, p2: Type): Type;
let t3(tag: CString, p1: Type, p2: Type, p3: Type): Type;
```

# Type Normalization

Types have a normal form with minimal inferrable information, and a denormal form with maximal inferrable information.

```
let normalize(tt: Type): Type;
let denormalize(tt: Type): Type;
```