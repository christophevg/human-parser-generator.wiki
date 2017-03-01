On this page we collect examples of typical patterns that occur when designing grammars and investigate how to improve them using the possibilities of the Human Parser Generator. 

# Options

A common pattern in grammars is the encoding of options in the form of key-value pairs. Often the values are one out of a list of possibilities.

## Starting from a Straightforward Standard Grammar

Imagine the following grammar...

```ebnf
grammar = { option } ;

option = "KEY1" ( "YES"| "NO" )
       | "KEY2" ( "SOME"| "ANY" | "NONE" )
       ;
```

Which can parse the example input below...

```
KEY1 YES
KEY2 ANY
KEY1 NO
KEY2 SOME
```

... into this AST:

```csharp
new Grammar() {
  Options = new List<Option>() {
    new Option() {
      HasYes = True,
      HasNo = False,
      HasSome = False,
      HasAny = False,
      HasNone = False
    },new Option() {
      HasYes = False,
      HasNo = False,
      HasSome = False,
      HasAny = True,
      HasNone = False
    },new Option() {
      HasYes = False,
      HasNo = True,
      HasSome = False,
      HasAny = False,
      HasNone = False
    },new Option() {
      HasYes = False,
      HasNo = False,
      HasSome = True,
      HasAny = False,
      HasNone = False
    }
  }
}
```

All options here are fixed strings. In an alternatives construction, the ability to parse them will be implemented as `boolean` properties for each. Although straightforward, there are some issues with this result: We loose the link to the string prefixes and checking all possible outcomes doesn't help down the road.

> Another problem, that is still hidden here is the fact that this approach doesn't allow for alternatives that only differ in capitalisation: `"Yes" | "yes"` would both generate a property `HasYes`, which will cause problems.

## Introducing Extractors

With extractors we can extract the values:

```ebnf
grammar = { option } ;

option = "KEY1" ? /(YES|NO)/ ?
       | "KEY2" ? /(SOME|ANY|NONE)/ ?
       ;
```

This produces this AST:

```csharp
new Grammar() {
  Options = new List<Option>() {
    new Option() {
      Option0 = "YES",
      Option1 = null
    },new Option() {
      Option0 = null,
      Option1 = "ANY"
    },new Option() {
      Option0 = "NO",
      Option1 = null
    },new Option() {
      Option0 = null,
      Option1 = "SOME"
    }
  }
}
```

Every option now contains two properties, one for each of the alternatives. The properties are named after the entity, `Option`, since the extractors don't have names. We can quickly improve this result by adding a naming annotation:

```ebnf
grammar = { option } ;

option = "KEY1" key1 @ ? /(YES|NO)/ ?
       | "KEY2" key2 @ ? /(SOME|ANY|NONE)/ ?
       ;
```

Which produces:

```csharp
new Grammar() {
  Options = new List<Option>() {
    new Option() {
      Key1 = "YES",
      Key2 = null
    },new Option() {
      Key1 = null,
      Key2 = "ANY"
    },new Option() {
      Key1 = "NO",
      Key2 = null
    },new Option() {
      Key1 = null,
      Key2 = "SOME"
    }
  }
}
```

Not bad, but we don't really want all options still in one `Option` class.

## Applying Polymorphism

By extracting the different options into rules of their own, inheritance and polymorphism are now possible:

```ebnf
grammar = { option } ;

option = key1 | key2 ;

key1 = "KEY1" value @ ? /(YES|NO)/ ? ;
key2 = "KEY2" value @ ? /(SOME|ANY|NONE)/ ? ;
```

This produces the following AST:

```csharp
Options = new List<Option>() {
  new Key1() { Value = "YES"  },
  new Key2() { Value = "ANY"  },
  new Key1() { Value = "NO"   },
  new Key2() { Value = "SOME" }
}
```

Now, this looks like a nice way to represent a list of options. It also allows for mixing different styles of options.

When applying this grammar...

```ebnf
grammar = { option } ;

option = key1 | key2 | key3 | key4 ;

key1 = "KEY1" value @ ? /(YES|NO)/ ? ;
key2 = "KEY2" value @ ? /(SOME|ANY|NONE)/ ? ;
key3 = "KEY3" ;
key4 = "KEY4" name @ ? /"([^"]*)"/ ? index @ ? /([0-9]+)/ ?;
```

... to this input ...

```
KEY1 YES
KEY2 ANY
KEY1 NO
KEY2 SOME
KEY3
KEY4 "Christophe" 123
```

... produces this AST:

```csharp
new Grammar() {
  Options = new List<Option>() {
    new Key1() { Value = "YES"},
    new Key2() { Value = "ANY"},
    new Key1() { Value = "NO"},
    new Key2() { Value = "SOME"},
    new Key3() { },
    new Key4() {
      Name = "Christophe",
      Index = "123"
    }
  }
}
```
