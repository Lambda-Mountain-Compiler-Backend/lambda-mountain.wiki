<img src="https://raw.githubusercontent.com/andrew-johnson-4/-/main/DOBY.jpg" height=200 title="Doby being a prototypical ass.">

# λ☶

λ☶ (pronounced Lambda Mountain) is a compiler backend.
It is a typed fragment assembler, which means it *could* generate machine code, but right now the only backend targets GNU Assembler.

### Dependencies
* [PunC](https://github.com/andrew-johnson-4/PunCalculus) provides a Term System
* [Relog](https://github.com/andrew-johnson-4/InPlace) provides a Type System

### Syntax

```
this-is-an-untyped-binding := λx y z. (x z) (y z)

this-is-a-typed-binding := λ(: x X)(: y Y)(: z Z). (XYZ x y z)
```

### Fragments

```
::yield-assembly := λprogram. (
   .global _start     \n
   .text              \n
   _start:            \n
   \t mov $0, %rdi    \n  # set exit status to 0
   \t mov $60, %rax   \n  # system call 60 is exit
   \t syscall         \n  # invoke operating system
);
```