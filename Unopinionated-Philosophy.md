λ☶ is a fragment assembler.
As such, you as a user are enabled to generate whatever binary file you want.
This tool exists to transform data from the provided input to a desired output.
The language exists to enable transformation, not judge implementation.


### Bootstrap Features Exist to Enable the Compiler Functionality

Some features are considered "untouchable" to never be removed entirely.
These features are required by the internal compiler infrastructure and can't really be removed without crippling the tool itself.
These features have no runtime cost.
They are only exposed at compile time.

### Libraries Exist to Support Common Transformations

The most opinionated that λ☶ will ever be is to decide what libraries to support and encourage.
Our process is entirely metrics driven and whenever possible we try to quantify opinions.
Patterns of code manipulation are only said to be desirable or undesirable when compared against some metric.
If you disagree with any design decision, please try to quantify it.
This helps move the discussion forward.