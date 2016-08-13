Built-in functions
===

Some functions are available to you in every template. They may be in invoked as regular functions (`lower("TEST") // "test"`) or, which is preferred, as pipelines which also allows chaining: `{{ "test  "|upper|trimSpace }} // "TEST"`.

For documentation on how to add your own (global) functions see [[global variables and functions|Global-variables-functions]].

#### isset / len

These are frequently used. `isset` can be used to check against truthy or falsy expressions, whereas `len` can count elements in arrays, channels, slices, maps, and strings. When used on a struct argument it returns the number of fields.

##### New in v2: check for map key existence
```HTML
{{isset(.["non_existant_key"]) ? "key does exist" : "key does not exist"}} <!-- will print "key does not exist" -->
```

The example above uses the context but of course this also works with maps registered on the variable map.

#### from go's `strings` package
- lower (`strings.ToLower`)
- upper (`strings.ToUpper`)
- hasPrefix (`strings.HasPrefix`)
- hasSuffix (`strings.HasSuffix`)
- repeat (`strings.Repeat`)
- replace (`strings.Replace`)
- split (`strings.Split`)
- trimSpace (`strings.TrimSpace`)

#### escape helper
- html (`html.EscapeString`)
- url (`url.QueryEscape`)
- safeHtml (escape HTML)
- safeJs (escape JavaScript)
- raw, unsafe (no escaping)
- writeJson, json to dump variables as JSON strings

#### on-the-fly map creation
- map: `map(key1, value1, key2, value2)` – use with caution because accessing these is slow when used with lots of elements and checked/read in loops.
