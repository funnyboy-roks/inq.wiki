# Client Configuration

The http client may be configured using a client block.

The following properties are supported

| Name              | Value                | Description                                                                                                                                | Default           | Restrictions                             |
| ----------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- | ---------------------------------------- |
| `headers`         | Header Map           | Set default headers for each query to use. The header may be overridden by the query or unset by prefixing the name with `~` (See example) | Empty             |                                          |
| `redirect`        | `limit=<integer>`    | Limit the number of redirects, set `limit=0` to disallow redirects                                                                         | 10                | integer must be within `[0, 64]`.        |
| `timeout`         | Duration or `#false` | Set the timeout of the request, duration is a string like `"1m"`, `#false` means there is no timeout.                                      | 30s               |                                          |
| `connect-timeout` | Duration or `#false` | Set the timeout of the connection, duration is a string like `"1m"`, `#false` means there is no timeout.                                   | #false            |                                          |
| `interface`       | string               | Set the name of the interface that the http client should use when establishing a connection                                               | Default Interface | Only availible on Unix platforms ([ish]) |

[ish]: https://github.com/funnyboy-roks/inq/blob/main/src/config.rs#L495-L506

## Example

```kdl
client {
    headers {
        User-Agent "Some header value"
        Authorization "Bearer 0123456789abcdefghijklmnopqrstuvwxyz"
    }
    redirect limit=5
    timeout #false
    connect-timeout "10s"
    interface "eth0"
}

queries {
    foo GET "https://..." {
        headers {
            ~Authorization // Unset the Authorization header
            // User-Agent is implicitly here
        }
    }
}
```
