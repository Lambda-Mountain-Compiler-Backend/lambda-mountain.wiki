There are no namespaces in LM.
Instead, LM emphasizes the concept of "punning" variables and types to disambiguate collisions.

### Function Punning

```
mov := λ(: src Imm64)(: tgt Register64). asm!( 'mov \s src , \s tgt \n );

mov := λ(: src Imm64/0)(: tgt Register64). asm!( 'xor \s tgt , \s tgt \n );
```

This code declares two similar `mov` functions.
The type system is then responsible for selecting a candidate.

### Type Punning