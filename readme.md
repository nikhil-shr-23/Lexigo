# Lexigo

[![Go Reference](https://pkg.go.dev/badge/github.com/webshrej/lexigo.svg)](https://pkg.go.dev/github.com/webshrej/lexigo)
[![Go Report Card](https://goreportcard.com/badge/github.com/webshrej/lexigo)](https://goreportcard.com/report/github.com/webshrej/lexigo)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Lexigo** is a fast, extensible lexical analyzer (tokenizer) for Go and domain-specific languages.  
It transforms source code into structured tokens — the foundation for compilers, interpreters, DSLs, configuration parsers, and code analysis tools.

---

## ✨ Features
- **50+ token types** covering keywords, operators, punctuation, numbers, strings
- **Multiple number formats**: decimal, float, hex, binary, octal, scientific notation
- **Advanced string handling**: escape sequences, raw backtick strings, char literals
- **Configurable via JSON**: extend with custom keywords/operators without rebuilding
- **Error recovery**: reports issues without stopping tokenization
- **UTF-8 Unicode support**: international identifiers included
- **High performance**: single-pass with minimal allocations
- **Tested extensively**: 1700+ tokens validated across real-world code

---

## 🚀 Quick Start

```go
package main

import (
    "fmt"
    "github.com/webshrej/lexigo/lexigo"
)

func main() {
    source := `let total = 42 + 3.14 * count;`
    lexer := lexigo.NewLexer(source)

    for {
        token := lexer.NextToken()
        if token.Type == lexigo.EOF {
            break
        }
        fmt.Printf("%-12s %-10s (Line %d, Col %d)\n",
            token.Type, token.Literal, token.Line, token.Column)
    }
}
```

**Output:**
```
LET          let        (Line 1, Col 1)
IDENT        total      (Line 1, Col 5)
=            =          (Line 1, Col 11)
NUMBER       42         (Line 1, Col 13)
+            +          (Line 1, Col 16)
NUMBER       3.14       (Line 1, Col 18)
*            *          (Line 1, Col 23)
IDENT        count      (Line 1, Col 25)
;            ;          (Line 1, Col 30)
```

---

## ⚙️ Configuration Example

**config.json**
```json
{
  "additionalKeywords": {
    "async": "ASYNC",
    "await": "AWAIT"
  },
  "additionalOperators": {
    "**": "POWER"
  }
}
```

**Usage**
```go
lexer := lexigo.NewLexerWithConfig(source, "config.json")
```

---

## 🛠️ CLI

Lexigo ships with a CLI tool to analyze files:

```bash
# Analyze file
go run cmd/main.go yourfile.go

# Run test suite
go run cmd/main.go test.lang
```

Provides:
- Token stream with positions
- Summary statistics
- Error reporting with suggestions

---

## 📦 Installation
```bash
go get github.com/webshrej/lexigo
```
Requirements: Go 1.21+

---

## 🧪 Tests
```bash
git clone https://github.com/webshrej/lexigo.git
cd lexigo
go test ./lexigo
```

---

## 📜 License
MIT License – see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments
Lexigo was inspired by classic interpreters such as Thorsten Ball’s *Monkey* lexer, then expanded into a modern configurable toolkit.
