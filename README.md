# csv

CSV parser and writer for Velocodex. Pure Velo, no dependencies.

Handles quoted fields, escaped quotes (`""`), embedded commas/newlines,
CRLF/LF/CR line endings, UTF-8 BOM, and custom single-byte delimiters.

## Installation

```toml
[dependencies]
csv = "github:ZFOURTYONE2716/velo-csv"
```

Or use a local path while developing:

```sh
velocodex add local:../csv csv
```

## Usage

```velo
import "pkg:csv" as csv

let rows = csv.parse("name,age\nAda,36\nLin,29")
println(rows[1][0])          // Ada

let text = csv.stringify([["name", "note"], ["Ada", "hello, world"]])
println(text)
// name,note
// Ada,"hello, world"
```

## API

| Function | Description |
|---|---|
| `parse(text) -> [[Str]]` | Parse comma-separated CSV text into rows of fields |
| `parse_with(text, sep) -> [[Str]]` | Parse using a custom single-byte delimiter |
| `parse_delimiter(text, sepByte) -> [[Str]]` | Parse using an ASCII delimiter byte code |
| `stringify(rows) -> Str` | Serialize rows to CSV text with CRLF line endings |
| `stringify_with(rows, sep) -> Str` | Serialize with a custom delimiter |
| `stringify_delimiter(rows, sepByte) -> Str` | Serialize using a byte-code delimiter |
| `needs_quote(field, sepByte) -> Bool` | Return true when a field needs quoting |

## Behavior

- Quoted fields keep leading/trailing spaces and may contain `,`, `"`, `\r`, `\n`.
- `""` inside a quoted field becomes one `"`.
- A trailing empty field such as `a,b,` is preserved.
- Quoted fields start only when the field begins with `"`.
- An empty input string parses to zero rows.