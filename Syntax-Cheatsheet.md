# Values

# Destructuring Left-Hand-Side Syntax

Destructuring Lists

```
match a {
   [] => print("List is empty");
   [ 1.. 2.. ] => print("List has two elements: 1 and 2")
   [ 1.. 2.. _] => print("List starts with two elements: 1 and 2")
}
```