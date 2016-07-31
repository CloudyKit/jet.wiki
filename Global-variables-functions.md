Global variables and functions
===

For a list of all built-in functions see [[built-in functions|Built-in-functions]].

Global variables and functions are added directly to the `Set` you created and initialized with the template lookup directories. The `Set` should only be created once and be available for the duration of your program's runtime. Anything you add must not depend on individual requests and also be safe to be called from multiple goroutines simultaneously.

Adding a global function is easy. Consider this function to uppercase the first character in a string:
```go
View.AddGlobal("ucfirst", func(str string) string {
    if firstChar, _ := utf8.DecodeRuneInString(str); firstChar != utf8.RuneError {
      strRunes := []rune(str)
      strRunes[0] = unicode.ToUpper(firstChar)
      return string(strRunes)
    }
    return str
})
```

This may be called in a template in a couple of ways:
```HTML
<h1>{{ "test"|ucfirst }}</h1>  <!-- "Test" -->
<h1>{{ ucfirst("test") }}</h1> <!-- "Test" -->
```

You may also add more parameters which need to be passed from the template when invoking the function:
```go
View.AddGlobal("default", func(str, defaultStr string) string {
    if len(str) == 0 {
       return defaultStr
    }
    return str
})
```

```HTML
<h1>{{ ""|default:"default" }}</h1>          <!-- "default" -->
<h1>{{ default("", "default string") }}</h1> <!-- "default string" -->
```

Global variables (for example a version or build number you want to show in a footer) are pretty much the same:
```go
View.AddGlobal("version", "v1.1.145")
```

```HTML
<footer>Version: {{ version }}</footer>
```
