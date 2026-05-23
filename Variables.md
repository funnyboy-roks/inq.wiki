# Variables

A block called `variables` can be added to the configuration to specify variables that can be used throughout the program.

Variables must be specified with a value that is one of the following:

- string or number - Use the string value as the variable value (numbers
  are converted into strings)
- `env=<name>` - Read the environment variable and use that as the
  variable value
- `file="<path>"` - Read a file and use the trimmed version as the
  variable value

## Persisted Variables

Variables may be persisted by marking them with `persist`.

A persisted variable may persist forever, with `persist=#true` or for a
certain duration with `persist="<duration>"`, such as `persist="1h"`.

## Example

```kdl
variables {
    PORT 3000
    BASE_URL "http://localhost:${PORT}"
    USER env="USERNAME"
    PASSWORD file="password.txt"
    COOKIE "" persist=#true
}
```
