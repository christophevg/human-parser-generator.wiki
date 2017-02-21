In this tutorial we will create a parser for MiniJava. MiniJava is a subset of Java, introduced in [Appel and Palsberg's Modern Compiler Implementation in Java](http://www.cambridge.org/gb/academic/subjects/computer-science/programming-languages-and-applied-logic/modern-compiler-implementation-java-2nd-edition?format=HB&isbn=9780521820608). We'll start with a verbatim copy of the grammar as presented and go through several steps to transform it to an optimised grammar for the [Human Parser Generator](https://github.com/christophevg/human-parser-generator).

## Prerequisites

### The Human Parser Generator

The first thing we need is, of course, the [Human Parser Generator](https://github.com/christophevg/human-parser-generator). As of [now](https://github.com/christophevg/human-parser-generator/releases/tag/v1.1-alpha) I'm adding a binary build of the HPG to the releases. We will use this binary release in this tutorial, thus avoiding having to build the generator from the repository.

If you prefer to build the binary yourself, the minimal survival commands are:

```bash
$ git clone https://github.com/christophevg/human-parser-generator.git
Cloning into 'human-parser-generator'...
remote: Counting objects: 1390, done.
remote: Compressing objects: 100% (588/588), done.
remote: Total 1390 (delta 381), reused 0 (delta 0), pack-reused 790
Receiving objects: 100% (1390/1390), 2.62 MiB | 599.00 KiB/s, done.
Resolving deltas: 100% (908/908), done.

$ cd human-parser-generator/

$ cd generator/

$ make
*** building parser.gen1.cs
*** compiling hpg.exe from generator.cs format.cs emitter.csharp.cs emitter.bnf.cs grammar.cs bootstrap.cs
*** generating parser from hpg.bnf to parser.gen1.cs
*** building parser.cs
*** compiling hpg.exe from generator.cs format.cs emitter.csharp.cs emitter.bnf.cs parsable.cs parser.gen1.cs hpg.cs
*** generating parser from hpg.bnf to parser.cs
*** compiling hpg.exe from generator.cs format.cs emitter.csharp.cs emitter.bnf.cs parsable.cs parser.cs hpg.cs

$ mono hpg.exe --help
Usage: hpg.exe [options] [file ...]

    --help, -h              Show usage information

Output options.
Select one of the following:
    --parser, -p            Generate parser (DEFAULT)
    --ast, -a               Show AST
    --model, -m             Show parser model
    --grammar, -g           Show grammar
Formatting options.
    --text, -t              Generate textual output (DEFAULT).
    --dot, -d               Generate Graphviz/Dot format output. (model)
Emission options.
    --info, -i              Suppress generation of info header
    --rule, -r              Suppress generation of rule comment
    --namespace, -n NAME    Embed parser in namespace
```

### A MiniJava Grammar

Just [Google for 'MiniJava Grammar'](https://www.google.be/search?q=MiniJava+grammar) and [the first hit](http://www.cambridge.org/resources/052182060X/MCIIJ2e/grammar.htm) gives us a nice looking BNF grammar:

```bnf
Program	::=	MainClass ( ClassDeclaration )* <EOF>
MainClass	::=	"class" Identifier "{" "public" "static" "void" "main" "(" "String" "[" "]" Identifier ")" "{" Statement "}" "}"
ClassDeclaration	::=	"class" Identifier ( "extends" Identifier )? "{" ( VarDeclaration )* ( MethodDeclaration )* "}"
VarDeclaration	::=	Type Identifier ";"
MethodDeclaration	::=	"public" Type Identifier "(" ( Type Identifier ( "," Type Identifier )* )? ")" "{" ( VarDeclaration )* ( Statement )* "return" Expression ";" "}"
Type	::=	"int" "[" "]"
|	"boolean"
|	"int"
|	Identifier
Statement	::=	"{" ( Statement )* "}"
|	"if" "(" Expression ")" Statement "else" Statement
|	"while" "(" Expression ")" Statement
|	"System.out.println" "(" Expression ")" ";"
|	Identifier "=" Expression ";"
|	Identifier "[" Expression "]" "=" Expression ";"
Expression	::=	Expression ( "&&" | "<" | "+" | "-" | "*" ) Expression
|	Expression "[" Expression "]"
|	Expression "." "length"
|	Expression "." Identifier "(" ( Expression ( "," Expression )* )? ")"
|	<INTEGER_LITERAL>
|	"true"
|	"false"
|	Identifier
|	"this"
|	"new" "int" "[" Expression "]"
|	"new" Identifier "(" ")"
|	"!" Expression
|	"(" Expression ")"
Identifier	::=	<IDENTIFIER>
```

This grammar defines the MiniJava language. An example of a MiniJava program that a parser for this grammar would be able to parse is:

```java
class Factorial {
  public static void main(String[] a){
    System.out.println(new Fac().ComputeFac(10));
  }
}

class Fac {
  public int ComputeFac(int num) {
    int num_aux ;
    if (num < 1)
        num_aux = 1 ;
    else
        num_aux = num * (this.ComputeFac(num-1)) ;
    return num_aux ;
  }
}
```

## Let's Get Started

Although I'd love to tell you differently, right now, you can't simply copy and paste this grammar into a file and feed it to HPG. You can try, but trust me, you won't get far ;-)

### Some Syntax Transformations

What are the minimal steps we need to take to be able to give this grammar to HPG:

1. Add semi-colons `;` at the end of each rule. I've started my development from a more EBNF-like grammar specification and still require a `;` at the end of each rule.
2. Remove `<EOF>`. HPG (for now) does this implicitly and there is (currently) no way to simulate an explicit `<EOF>` token.
3. Implement `<IDENTIFIER>`. You could implement this in a very traditional way, by enumerating all possible characters and aggregate those into character classes and so on. HPG has an extension in its EBNF-like grammar that introduces so called _Extractors_. These are basically patterns that match strings, allowing to match and extract parts of the input. In this case we could implement it as `Identifier ::= ::= /([A-Za-z_][A-Za-z0-9-_]*)/ ;`. Yes that looks a lot like a regular expression ;-)
4. Implement `<INTEGER_LITERAL>` in the same way: `Integer ::= /(-?[1-9][0-9]*)/ ;`.
5. Again, adhering more to an EBNF-like syntax, replace all occurrences of repetitive blocks `( ... )*` by `{ ... }` and all occurrences of optional blocks `( ... )?` by `[ ... ]`. (In the near future, these alternative syntaxes will also be supported, as I try to make the HPG grammar syntax as much as possible compatible with all these variations.).
6. A bit more work is the transformation of alternatives. In the HPG grammar syntax, alternatives (`... | ... | ...`) are binding stronger that e.g. simple sequences. So `a a | b b` means _`a` followed by `a or b`, followed by `b`_. This is not the case in the grammar we found. I that grammar, sequences bind more strongly and the same sentence would mean _`a` followed by `a` or `b` followed by `b`_. The difference is subtle in writing, but not in meaning. To make sure this doesn't wreak havoc, we add grouping markers to each of the alternatives: `(a a) | (b b)`.
7. Optionally you could also replace `::=` with `=`, which is used in EBNF. Both are supported by HPG, so you can choose ;-)

Let's take a look at the grammar so far:

```ebnf
Program ::= MainClass { ClassDeclaration } ;

MainClass ::= "class" Identifier "{"
                "public" "static" "void" "main" "(" "String" "[" "]" Identifier ")" "{"
                  Statement
                "}"
              "}" ;

ClassDeclaration ::= "class" Identifier [ "extends" Identifier ] "{"
                        { VarDeclaration }
                        { MethodDeclaration }
                      "}" ;

VarDeclaration ::= Type Identifier ";" ;

MethodDeclaration ::= "public" Type Identifier "(" [ Type Identifier { "," Type Identifier } ] ")" "{"
                        { VarDeclaration }
                        { Statement }
                        "return" Expression ";"
                      "}" ;

Type ::= ( "int" "[" "]" )
       | "boolean"
       | "int"
       | Identifier
       ;

Statement ::= ( "{" { Statement } "}" )
            | ( "if" "(" Expression ")" Statement "else" Statement )
            | ( "while" "(" Expression ")" Statement )
            | ( "System.out.println" "(" Expression ")" ";" )
            | ( Identifier "=" Expression ";" )
            | ( Identifier "[" Expression "]" "=" Expression ";" )
            ;

Expression ::= ( Expression ( "&&" | "<" | "+" | "-" | "*" ) Expression )
             | ( Expression "[" Expression "]" )
             | ( Expression "." "length" )
             | ( Expression "." Identifier "(" [ Expression { "," Expression } ] ")" )
             | Integer
             | "true"
             | "false"
             | Identifier
             | "this"
             | ( "new" "int" "[" Expression "]" )
             | ( "new" Identifier "(" ")" )
             | ( "!" Expression )
             | ( "(" Expression ")" )
             ;

Identifier  ::= /([A-Za-z_][A-Za-z0-9-_]*)/ ;
Integer     ::= /(-?[1-9][0-9]*)/ ;
```

At this point we _could_ be ready in the case of many grammars. But not this grammar. This grammar contains _left recursion_ and HPG is a _straightforward recursive descent parser_ and will go into infinite loops before you know it.

### Eliminating Left Recursion

There is a lot to read about the elimination of left recursion. In most cases it can even be automated. Maybe I'll look into that in a future version, but for now, we'll have to eliminate it manually.

The problem area is `Expression`:

```ebnf
Expression ::= ( Expression ( "&&" | "<" | "+" | "-" | "*" ) Expression )
             | ( Expression "[" Expression "]" )
             | ( Expression "." "length" )
             | ( Expression "." Identifier "(" [ Expression { "," Expression } ] ")" )
             | Integer
             | "true"
             | "false"
             | Identifier
             | "this"
             | ( "new" "int" "[" Expression "]" )
             | ( "new" Identifier "(" ")" )
             | ( "!" Expression )
             | ( "(" Expression ")" )
             ;
```

#### So what is the problem? 

HPG is a recursive descent parser generator. This means that it will follow the rules in the grammar, going to the next rule as a rule dictates it. So if we want to parse an `Expression`, we start with the first alternative `Expression ( "&&" | "<" | "+" | "-" | "*" ) Expression`, which first requires an `Expression`. So we want to parse an `Expression` and we start with the first alternative `Expression ( "&&" | "<" | "+" | "-" | "*" ) Expression`, which first requires and `Expression`. So we ... I guess you get the picture ;-)

#### So is this grammar bad/incorrect/...?

No, the grammar is fine, but it just requires a more capable parser. Read more about it [online](https://en.wikipedia.org/wiki/Left_recursion). For now, HPG can't cope with it so we need to eliminate it.

#### Left Recursion ... Be Gone!

The problem is situated in more detail in the first for alternatives, which all start with a direct left recursion on `Expression` itself. 

```ebnf
Expression ::= ( Expression ( "&&" | "<" | "+" | "-" | "*" ) Expression )
             | ( Expression "[" Expression "]" )
             | ( Expression "." "length" )
             | ( Expression "." Identifier "(" [ Expression { "," Expression } ] ")" )
...
```

The first alternative deals with so called _binary operators_, while the the others deal with _postfix extensions_.

We need to redesign this flat structure of `Expression` alternatives and turn them into a hierarchy that allows us to differentiate between all actual expressions. This involves taking into account _operator presedence_ and reducing the scope of the first part of the `Expression`, avoiding looping back to it.

A possible elimination might look like this:

```ebnf
Expression         ::= AndExpression ;
AndExpression      ::= LessThanExpression { "&&" LessThanExpression } ;
LessThanExpression ::= AdditiveExpression [ "<" AdditiveExpression ] ;
AdditiveExpression ::= TimesExpression { [ "+" | "-" ] TimesExpression } ;
TimesExpression    ::= PrefixExpression { "*" PrefixExpression } ;
PrefixExpression   ::= NotExpression | PostfixExpression;
NotExpression      ::= "!" { "!" } PostfixExpression ;
PostfixExpression  ::= PrimaryExpression { ( "[" Expression "]" )
                                         | ( "." Identifier "(" [ Expression { "," Expression } ] ")" )
                                         | ( "." "length" ) } ;
PrimaryExpression ::= Integer
                    | "true"
                    | "false"
                    | "this"
                    | ( "(" Expression ")" )
                    | ( "new" "int" "[" Expression "]" )
                    | ( "new" Identifier "(" ")" )
                    | Identifier
                    ;
```

It starts a hierarchy with an `AndExpression` that binds less strongly than a `LessThanExpression`, and so on down to a `TimesExpression`. A `NotExpression` is the only real `PrefixExpression` before we end up with a `PostfixExpression` that can start with a `PrimaryExpression` and _optionally_ has one or more postfix extensions. `PrimaryExpression` are all alternatives without a left recursive issue.

And now we have a complete grammar that HPG is capable of generating a parser for:

```ebnf
Program	::=	MainClass { ClassDeclaration } ;

MainClass	::=	"class" Identifier "{"
                "public" "static" "void" "main" "(" "String" "[" "]" Identifier ")" "{"
                  Statement
                "}"
              "}" ;

ClassDeclaration	::=	"class" Identifier [ "extends" Identifier ] "{"
                        { VarDeclaration }
                        { MethodDeclaration }
                      "}" ;

VarDeclaration	::=	Type Identifier ";" ;

MethodDeclaration	::=	"public" Type Identifier "(" [ Type Identifier { "," Type Identifier } ] ")" "{"
                        { VarDeclaration }
                        { Statement }
                        "return" Expression ";"
                      "}" ;

Type	::=	( "int" "[" "]" )
        |	"boolean"
        |	"int"
        |	Identifier
        ;

Statement	::=	( "{" { Statement } "}" )
            |	( "if" "(" Expression ")" Statement "else" Statement )
            |	( "while" "(" Expression ")" Statement )
            |	( "System.out.println" "(" Expression ")" ";" )
            |	( Identifier "=" Expression ";" )
            |	( Identifier "[" Expression "]" "=" Expression ";" )
            ;

Expression         ::= AndExpression ;
AndExpression      ::= LessThanExpression { "&&" LessThanExpression } ;
LessThanExpression ::= AdditiveExpression [ "<" AdditiveExpression ] ;
AdditiveExpression ::= TimesExpression { [ "+" | "-" ] TimesExpression } ;
TimesExpression    ::= PrefixExpression { "*" PrefixExpression } ;
PrefixExpression   ::= NotExpression | PostfixExpression;
NotExpression      ::= "!" { "!" } PostfixExpression ;
PostfixExpression  ::= PrimaryExpression { ( "[" Expression "]" )
                                         | ( "." Identifier "(" [ Expression { "," Expression } ] ")" )
                                         | ( "." "length" ) } ;
PrimaryExpression ::= Integer
                    | "true"
                    | "false"
                    | "this"
                    | ( "(" Expression ")" )
                    | ( "new" "int" "[" Expression "]" )
                    | ( "new" Identifier "(" ")" )
                    | Identifier
                    ;

Identifier  ::= /([A-Za-z_][A-Za-z0-9-_]*)/ ;
Integer     ::= /(-?[1-9][0-9]*)/ ;
```

### Generating Your First Human Parser

Push the button!

> I advise to use `astyle` to format the generated code ;-)

```bash
$ mono hpg.exe mini-java.bnf | astyle -s2 -xt0 -xe -Y
```

will output the following C# code on standard output:

```csharp
/// DO NOT EDIT THIS FILE
// This file was generated using the Human Parser Generator
// (https://github.com/christophevg/human-parser-generator)
// on Tuesday, February 21, 2017 at 10:50:34 PM
// Source : mini-java.bnf

using System;
using System.IO;
using System.Collections.Generic;
using System.Text.RegularExpressions;
using System.Linq;

// Program ::= MainClass { ClassDeclaration } ;
public class Program {
  public Mainclass Mainclass { get; set; }
  public List<Classdeclaration> Classdeclarations { get; set; }
  public Program() {
    this.Classdeclarations = new List<Classdeclaration>();
  }
  public override string ToString() {
    return
    "Program(" +
    "Mainclass=" + this.Mainclass + "," +
    "Classdeclarations=" + "[" +
    string.Join(",", this.Classdeclarations.Select(x => x.ToString())) +
    "]" +
    ")";
  }
}
...
```

Ok, those 842 lines of code look like a parser, but does it actually parses e.g. the example we saw earlier? To build this parser, we need two additional files from the HPG framework: `parsable.cs` and `dump-ast.cs`. The former contains some support to make the generated parser easier to generate and prettier to look at. The latter is a small _runner_ application that takes a filename as an argument, parses the content of that file and dumps the resulting AST using its default generate `ToString` support.

> The MiniJava example is also included in the HPG repository as `example/mini-java`. The following build starts from this location and accesses the additional generator files through the repository:

```bash
$ mono hpg.exe mini-java.bnf > mini-java.cs

$ mcs ../../generator/{parsable,dump-ast}.cs mini-java.cs -out:parse-mini-java.exe 

$ mono parse-mini-java.exe example.mini-java 
Program(Mainclass=Mainclass(Identifier0=Factorial,Identifier1=a,Statement=Statement(Statement0s=[],Expression0=,Statement1=,Statement2=,Expression1=,Statement3=,Expression2=Andexpression(Lessthanexpress...
```

### So we're done?

Well, take a look at the generated parser code and tell me if you think that looks _human_ ;-) Or even better, let's generate a quick UML view of the classes that will be used to construct the AST:

![AST Classes of Imported Grammar](https://github.com/christophevg/human-parser-generator/blob/master/assets/mini-java-1.bnf.png)

Just looking at the classes and their properties shows a lot of _generated_ properties that we're not interested in, little useful structure,...

But this was only the first step, taking a verbatim grammar and make it _generatable_ by HPG. Next up: improving the resulting AST by reorganising and improving the grammar. With a few simple steps we can already make a big difference.

To be continued...
