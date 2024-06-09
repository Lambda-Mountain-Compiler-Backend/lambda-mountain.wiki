## Lambda Calculus

## Simply Typed Lambda Calculus

## System F

## System F<:

## System F<: with Specialization

Specialization adds the ability to pun (overload) functions onto the same identifier.
Then, when applied, punned functions are "narrowed as necessary" to decide which function to apply.
This resolution happens entirely at compile time.

$$abstraction \quad \frac{\Gamma \vdash a:A \quad \Gamma \vdash b:B \quad \Gamma \vdash x:X \quad \Gamma \vdash y:Y \quad λ⟨a.b⟩⟨x.y⟩}{\Gamma \vdash λ⟨a.b⟩⟨x.y⟩:(A \to B) + (X \to Y)}$$

$$application \quad \frac{\Gamma \vdash f:(A \to B) + (C \to D) + (X \to Y) \quad \Gamma \vdash x:A + X \quad f(x)}{\Gamma \vdash f(x):B + Y}$$