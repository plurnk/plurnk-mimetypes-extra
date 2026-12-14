# plurnk-mimetypes-extra

Workspace monorepo housing the external `@plurnk/plurnk-mimetypes-*` packages consumed by [`@plurnk/plurnk-mimetypes`](https://github.com/plurnk/plurnk-service/tree/main/plurnk-mimetypes) and [`@plurnk/plurnk-service`](https://github.com/plurnk/plurnk-service):

| Family | Count | Role |
| --- | ---: | --- |
| `plurnk-mimetypes-grammar-*` | 28 | Reproducible prebuilt Tree-sitter `.wasm` grammar packages with `.grammar-source` and `.grammar-pin` provenance. |
| `plurnk-mimetypes-text-*` | 24 | Standalone ANTLR 4 (`antlr4ng`), Tree-sitter WASM, and pure-JS language handlers (`clojure`, `cmake`, `common-lisp`, `csharp`, `datalog`, `dockerfile`, `erlang`, `gherkin`, `graphql`, `mariadb`, `nix`, `perl`, `plsql`, `postgresql`, `prolog`, `protobuf`, `r`, `redis`, `sparql`, `sqlite`, `swift`, `terraform`, `tsql`, `vim`). |
| `plurnk-mimetypes-application-*` | 2 | Binary header-only ML container handlers (`gguf`, `safetensors`). |

Every workspace publishes individually under its `@plurnk/plurnk-mimetypes-*` package coordinate while sharing one root lockfile and toolchain.

## Lifecycle

```sh
npm install
npm run build
npm test
npm run verify:wasm
```
