To be able to focus on sub-problems and isolate combinations of constructs, I've set up a unit testing infrastructure that generates a EBNF-like parser and then uses that to run the tests:

```bash
$ xbuild /target:RunTests
XBuild Engine Version 14.0
Mono, Version 4.6.2.0
Copyright (C) 2005-2013 Various Mono authors

Build started 3/6/2017 12:16:13 PM.
__________________________________________________
Project "/Users/xtof/Workspace/2know/bellekens/cobol-copybook-parser/human-parser-generator/hpg.csproj" (RunTests target(s)):
	Target Gen0Parser:
		Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/hpg.gen0.exe generator/parsable.cs generator/generator.cs generator/factory.cs generator/emitter.csharp.cs generator/emitter.bnf.cs generator/format.csharp.cs generator/AssemblyInfo.cs generator/grammar.cs generator/bootstrap.cs /target:exe
	Target Gen1Source:
		Executing: mono bin/Debug/hpg.gen0.exe generator/hpg.bnf | LC_ALL="C" astyle -s2 -xt0 -xe -Y -xC80 > generator/parser.gen1.cs
	Target Gen1Parser:
		Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/hpg.gen1.exe generator/parsable.cs generator/generator.cs generator/factory.cs generator/emitter.csharp.cs generator/emitter.bnf.cs generator/format.csharp.cs generator/AssemblyInfo.cs generator/parser.gen1.cs generator/hpg.cs /target:exe
	Target HPGSource:
		Executing: mono bin/Debug/hpg.gen1.exe generator/hpg.bnf | LC_ALL="C" astyle -s2 -xt0 -xe -Y -xC80 > generator/parser.cs
	Target RunTests:
		Tool /Library/Frameworks/Mono.framework/Versions/4.6.2/lib/mono/4.5/mcs.exe execution started with arguments:  /debug+ /out:bin/Debug/test.dll generator/parsable.cs generator/generator.cs generator/factory.cs generator/emitter.csharp.cs generator/emitter.bnf.cs generator/format.csharp.cs generator/AssemblyInfo.cs generator/parser.cs test/test_bnf_parser.cs test/test_factory.cs test/test_model.cs test/test_parsable.cs /target:library /reference:nunit.framework.dll
		Executing: nunit-console -nologo bin/Debug/test.dll
		.................................
		Tests run: 33, Failures: 0, Not run: 0, Time: 0.401 seconds
Done building project "/Users/xtof/Workspace/2know/bellekens/cobol-copybook-parser/human-parser-generator/hpg.csproj".

Build succeeded.
	 0 Warning(s)
	 0 Error(s)

Time Elapsed 00:00:03.2455250
```

> The unit tests hardly cover the basics of the source tree, but the goal is to have a comprehensive set, covering all aspects.

The repository is currently also tracked by [Circle CI](http://circleci.com). All unit tests and examples are built and the results can be seen on the [project's CI page](http://circleci.com/gh/christophevg/human-parser-generator) and via the _badge_ next to the top-most header in the repository's README file.
