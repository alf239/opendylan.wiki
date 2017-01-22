Welcome to Alf's opendylan wiki!


Basically, it's a collection of notes for now. The main focus at the moment is to get the JVM backend up to speed; still, it may happen that the notes will be of some use beyond the Dylan-on-JVM

* A typo: `For the same call to func1, above, the parameters are described in ` <runtime.htm#12946>`_.` in http://opendylan.org/documentation/hacker-guide/runtime/calling-convention.html

The main question for now is, what's the definition of DFM? We've got [some random notes on the Dylan Flow Machine Compiler](http://opendylan.org/documentation/hacker-guide/compiler/index.html) and the description of the Harlequin [Runtime](http://opendylan.org/documentation/hacker-guide/runtime/index.html) — but neither looks even remotely like a specification one would be able to code to. 

There's a carefully hidden [porting guide](http://opendylan.org/documentation/hacker-guide/topics/porting.html), though. Let's see whether it's a good starting point.