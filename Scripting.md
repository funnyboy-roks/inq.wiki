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
used, if needed:

```kdl
variables {
    PORT 443 // this is converted to a string
    BASE_URL #"${ if port == "443" { "https" } else { "http" } }://example.com${ if port == "443" { "" } else { ":" + PORT } }"#
}
```

## post-script

In a query, a post-script may be specified that runs _after_ a request
has been completed.

The script is provided with the following global variables:


    pub status: u16,
    pub version: Version,
    pub url: String,
    pub remote_addr: Option<SocketAddr>,
    pub headers: HeaderMap<HeaderValue>,
    pub content_length: Option<u64>,
    pub body: ScriptBody,

- `response` - the response from the API endpoint, with the following
  fields/methods
  - `response.status` - the returned status of the endpoint
  - `response.url` - the url for the request
  - `response.headers` - a map of the headers returned from the endpoint
  - `response.json()` - get the body as json, fails if it is not json
  - `response.text()` - get the body as text, fails if it is not text
- `vars` - a mutable map of the persistent variables so that they may be
  updated.  Each variable may be updated in the following ways
  (replacing `VARIABLE` with the name of the variable):
  - `vars.VARIABLE = <string>` - set the variable to a string value
    and reset its expiration time to the default specified in the config
  - `vars.VARIABLE.value = <string>` - set the value of the variable
    without changing its expiration time
  - `vars.VARIABLE.expires_at = <datetime>` - set the expiration time
    for a variable without changing its value

And the following functions are defined in the scope:

- `parse_cookie(string)` - A utility for parsing cookie information from a
  cookie string which returns a `Cookie` with the following fields
  - `cookie.name` - The name of the cookie
  - `cookie.value` - The value of the cookie
  - `cookie.expires` - The datetime at which the cookie expires

### Example

Here is a simple example of a login request that automatically saves the
cookie returned by the login endpoint for use in other queries.

```kdl
variables {
    BASE_URL "https://..."
    COOKIE "" persist=#true // the duration of the persistence is set in the post-script
}

queries {
    login POST "${BASE_URL}/login" {
        body json="""
        {
            "username": "john_smith",
            "password": "Bl@iddDrwg"
        }
        """
        post-script #"""
        let cookie = parse_cookie(response.headers["set-cookie"]);
        vars.COOKIE.value = cookie.value;
        vars.COOKIE.expires_at = cookie.expires;
        """#
    }
}
```
