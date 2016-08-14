Expressions
===

Jet understands a lot of expressions. Some you've already seen throughout the documentation:
- executing functions via `{{ object.Function() }}`
- accessing struct members via `{{ struct.Property }}`
- accessing maps, arrays, slices via `["key"]` / `[0]`
- accessing the context with the dot operator and executing functions as well as access properties, members and keys shown above

#### Arithmetic

```HTML
{{ 1 + 2 * 3 - 4 }} <!-- will print 3 -->
{{ (1 + 2) * 3 - 4.1 }} <!-- will print 4.9 -->
```

Additionally, you may use `/` and `%`.

#### And, or, not, equals, comparison operators

Boolean operations for use in control structures.

```HTML
{{ if item == true || !item2 && item3 != "test" }}

{{ if item >= 12.5 || item < 6 }}
```

#### Variable declaration

Go-like variable declaration is also supported.

```HTML
{{ item := items[1] }}
{{ item2 := .["test"] }} <!-- also works on the context -->
```

#### Strings

Simple strings can be printed or transformed via pipelines.

```HTML
{{ "HELLO WORLD"|lower }} <!-- will print "hello world" -->
```

##### New in v2: string concatenation

```HTML
{{ "HELLO"+" WORLD!" }} <!-- will print "HELLO WORLD!" -->
```

#### Pipelines

Pipelines can be expressed in a few different ways:
- chaining: `{{ "HELLO"|lower|repeat:2 }}` (will print `hellohello`)
- prefix: `{{ lower:"HELLO"|upper|repeat:2 }}` (will print `HELLOHELLO`)
- simple function call: `{{ lower("HELLO") }}`

As you can see, chaining is easier when using the pipe, pipes also accept parameters, and the prefix call has a lower precedence than the pipe.

Please note that when you're using a [custom escape handler](Advanced#custom-escape-handling-using-safewriter) or the `raw`/`unsafe` filters these need to be passed last. In the examples above they can only be used as the last pipeline. If you're using the prefix version then there cannot be any pipelines in the statement:
```HTML
{{ "hello"|upper|raw }} <!-- valid -->
{{ raw:"hello" }}       <!-- valid -->
{{ raw:"hello"|upper }} <!-- invalid -->
```

#### Ternary expression

```HTML
{{ isset(.Title) ? .Title : "Title not set" }}
```

#### Slice expressions

You may `range` over parts of a slice using the Go-like `[start:end]` syntax. The end is non-inclusive.
```HTML
{{range v := .[1:3]}}{{ v }}{{end}} <!-- context is []string{"0", "1", "2", "3"}, will print "12" -->
```
