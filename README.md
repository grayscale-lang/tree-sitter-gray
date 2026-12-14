# tree-sitter-gray

Tree-sitter grammar for the [Grayscale programming language](https://github.com/grayscale-lang/Grayscale).

## Usage

- [GrayLS](https://github.com/grayscale-lang/grayls) builds this grammar for its Zed extension.
- Neovim can use the queries in `queries/` for highlighting, folding, indentation, scopes and textobjects (textobjects need `nvim-treesitter-textobjects` or `mini.ai`).

## Updating the Grammar

### Prerequisites

```bash
npm install -g tree-sitter-cli
```

### Making Changes

1. Edit `grammar.js`, then add or update a case in `test/corpus/features.txt`.

2. Regenerate the parser and run the tests:
   ```bash
   tree-sitter generate
   tree-sitter test
   tree-sitter parse path/to/file.gray
   ```

3. Update the files in `queries/` for any new or changed syntax.

4. Commit, including the generated files in `src/`.

5. In GrayLS:
   - After a grammar change, set `rev` in `zed-extension/extension.toml` to the new commit.
   - After a highlights change, copy `queries/highlights.scm` to `zed-extension/languages/gray/`.

## Structure

| File | Purpose |
|------|---------|
| `grammar.js` | Grammar definition |
| `src/scanner.c` | External scanner (hand-written) |
| `src/parser.c`, `src/grammar.json`, `src/node-types.json` | Generated, do not edit |
| `queries/highlights.scm` | Syntax highlighting |
| `queries/folds.scm` | Code folding |
| `queries/indents.scm` | Indentation |
| `queries/locals.scm` | Scopes, definitions and references |
| `queries/textobjects.scm` | Textobjects |
| `test/corpus/features.txt` | Parser tests |

## Related

- [Grayscale Programming Language](https://github.com/grayscale-lang/Grayscale)
- [GrayLS](https://github.com/grayscale-lang/grayls) - Language server using this grammar
