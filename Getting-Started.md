# Requirements

A Linux x86-64 computer or virtual machine is required to compile with LM.

# Installation

Download the source.
Compile and install it.

```sh
git clone https://github.com/andrew-johnson-4/lambda-mountain.git
cd lambda-mountain
sudo make install
```

# Hello World

In a file `hello_world.lsts` put a main function

```λ☶
import LIB/default.lm;

print("hello world");
```

Compile `hello_world` from a shell

```λ☶
lm hello_world.lsts -o hello_world.c 
cc hello_world.c -o hello_world 
```

Run the result

```λ☶
./hello_world
[stdout] hello_world
```