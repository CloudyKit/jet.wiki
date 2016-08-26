Rendering templates
===

In the [Getting started](Home#getting-started) section we had this piece of code as the last step to execute a template:

```go
  templateName := "home.jet"
  t, err := View.GetTemplate(templateName)
  if err != nil {
      // template could not be loaded
  }
  var w bytes.Buffer // needs to conform to io.Writer interface (like gin's context.Writer for example)
  vars := map[string]interface{}
  if err = t.Execute(&w, vars, nil); err != nil {
      // error when executing template
  }
```

What's the `vars` map there as the second parameter? And why did we pass `nil` as the third parameter? How are templates located and loaded? Let's start there.

#### Loading a template

When you instantiate a `Set` and give it the directories for template lookup it will not search them right away. Templates are located and loaded on-demand.

Imagine this tree of templates in your project folder:

```
├── main.go
├── README.md
└── views
    ├── common
    │   ├── _footer.jet
    │   └── _menu.jet
    ├── auth
    │   ├── _logo.jet
    │   └── login.jet
    ├── home.jet
    └── layouts
        └── application.jet
```

The `Set` might have been initialized in the main.go like this:
```go
  var View = jet.NewHTMLSet("./views"))
```

Jet loads templates relative to the lookup directory; to load the `login.jet` template you'd do:
```go
  t, err := View.GetTemplate("auth/login.jet")
```

Loading a template parses it and all included, imported or extended templates – and caches the result so parsing only happens once.

#### Reloading a template in development

While developing a website or web app in Go it'd be nice to not cache the result after loading a template so you can leave your Go app running and still make incremental changes to the template(s). For this Jet includes a development mode which disables caching the templates:
```go
  View.SetDevelopmentMode(true)
```

Be advised to disable the development mode on staging and in production to achieve maximum performance.

#### Passing variables when executing a template

When executing a template you are passing the `io.Writer` object as well as the variable map and a context. Both of these will be explained next.

The variable map is a `map[string]interface{}` for variables you want to access by name in your templates. You may also use the provided `jet.VarMap` which has a convenience method `Set(key, value)`:
```go
vars := make(jet.VarMap)
vars.Set("user", &User{})
```

You usually build up the variable map in one of your controller functions in response to an HTTP request by the user. One thing to be aware of is that the `jet.VarMap` is not safe to use across multiple goroutines concurrently because the backing type is a regular `map[string]reflect.Value`. If you're using wait groups to coordinate multiple concurrent fetches of data in your controllers or a similar construct you may need to use a mutex to guards against data races. The decision was made to not do this in the core `jet.VarMap` implementation for ease of use and also because it's not a common usage scenario.

Here's a basic implementation of a mutex-protected variable map that you can use if the need arises:

```go
// VarMapMx defines a mutex-protected jet.VarMap that's usable concurrently.
type VarMapMx struct {
  mx     sync.RWMutex
  varMap jet.VarMap
}

// NewVarMapMx returns an initialized VarMapMx instance that is ready to be used.
func NewVarMapMx() *VarMapMx {
  return &VarMapMx{varMap: jet.VarMap{}}
}

// Get returns the value for a key in the embedded jet.VarMap.
// The returned reflect.Value is not valid if the key does not exist.
func (scope *VarMapMx) Get(name string) reflect.Value {
  v, _ := scope.Lookup(name)
  return v
}

// Lookup returns the value for a key in the embedded jet.VarMap
// as well as whether the key was found or not.
func (scope *VarMapMx) Lookup(name string) (reflect.Value, bool) {
  scope.mx.RLock()
  defer scope.mx.RUnlock()
  v, ok := scope.varMap[name]
  return v, ok
}

// Set adds the key value pair in the embedded jet.VarMap.
func (scope *VarMapMx) Set(name string, v interface{}) *VarMapMx {
  scope.mx.Lock()
  defer scope.mx.Unlock()

  scope.varMap.Set(name, v)
  return scope
}

// SetFunc adds a jet.Func to the embedded jet.VarMap.
func (scope *VarMapMx) SetFunc(name string, v jet.Func) *VarMapMx {
  scope.mx.Lock()
  defer scope.mx.Unlock()

  scope.varMap.Set(name, v)
  return scope
}

// SetWriter adds a jet.SafeWriter to the embedded jet.VarMap.
func (scope *VarMapMx) SetWriter(name string, v jet.SafeWriter) *VarMapMx {
  scope.mx.Lock()
  defer scope.mx.Unlock()

  scope.varMap.Set(name, v)
  return scope
}

// GetVarMap returns the embedded jet.VarMap for use in template executions.
func (scope *VarMapMx) GetVarMap() jet.VarMap {
  return scope.varMap
}
```

Usage is the same as with the regular `jet.VarMap`:
```go
vars := NewVarMapMx()
vars.Set("user", &User{}).Set("userID", "1234")

if err = t.Execute(&w, vars.GetVarMap(), nil); err != nil {
    // error when executing template
}
```

Lastly, the context: the context is passed as the third parameter to the `t.Execute` template execution function and is accessed in the template using the dot. Anything can be used as a context but if you are rendering a user edit form it'd be best to pass the user as the context.

```HTML
<form action="/user" method="post">
  <input name="firstname" value="{{ .Firstname }}" />
</form>
```

Using a context can also be helpful when making blocks more reusable because the context can change while the template stays the same: `{{ .Text }}`.
