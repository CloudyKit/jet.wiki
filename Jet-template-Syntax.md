# Jet Template Syntax


#### Comments
```
Comments begin {* and ends with *}
```
#### Simple
```
    template {{.Name}}
```
#### Simple Block
```
{{block menu}}
    <ul>
    {{ range itens }}
        <li>{{.Text}}{{if len(.Children)}}{{yield menu .Children}}{{end}}</li>
    {{end}}
    <ul>
{{end}}
```

#### Extends,Import,Block and yield
```
{* Extends
 * extends when present is required to be the first statement in the template,
 * and you can only extend one template
 *}
{{extends "common/page.jet"}}

{* Imports
 * you can import as many as need, but keep in mind when you import a template the block already in your template
 * will be overlapped, and all imports are required to in the init of the file or after the extends statement
 *}
{{import "common/menu.jet"}} {**}

{* Blocks
 * are pieces of the template that can be invoked by name, think about they as subroutines,
 * and keep in mind the place where you define a block you also is invoking the defined block,
 * when your template extends another template the position of the block is indifferent as long the block
 * is not being defined inside another block.
 *}
{{block contentMain}}

    {* Yields
     * yields invokes the block by name, you can pass an expression to be used as the context
     * or the current context is passed
     *}
    {{yield menu .Menus}}

    {* Blocks
     * when you define a block and pass an adicional expression ".Header"
     * is equivalent to: define the block and invoke the block with expression
     *}
    {{block pageHeader .Header}}
    {{end}}
{{end}}
```

#### If,Else, Else if and Range
```
{* If
 * works as normal if of any language
 *}
{{if expression }}

{{end}}
{* If
 * Allow a assignment inside like in Go
 *}
{{if isOK:=expression; isOk }}

{{else if}}

{{else}}

{{end}}

{* Range is like a for range in Go *}
{{range .}}
{{end}}

{* you can do an assign in a range statement, this value will be assigned in every iteration *}
{{range value := . }}
{{end}}
{{range keyOrIndex,value := . }}
{{end}}

{{range index,value = . }}
{* You can define a else statement inside range statements, if the range has no iterations the else is executed *}
{{else}}
{{end}}


```