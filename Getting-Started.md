# Installation

LM is currently working towards a bootstrap release. Until then [Rust and Cargo](https://doc.rust-lang.org/cargo/getting-started/installation.html) are required.

After installing Rust, LM can be installed with

```sh
cargo install lambda_mountain
```

# Hello World

In a file `hello_world.lm` put a main function

```λ☶
main := (
   print-s hello_world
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