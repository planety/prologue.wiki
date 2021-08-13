## Basic example

**jester**
```nim
import htmlgen
import jester

routes:
  get "/":
    resp h1("Hello world")
```

**Prologue**
```nim
import htmlgen
import prologue

proc hello*(ctx: Context) {.async.} =
  resp h1("Hello world")

let app = newApp()
app.get("/", hello)
app.run()
```

## Routes
**jester**

```nim
import jester

get "/hello/@name":
  resp "Hello " & @"name"
```

**Prologue**

```nim
import prologue


proc hello*(ctx: Context) {.async.} =
  resp "<h1>Hello " & ctx.getPathParams("name", "Prologue")

var app = newApp()
app.addRoute("/hello/{name}", hello, HttpGet)
app.run()
```