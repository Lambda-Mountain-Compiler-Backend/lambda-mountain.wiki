In a file hello_world.lm put a main function

```λ☶
main := (
   print-s hello_world
);
```

Compile hello_world from a shell

```λ☶
lambda_mountain -o hello_world hello_world.lm
```

Run the result

```λ☶
./hello_world
[stdout] hello_world
```