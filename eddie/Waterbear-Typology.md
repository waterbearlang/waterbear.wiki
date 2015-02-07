A Programming Typology of Waterbear
===================================

_This is part of the "Eddie's Overthinking" series_.


This is a descriptive classification of Waterbear as a programming
language. Many of the terms are linked to their respective Wikipedia
articles.


| Category                    | Value                              | Elaboration |
| --------------------------- | ---------------------------------- | ----------- |
| [Paradigm][]                | [Imperative][]                     | Waterbear has step blocks which are evaluated in order to affect the general state of the program. |
| [Evaluation Strategy][]     | [Eager][Eager Evaluation]          | Every step and expression evaluates all of its inner-expressions in value order prior to evaluating itself whether or not the value is needed.  |
| Influenced by               | [See similar projects][Influences] | |
| [Typing Checking][]         | [Static type-checking][]. -ish.    | Most of the types are known before runtime. However, there are several cases when Waterbear backs-off and uses JavaScript's type system. This occurs when using types that contain types (Arrays and Objects), and in value fields that take a string input but then their actual runtime type is ambiguous. |
| [Strong vs. Weak- Typing][] | ???                                | Despite it being mostly strongly-typed, Waterbear attempts to be generally lax in terms of what methods can take. |


[Paradigm]: http://en.wikipedia.org/wiki/Programming_paradigm
[Imperative]: http://en.wikipedia.org/wiki/Imperative_programming
[Evaluation Strategy]: http://en.wikipedia.org/wiki/Evaluation_strategy
[Eager Evaluation]: http://en.wikipedia.org/wiki/Eager_evaluation
[Influences]: https://github.com/waterbearlang/waterbear/wiki/Similar-Projects
[Typing Checking]: http://en.wikipedia.org/wiki/Type_system#Type_checking
[Static type-checking]: http://en.wikipedia.org/wiki/Type_system#STATIC
[Strong vs. Weak- Typing]: http://en.wikipedia.org/wiki/Strong_and_weak_typing
