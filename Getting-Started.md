# Installation

Download the source.
Compile and install it.

```sh
git clone https://github.com/andrew-johnson-4/-.git
cd ./-
sudo make install
```

# Hello World

In a file `hello_world.lm` put a main function

```λ☶
main := (
   print-s 'hello_world
);
```

Compile `hello_world` from a shell

```λ☶
lambda_mountain -o hello_world hello_world.lm
```

Run the result

```λ☶
./hello_world
[stdout] hello_world
```