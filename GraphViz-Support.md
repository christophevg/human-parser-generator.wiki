The parser model can be dumped and formatted in [Graphviz/Dot](http://graphviz.org) format, which is often an great tool while restructuring/rewriting the EBNF to obtain a nicer class model.

```bash
$ mono bin/Debug/hpg.exe -m -d example/pascal/pascal.bnf 

      digraph G {
        rankdir=BT;

        node [
          fontname = "Bitstream Vera Sans"
          fontsize = 10
          shape = "record"
        ]

        edge [
          fontname = "Bitstream Vera Sans"
          fontsize = 8
          arrowhead = "empty"
        ]

Program [ label = "{Program|+ Identifier : Identifier\l+ Assignment : Assignment\l}" ]
Assignment [ label = "{Assignment|+ Identifier : Identifier\l+ Expression : Expression\l}" ]
Expression [ label = "{ / Expression|+ Alternative : Expression\l}" ]
Identifier [ label = "{Identifier|+ Name : string\l}" ]
String [ label = "{String|+ Text : string\l}" ]
Number [ label = "{Number|+ Value : string\l}" ]
Identifier -> Expression
String -> Expression
Number -> Expression
{ rank=same Identifier,String,Number}
}
```

This output can be passed to `dot` to produce a visualisation:

```bash
mono bin/Debug/hpg.exe -m -d example/pascal/pascal.bnf | unflatten -f -l 1 -c 4 | dot -T png -o pascal.png
```

> The output is generated, so it isn't as attractive as manually laid out diagrams, but still very useful.

A few examples:

#### Human Parser Generator ENBF-like Syntax
![HPG Grammar Model](https://github.com/christophevg/human-parser-generator/blob/master/assets/hpg.bnf.png)

#### Example Pascal Assignments Syntax
![Pascal Model](https://github.com/christophevg/human-parser-generator/blob/master/assets/pascal.bnf.png)

#### Example Cobol Copybook Syntax
![Cobol Model](https://github.com/christophevg/human-parser-generator/blob/master/assets/cobol.bnf.png)