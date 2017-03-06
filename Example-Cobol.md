In [`example/cobol`](https://github.com/christophevg/human-parser-generator/blob/master/example/cobol) a parser is generated for Cobol record definitions, also known as Copybooks.

> This example covers a large subset of the possibilities. It starts from an actual Cobol grammar, but has implemented short-cuts that were acceptable for the target project.

```bash
$ cd examples/cobol

$ xbuild
XBuild Engine Version 14.0
Mono, Version 4.6.2.0
Copyright (C) 2005-2013 Various Mono authors

Build started 3/6/2017 12:46:32 PM.
__________________________________________________
Project "/Users/xtof/Workspace/human-parser-generator/example/cobol/cobol.csproj" (default target(s)):
	Target HPG:
		Project "/Users/xtof/Workspace/human-parser-generator/hpg.csproj" (default target(s)):
			Target Gen0Parser:
				Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/hpg.gen0.exe generator/parsable.cs generator/generator.cs generator/factory.cs generator/emitter.csharp.cs generator/emitter.bnf.cs generator/format.csharp.cs generator/AssemblyInfo.cs generator/grammar.cs generator/bootstrap.cs /target:exe
			Target Gen1Source:
				Executing: mono bin/Debug/hpg.gen0.exe generator/hpg.bnf | LC_ALL="C" astyle -s2 -xt0 -xe -Y -xC80 > generator/parser.gen1.cs
			Target Gen1Parser:
				Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/hpg.gen1.exe generator/parsable.cs generator/generator.cs generator/factory.cs generator/emitter.csharp.cs generator/emitter.bnf.cs generator/format.csharp.cs generator/AssemblyInfo.cs generator/parser.gen1.cs generator/hpg.cs /target:exe
			Target HPGSource:
				Executing: mono bin/Debug/hpg.gen1.exe generator/hpg.bnf | LC_ALL="C" astyle -s2 -xt0 -xe -Y -xC80 > generator/parser.cs
			Target Build:
				Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/hpg.exe generator/parsable.cs generator/generator.cs generator/factory.cs generator/emitter.csharp.cs generator/emitter.bnf.cs generator/format.csharp.cs generator/AssemblyInfo.cs generator/parser.cs generator/hpg.cs /target:exe
		Done building project "/Users/xtof/Workspace/human-parser-generator/hpg.csproj".
	Target Generated:
		Executing: mono ../../bin/Debug//hpg.exe  cobol.bnf | LC_ALL="C" astyle -s2 -xt0 -xe -Y -xC80 > cobol.cs
		hpg-emitter: warning: rewriting property name: float
		hpg-emitter: warning: rewriting property name: float
		hpg-emitter: warning: rewriting property name: string
		hpg-emitter: warning: rewriting property name: string
		hpg-emitter: warning: rewriting property name: float
		hpg-emitter: warning: rewriting property name: string
	Target RunTests:
		Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/test.dll ../../generator/parsable.cs ../../generator/dump-ast.cs cobol.cs test_records.cs /target:library /reference:nunit.framework.dll
		Executing: nunit-console -nologo bin/Debug/test.dll
		....
		Tests run: 4, Failures: 0, Not run: 0, Time: 0.110 seconds
	Target BuildGenerated:
		Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/parse-cobol.exe ../../generator/parsable.cs ../../generator/dump-ast.cs cobol.cs /target:exe
	Target RunGenerated:
		Executing: mono bin/Debug/parse-cobol.exe example.cobol | LC_ALL="C" astyle -s2 -xt0 -xe -Y -xC80
		new Copybook() {
		  Records = new List<Record>() {
		    new BasicRecord() {
		      Level = new Int() { Value = "01"},
		      LevelName = new LevelName() {
		        HasFiller = False,
		        Identifier = new Identifier() {
		          Name = "TOP"
		        }
		      },
		      Options = new List<Option>() {}
		    },new BasicRecord() {
		      Level = new Int() { Value = "05"},
		      LevelName = new LevelName() {
		        HasFiller = False,
		        Identifier = new Identifier() {
		          Name = "SUB"
		        }
		      },
		      Options = new List<Option>() {}
		    },new BasicRecord() {
		      Level = new Int() { Value = "10"},
		      LevelName = new LevelName() {
		        HasFiller = False,
		        Identifier = new Identifier() {
		          Name = "FIELD"
		        }
		      },
		      Options = new List<Option>() {
		        new PictureFormatOption() {
		          Type = "S9",
		          Digits = new Int() { Value = "05"},
		          DecimalType = null,
		          DecimalDigits = null
		        },new CompUsage() {
		          Level = "5"
		        }
		      }
		    }
		  }
		}
Done building project "/Users/xtof/Workspace/human-parser-generator/example/cobol/cobol.csproj".

Build succeeded.
	 0 Warning(s)
	 0 Error(s)

Time Elapsed 00:00:04.6272060
```

The build also runs a demo that parses a small fragment of a simple Cobol copybook:

```cobol
01 TOP.
  05 SUB.
    10 FIELD   PIC S9(05) COMP-5.
```

The AST, which is also shown in the output above, is rendered to a string representation using C#:

```csharp
new Copybook() {
  Records = new List<Record>() {
    new BasicRecord() {
      Level = new Int() { Value = "01"},
      LevelName = new LevelName() {
        HasFiller = False,
        Identifier = new Identifier() {
          Name = "TOP"
        }
      },
      Options = new List<Option>() {}
    },
    new BasicRecord() {
      Level = new Int() { Value = "05"},
      LevelName = new LevelName() {
        HasFiller = False,
        Identifier = new Identifier() {
          Name = "SUB"
        }
      },
      Options = new List<Option>() {}
    },
    new BasicRecord() {
      Level = new Int() { Value = "10"},
      LevelName = new LevelName() {
        HasFiller = False,
        Identifier = new Identifier() {
          Name = "FIELD"
        }
      },
      Options = new List<Option>() {
        new PictureFormatOption() {
          Type = "S9",
          Digits = new Int() { Value = "05"},
          DecimalType = null,
          DecimalDigits = null
        },new CompUsage() {
          Level = "5"
        }
      }
    }
  }
}
```
