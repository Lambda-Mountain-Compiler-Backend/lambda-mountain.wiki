The LM community aims to be inclusive, but not smothering or over-bearing.
When you are ready to interact with the larger community, here are some guidelines to set you up for success.

### Respect Each Other And Each Others Time

LM is a loosely knit community.
In such a diverse community it is important to set expectations to prevent us from wasting each others time.
The most important resource in the LM community is the community members.
Please try to be respectful of others and expect others to be respectful of you.

### Fair Interactions

LM Core aims to create an environment where all stakeholders can build and thrive.

LM aims to provide a compiler backend that addresses the NxM problem of language frontends vs language backends.
The LM project is written in LSTS, but we try to avoid favoritism towards that language.
Similarly the LM project currently depends on an ANSI C backend and Posix APIs, but we try to limit the effect of those dependencies.
LM aims to be nothing more than a __fast__ __well-typed__ macro assembler built on top of the logic of __System F<: with Specialization__.

When proposing to add support for a new frontend or a new backend, please consider:
* who is going to write the new plugin?
* who is going to maintain the new plugin?
* does the plugin even need to be hosted inside the LM Core project? (can it live in an independent project?)
* does the plugin require a code-commitment as to how things are structured inside LM Core?
* what LM features does the plugin depend on?
* what LM libraries does the plugin depend on?

When moving forward with a new plugin:
* make sure that there are regression tests that cover the feature and library dependencies
* make sure that you only use [approved internal APIs](https://github.com/Lambda-Mountain-Compiler-Backend/lambda-mountain/wiki/Internal-Compiler-API)
   * if it isn't approved, then it isn't stable

### Code > Commentary

In order to encourage a developer mindset, sometimes collaborators may be asked to provide a working example of a proposed feature or change.
These "development" branches may potentially fail or be rejected during further discussion; that is OK.

For example, an early development change considered using only SmartStrings inside the compiler instead of CStrings.
This had an unexpectedly severe negative performance impact, so the changes were abandoned.
This outcome was not foreseeable until the code was already written.

The "Code > Commentary" principle is intended to prevent language designers from becoming detached from reality,
which can easily happen if we are not careful.

### "Personal Canon" Standardization

Instead of deferring to one specific source of authority to determine what is or is not standards compliant, LM encourages a "personal canon" approach.
When considering whether something is standard, ask yourself whether it should be, and then go with that determination.
The community "standard" exists explicitly to support the *widest* variety of personal canons.

### No Fiefdoms

Once an organization starts to grow past a certain modest size, it is natural for hierarchies to start to form.
Some take this opportunity to create an elevated position for themselves with "serfs" below them to do the actual work.
LM attempts to reject these power structures, and will give equal authority to all contributors.
That said, this is a chaotic project, and equal authority might not amount to much.

### Lock-Free Community Building

"It is easier to ask for forgiveness than it is to ask for permission."

From the ground up we are building a community that empowers every member to work productively without significant oversight.
We are committed to this principle, so if you feel that at any point you would like to bypass established protocols: go for it.
Core community members should always try to take supportive roles, and leadership as necessary, but never bossy micromanagement.
