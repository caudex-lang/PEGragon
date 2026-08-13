# PEGragon

PEGragon is an open grammar specification language based on parsing
expression grammars (PEGs), created for the Caudex Project.

PEGragon is based on a virtual machine concept to allow for grammar parsing
to be language agnostic, prevent complicated code generation, and 

PEGragon come with all the tools you need to use it:
   * A compiler, assembler and various other tools
   * A C based VM executor and an example project using it
   * A python "golden sample" VM executor for reference.

## Features

PEGragon is a PEG-based parsing system. Its full characteristics are:

#### PEGragon is a Grammar language
   * Based on PEG (parsing expression grammar) by Bryan Ford [2004]
   * With language extension to provide Abstract Syntax Tree generation
   * It differ from PEG by providing way to _cut_ branches in certain
     contitions to prevent useless backtrack when possible
   * It provide tools to help for better error reporting and resynchronisation
     of parsing if an error occur
   * It provide macro capabilities to avoid repetitions

#### PEGragon is not a code generator
   * PEGragon do not generate target code. Its compiler only generate code
     for PEGragon VM
   * Because it do not generate code, a `.pegr` file is nearly identical to
     a standard `.peg` file. In fact PEGragon can fully parse a `.peg` file 
     without any problem. All PEGragon extention were carefully chosen to
     be get PEGragon 100% compatible with `.peg` file. A `pegr` file would not be compatible with a standard `.peg` parser.
   * It provide a C library (and later a Caudex one) that include the VM
     executor and API to deal with the AST.

#### Other
   * PEGragon use itself for parsing `.pegr` files as the compiler use the
     C VM for parsing, proving that it works.
   * You can create a PEGragon VM object file by hand using the provided
     assembler. The assembler was created for testing purposes but also
     to bootstrap the system.

## PEGragon Specifications

The Caudex documentation in [CSR-10](https://github.com/caudex-lang/documentation/blob/master/0-CSR/CSR-10%20-%20PEGragon%20a%20PEG%20Virtual%20Machine%20and%20Grammar%20Architecture.md) provide the full specification of PEGragon

## Project origin

Caudex is a system programming language with heritage from C. Because Caudex
is not a supported language at the moment, and creating two complete
compiler, one in C for bootstrapping and then one in Caudex for achieving
self-hosting, the decision was made to build the compiler and tools directly
in Caudex.

Which rule out most of traditional parser like _YACC_ or _Bison_ as they are
highly tied to the C language, so Caudex needed to have its own parser.

But even while doing that a minimal compiler, or here a transpiler, need to
be built and duplicating effort for parsing felt like a massive effort for
little gain.

That's when the author learned about PEG and the different project using a VM
approach to PEG, which solved the code generation project: a VM approach only
need the VM executor to be ported between language and the executor is fairly
simple and short, leading to less risk of divergeance.

It also solve some other issue as PEGragon allow:
 - To Use the same parser for both compilation and execution of Caudex code
   at runtime (`comptime`)
 - The backend to easily provide a grammar for its assembly language to the
   Caudex frontend

## Why PEGragon when LPEG and Nez exist?

The only reason is simple: as good Nez or LPEG are, one is made in Jave, the
other in Lua. Neither are practical for a compiler project like Caudex.

Also PEGragon take a slight different approach to both, as the grammar is
completely decoupled from the AST walking. 

A `.pegr` only describe the grammar and the tree that will be generated, but
not how to use it. How to use it is the sole responsibility of the VM user. 

## Name origin

The name **PEGragon** is a mix of PEG, the parser, and dragon, the traditional mascot of compilers, probaly originally found on the so called 
*Dragon book*: *Compilers: Principles, Techniques, and Tools* by Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman which cover has always depicted a dragon.