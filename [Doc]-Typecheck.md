`typecheck.lm` stores typechecking algorithms and utility functions.

### `typecheck-implies`

`typecheck-implies` accepts two types.
The function will return True if the left type implies the right type.

### `typecheck-slot`

`typecheck-slot` accepts a type and a slot tag.
The function will return the slotted tag case from any plural types if the slot is present.
If the slotted tag is not present, then the original type is returned unmodified.

### `typecheck`

The `typecheck` function accepts a program AST and will infer associated Types for each Term in the program.

### `typecheck-lookup`

The `typecheck-lookup` function will return the associated Type for any Term.
This function should only be called after typechecking has been completed.

### `typecheck-sizeof`

The `typecheck-sizeof` will return the size of a Type if the Type is Sized.

### `typecheck-is-cyclical`

The `typecheck-is-cyclical` function returns True if a Type contains itself in its definition body.

### `with-representation`

The `with-representation` convenience function guesses an appropriate representation for a type and returns the new compound type.

### `without-representation`

The `without-representation` convenience function removes representation specifiers from a type.

### `with-size`

The `with-size` convenience function infers sizes for a type and returns the new compound type.

### `without-size`

The `without-size` convenience function removes size information from a type.

### `with-normal`

The `with-normal` convenience function removes representation and size from a type.
The result is a type that nominally represents the most granular equivalence class available in the compiler.