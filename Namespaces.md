There are no namespaces in LM.
Instead, LM emphasizes the concept of "punning" variables and types to disambiguate collisions.

### Function Punning

Ad-hoc Polymorphism, implemented with the [PunC](https://github.com/andrew-johnson-4/PunCalculus) inference rules, is responsible for choosing which function to apply.

```
mov := λ(: src Imm64)(: tgt Register64). asm!( 'mov \s src , \s tgt \n );

mov := λ(: src Imm64/0)(: tgt Register64). asm!( 'xor \s tgt , \s tgt \n );
```

This code declares two similar `mov` functions.
The type system is then responsible for selecting a candidate.

### Type Punning