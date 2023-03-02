## Definition
Is a mechanism by which a program written in one, usually an [interpreted](https://en.wikipedia.org/wiki/Interpreted_(programming_languages)) (scripted), [programming language](https://en.wikipedia.org/wiki/Programming_language) that can call routines or make use of services written or compiled in another one.\
More on Source: https://en.wikipedia.org/wiki/Foreign_function_interface

## Relevance in CESR
To have the output from RUST, consumed by higher level languages.

So we can use other high level languages to consume the interface exposed by Cesride and Parside.
The Rust language is like C though a bit easier and safer to use. We write the low level library in Rust to get as close to the machine level as is convenient and then consume it from higher level languages. This enables higher level languages to have machine-level performance when using CESR primitives.
