# Basic example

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