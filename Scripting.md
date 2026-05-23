# Scripting

Scripting is done using the
[Rhai](https://rhai.rs/book/language/comments.html) language in two main
locations

## String Interpolation

Most strings can be interpolated using the `${expression}` syntax.  The
specified rhai expression must return a value that can be converted into
a string.

In the interpolation expressions, all variables are injected into the
scope.

### Example

With this config file:

```kdl
variables {
    BASE_URL "https://example.com"
}

queries {
    foo GET "${BASE_URL}/foo"
}
```

The URL for the `foo` query will expand to `https://example.com/foo`.

Variable definitions may refer to other variables, but they may not
refer to themselves, directly or indirectly.

```kdl
variables {
    PORT 3000
    BASE_URL "http://localhost:${PORT}" // Valid

    FOO "hello ${FOO}" // Invalid

    BAR "hello ${BAZ}" // Invalid
    BAZ "${BAR} world" // Invalid
}
```

Because these are expressions, more complicated functionality may be
used:

```kdl
variables {
    PORT 443 // this is converted to a string
    BASE_URL #"${ if port == "443" { "https" } else { "http" } }://example.com${ if port == "443" { "" } else { ":" + PORT } }"#
}
```
