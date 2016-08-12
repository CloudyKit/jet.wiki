Jet template syntax
===

The examples on this page use this struct definition when referring to the `user` variable:
```go
// User model
type User struct {
    Email     string
    Firstname string
    Lastname  string
}

func (u *User) Fullname() string {
    return fmt.Sprintf("%s %s", u.Firstname, u.Lastname)
}
```

It was passed to the template when executing it like this:
```go
vars := map[string]interface{
  "user":      &User{Firstname: "Michael", Lastname: "Jones"},
  "testMap":   map[string]string{"testKey": "value"},
  "testSlice": []string{"value1", "value2"},
}
t.Execute(w, vars, nil)
```

Learn more about the variable map and the context over in [[rendering templates|Rendering-templates]].

#### Comments

Comments begin with `{*` and end with `*}`.

```HTML
  {* this is a comment *}
```

#### Function calls

When passing data via the variable map or the context, functions can be called like in Go.

```HTML
  The user's name is {{ user.Fullname() }}.
```

You may also pass parameters to these functions just like in Go.

#### Accessing struct members, maps, slices, and arrays

Accessing struct members:
```HTML
  The user's firstname is {{ user.Firstname }}.
```

Accessing maps, slices, and arrays is the same as in Go:
```go
The test map's value is {{ testMap["testKey"] }}.
The test slice's value is {{ testSlice[0] }}.
// accessing arrays is the same is accessing a slice but should rarely be needed
```

#### Iterating over maps and slices with `range`

`range` is like a for range in Go:
```HTML
{{range .}}
{{end}}

{* you can do an assign in a range statement; this value will be assigned in every iteration *}
{{range value := .}}
{{end}}

{* the syntax is the same for maps as well as slices *}
{{range keyOrIndex, value := .}}
{{end}}
```

Finally, ranges can have an `else` block which are executed when the range has no iterations (empty map or slice):
```HTML
{{range index, value := .}}
{{else}}
{{end}}
```

#### `if`, `else`, and `else if`

Finally, you have the `if` control structures at your disposal which work exactly the same way as in Go:
```HTML
{{if expression}}
{{end}}

{* assignment is possible as well *}
{{if ok := expression; ok }}

{{else if expression}}

{{else}}

{{end}}
```

#### isset / len

See [[built-in functions|Built-in-functions]].

#### Defining `block`s

You can think of blocks as partials or pieces of a template that you can invoke by name.

```HTML
{{block menu()}}
  <ul>
    {{range items}} {* `items` must be defined before this block is executed via `yield` *}
      <li>{{ .Text }}{{if len(.Children)}}{{yield menu() .Children}}{{end}}</li>
    {{end}}
  </ul>
{{end}}
```

Keep in mind that the place where you define a block is also the place where it's invoked; if that's not what you want then you have to put it in another template and import it. Read on in the next section to better understand what this means.

#### Extending, importing, and yielding

Finally, let's cover extending, importing, and including a template as well as yielding blocks.

Extending a template essentially means wrapping it with a layout. When extending a template it's required that the `{{extends "layouts/application.jet"}}` statement is the first statement in the template. You may also only extend one template.

When you yield blocks in a layout you may override those blocks in your template. This can be used, for example, to define the HTML title as well as the main body:
```HTML
<!-- file: "views/layouts/application.jet" -->
<!DOCTYPE html>
<html>
  <head>
    <title>{{yield title()}}</title>
  </head>
  <body>
    {{yield body()}}
  </body>
</html>

<!-- file: "views/home.jet" -->
{{extends "layouts/application.jet"}}
{{block title()}}My title{{end}}
{{block body()}}
  <main>
    This content will be yielded in the layout above.
  </main>
{{end}}
```

Importing a template makes the defined blocks available for you to yield and use in your template:
```HTML
  <!-- file: "views/common/_menu.jet" -->
  {{block menu()}}
    <ul>
      {{range .}} {* set the context appropriately *}
        <li>{{ .Text }}{{if len(.Children)}}{{yield menu() .Children}}{{end}}</li>
      {{end}}
    </ul>
  {{end}}

  <!-- file: "views/home.jet" -->
  {{extends "layouts/application.jet"}}
  {{import "common/_menu.jet"}}
  {{block body()}}
    {* yield invokes the block by name; you can pass an expression to be used as the context or the current context is passed *}
    {{yield menu() navItems}}
    <main>
      Content.
    </main>
  {{end}}
```

One example to define a block and immediately invoke it:
```HTML
{* when you define a block in a template that's not imported and pass an additional expression like ".Header" this is equivalent to: define the block and invoke the block with expression *}
{{block pageHeader() .Header}}
{{end}}
```
