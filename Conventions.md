There are a few conventions used internally for compiler development and tacitly endorsed for community usage.
Some of these are quite unique and may seem foreign or strange.

### Library Card System

LM is designed from the ground up to work well with diff based version control mechanisms such as `git`.
A Library Card System is a community development coordination system where each file is only permitted to be checked out by N users at a time.
This helps prevent merge conflicts and coordinate development that occurs over shared code fragments.

### Index Header Files