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
  "testMap":   map[string]string{"testKey": "test-value"},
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

##### New in v2: check for map key existence
```HTML
{{if v, ok := testMap["testKey"]; ok}}
  {{ v }} <!-- will print "test-value" -->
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

##### New in v2: local block variables with defaults and wrapping at invocation time

In version 2 blocks and yields are now more powerful – here's an example to illustrate:
```HTML
{{block inputField(type="text", label, id, value="", required=false)}}
  <div class="form-field">
    <label for="{{ id }}">{{ label }}</label>
    <input type="{{ type }}" value="{{ value }}" id="{{ id }}" {{if required}}required{{end}} />
  </div>
{{end}}
```

Blocks now have parameters and can also have a default value. You may use just about all expressions as default values – even local or global variables (i.e. for form errors) as well as `isset` and function expressions. Parameters without a default value need to be passed when yielding these blocks.

Yielding works like this:
```HTML
{{yield inputField(id="firstname", label="First name", required=true)}}

<!-- produces the following output -->
<div class="form-field">
  <label for="firstname">First name</label>
  <input type="text" value="" id="firstname" required />
</div>
```

Because the parameters are named, their order is irrelevant; even better, you can see what parameters you're passing without constantly having to look up the order.

Yielding has one more trick up its sleeve in v2 and that's wrapping at invocation time:
```HTML
{{block cols(class="col-md-12", wrapInContainer=false, wrapInRow=true)}}
  {{if wrapInContainer}}<div class="container">{{end}}
    {{if wrapInRow}}<div class="row">{{end}}
      <div class="{{ class }}">{{yield content}}</div>
    {{if wrapInRow}}</div>{{end}}
  {{if wrapInContainer}}</div>{{end}}
{{end}}
```

Notice the `{{yield content}}` above. It contains the HTML you pass when yielding the block, making wrapping possible. The yield syntax is only slightly different, here's how to invoke the `cols` block:
```HTML
{{yield cols(class="col-xs-12") content}} <!-- <= notice the additional »content« at the end of the yield -->
  <p>This content will be wrapped.</p>
{{end}}

<!-- produces the following output -->
<div class="row">
  <div class="col-xs-12">
    <p>This content will be wrapped.</p>
  </div>
</div>
```

Performance when using this extensively is good because the blocks are parsed and cached upon the first import.

To sum up: put these blocks in a "\_form\_fields.jet" template, include it in your layout and build up your own block library to DRY up your templates!

#### Extending, importing, including and yielding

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

Including a template is the same as using partials in other template languages. All local and global variables are available to you in the included template and passing a context can be done by specifying it as the last argument in the `{{include}}` statement (as always, the context is optional):
```HTML
  <!-- file: "views/users/_user.jet" -->
  <div class="user">
    {{ .Firstname }} {{ .Lastname }}: {{ .Email }}
  </div>

  <!-- file: "views/users/index.jet" -->
  {{extends "layouts/application.jet"}}
  {{block body()}}
    {{range user := users}}
      {{include "users/_user.jet" user}}
    {{end}}
  {{end}}
```

If you're not sure whether the template you want to include does actually exist, you can use the new `{{includeIfExists}}` statement. It does not panic or throw an error when the template does not exist. It also comes in a second form that returns a boolean so you can react to the template not existing and fall back to default content. This might be good for CMSs and the like. Here's an example:
```HTML
  {{extends "layouts/application.jet"}}
  {{block body()}}
    {{includeIfExists "sidebars/"+user.ID+".jet" user}} <!-- no content if the template does not exist -->

    {{if ok := includeIfExists("sidebars/"+user.ID, user); !ok}} <!-- the second argument is the context (optional) -->
      <p>The template does not exist.</p>
    {{end}}
  {{end}}
```
You may also use this in a `{{block}}` definition.

When you define a block in a template that's not imported and pass an additional expression like ".Header" this is equivalent to: define the block and invoke the block with expression. Here's an example:
```HTML
{{block pageHeader() .Header}}
  {{ .Title }}
{{end}}
```

##### New in v2: relative template lookup

Given the directory tree described in the [Rendering templates section](Rendering-templates#loading-a-template) it's now possible to import and include templates relative to the template that's importing/including them:
```HTML
  <!-- file: "views/auth/_logo.jet" -->
  <img src="{{ .LogoURL }}" />

  <!-- file: "views/auth/login.jet" -->
  {{extends "layouts/application.jet"}}
  {{block body()}}
    {{include "_logo" company}}
  {{end}}
```

Also new is that you may leave out the template filename's extension if it ends with `.jet`, `.html.jet` or `.jet.html`.
