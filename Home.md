<img src="https://raw.githubusercontent.com/andrew-johnson-4/-/main/DOBY.jpg" height=200 title="Doby being a prototypical ass.">

# λ☶

λ☶ (pronounced Lambda Mountain) is a compiler backend.
It is a typed fragment assembler, which means it *could* generate machine code, but right now the only backend targets GNU Assembler.

### Syntax

```
this-is-an-untyped-binding := λx y z. (x z) (y z)

this-is-a-typed-binding := λ(: x X)(: y Y)(: z Z). (XYZ x y z)
```

### Fragments

```
f := λ. (
   function_start: \n
   \t cmp %rax, %rbx \n
   \t je function_end \n
   \t inc %rax \n
   \t jmp function_start \n
   function_end: \n
   \t ret \n
);
```