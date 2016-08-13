Advanced
===

There are a few primitives in Jet that you can use to improve performance or handle certain objects a little differently when it comes to rendering them into a template or iterating over them:

- fast functions by implementing a function with the signature `func(jet.Arguments) reflect.Value`
- custom iterator by implementing the interface `jet.Ranger`
- custom renderer by implementing the interface `jet.Renderer`
- custom escape handling by implementing a `SafeWriter` function with the signature `func(io.Writer, []byte)`

Each of these will now be explained with an example.

#### Fast functions

```go
var views = jet.NewHTMLSet("./views")

views.AddGlobalFunc("base64", func(a jet.Arguments) reflect.Value {
  a.RequireNumOfArguments("base64", 1, 1)

  buffer := bytes.NewBuffer(nil)
  fmt.Fprint(buffer, a.Get(0))

  return reflect.ValueOf(base64.URLEncoding.EncodeToString(buffer.Bytes()))
})
```

Tell Jet how many arguments your function is supposed to take (pass -1 for min/max if they are 0 or unlimited), it will panic with a descriptive error message if used incorrectly in a template. Via `a.Get(index)` you may request an argument by its index.

#### Custom renderer with `jet.Renderer`

An example of this is in the example project, see the [main.go](https://github.com/CloudyKit/jet/blob/master/example/main.go#L55).

```go
type tTODO struct {
  Text string
  Done bool
}

// Render implements jet.Renderer interface
func (t *tTODO) Render(r *jet.Runtime) {
  done := "yes"
  if !t.Done {
    done = "no"
  }
  r.Write([]byte(fmt.Sprintf("TODO: %s (done: %s)", t.Text, done)))
}
```

#### Custom ranger with `jet.Ranger`

An example of this is in the example project, see the [main.go](https://github.com/CloudyKit/jet/blob/master/example/main.go#L43).
