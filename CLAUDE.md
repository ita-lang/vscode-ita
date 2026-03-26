# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with the Itá VS Code extension.

## O que é

Extensão VS Code para a linguagem Itá. Inclui syntax highlighting (TextMate grammar), tema semântico com 76 cores únicas, e 42 snippets.

## Arquivos

- `package.json` — Manifesto da extensão
- `syntaxes/glu.tmLanguage.json` — TextMate grammar (78 patterns, 27 categorias)
- `themes/glu-theme.json` — Tema "Glu Semantic" (76 cores únicas)
- `snippets/glu.json` — 42 snippets (fn, struct, match, guard, actor, etc.)
- `language-configuration.json` — Brackets, comments, indentation

## Tema semântico — famílias de cores

- Verde/teal: value types (`struct`, `let`, `const`, `enum`, `trait`)
- Laranja/coral: reference types (`class`, `var`)
- Roxo: async/concorrência (`async`, `await`, `actor`, `spawn`)
- Azul: streaming (`stream`, `emit`)
- Ciano: funcional (`match`, `guard`, `where`, `|>`, `>>`)
- Ouro: error handling (`panic`, `?`, `Result`, `Option`)
- Vermelho: unsafe (`unsafe`, `mut`, `!`)

## Build e instalar

```bash
npx @vscode/vsce package
code --install-extension glu-language-0.1.0.vsix
```

## Nota

A extensão de arquivo é `.glu`. O nome da linguagem registrada no VS Code é "Glu".
