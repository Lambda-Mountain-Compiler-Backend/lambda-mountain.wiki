The LM community aims to be inclusive, but not smothering or over-bearing.
When you are ready to interact with the larger community, here are some guidelines to set you up for success.

### Fair Interactions

LM aims to provide a compiler backend that addresses the NxM problem of language frontends vs language backends.
The LM project is written in LM and LSTS, but we try to avoid favoritism towards those languages.
Similarly the LM project currently depends on an ANSI C backend, but we try to limit the effect of those dependencies.
LM aims to be nothing more than a __fast__ __well-typed__ macro assembler built on top of the logic of __System F<: with Specialization__.

When proposing to add support for a new frontend or a new backend, please consider:
* who is going to write the new plugin?
* who is going to maintain the new plugin?
* does the plugin even need to be hosted inside the LM Core project? (independence and self-reliance are positive virtues)
* does the plugin require a code-commitment as to how things are structured inside LM Core?
* what LM features does the plugin depend on?
* what LM libraries does the plugin depend on?

When moving forward with a new plugin:
* make sure that there are regression tests that cover the feature and library dependencies

The goal of these specific conventions is to prevent us from wasting each others time.
The most important resource in the LM community is the community members.
Please try to be respectful of others and expect others to be respectful of you.
