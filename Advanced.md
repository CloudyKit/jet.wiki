Advanced
===

There are a few primitives in Jet that you can use to improve performance or handle certain objects a little differently when it comes to rendering them into a template or iterating over them:

- fast functions by implementing a function with the signature `func(Arguments) reflect.Value`
- custom iterator by implementing the interface `jet.Ranger`
- custom renderer by implementing the interface `jet.Renderer`
- custom escape handling by implementing a `SafeWriter` function with the signature `func(io.Writer, []byte)`

Each of these will now be explained via an example.
