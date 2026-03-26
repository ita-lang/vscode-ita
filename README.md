# Glu Language for VS Code

Syntax highlighting, semantic theme, and snippets for the [Glu programming language](https://github.com/glutter/glu).

## Features

- **Semantic syntax highlighting** — colors teach best practices:
  - 🟢 Green/teal: value types, immutable (`struct`, `let`, `const`, `enum`, `trait`)
  - 🟠 Orange/coral: reference types, mutable (`class`, `var`)
  - 🟣 Purple: async/concurrency (`async`, `await`, `actor`, `spawn`)
  - 🔵 Blue: streaming (`stream`, `emit`)
  - 🔷 Cyan: functional (`match`, `guard`, `where`, `|>`, `>>`)
  - 🟡 Gold: error handling (`panic`, `?`, `Result`, `Option`)
  - 🔴 Red: unsafe/mutable (`unsafe`, `mut`, `!`)
- **76 unique colors** — no two tokens share a color
- **42 snippets** — `fn`, `struct`, `match`, `guard`, `actor`, `server`, etc.
- **Auto-closing** brackets, quotes, comments
- **Indentation** rules
- **Comment toggling** (`//` and `/* */`)

## Installation

### From VSIX (local)
```bash
cd editor/vscode
npx @vscode/vsce package
code --install-extension glu-language-0.1.0.vsix
```

### Manual
1. Copy this folder to `~/.vscode/extensions/glu-language`
2. Restart VS Code

## Snippets

| Prefix | Description |
|--------|-------------|
| `fn` | Function |
| `afn` | Async function |
| `sfn` | Stream function |
| `struct` | Struct (value type) |
| `class` | Class (reference type) |
| `enum` | Enum |
| `trait` | Trait |
| `impl` | Impl |
| `ext` | Extension |
| `actor` | Actor |
| `match` | Match expression |
| `guard` | Guard let |
| `for` | For in |
| `forr` | For range |
| `forawait` | For await |
| `import` | Import |
| `server` | HTTP server |
| `spawn` | Spawn actor |
| `pipe` | Pipe chain |
