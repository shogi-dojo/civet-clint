# Compatibility Matrix

This document outlines the supported runtime environments, compiler dependencies, dialect options, and configuration boundaries for `civet-clint`.

---

## Compatibility Summary

| Dimension | Supported / Tested | Status & Notes |
|---|---|---|
| **Civet Compiler** | Project `@danielx/civet` or bundled `0.11.16`; tested `0.11.5`, `0.11.15`, `0.11.16` | Clint resolves the compiler from the linted project by default, falls back to its bundled `0.11.16`, and supports forcing the bundled compiler with `"compiler": "bundled"`. Other versions produce a warning. |
| **Node.js Runtime** | `>=20.0.0` | Tested in continuous integration across Node.js **20.x**, **22.x**, and **24.x**. |
| **Operating Systems** | Linux (CI), macOS (consumer validation) | Windows-style paths and CRLF preservation have unit coverage, but native Windows execution is not yet CI-validated. |
| **Presets** | `default`, `coffee-react`, `coffee-to-standard` | Neutral style, Coffee/React style, and a transitional CoffeeScript-to-standard migration path. |
| **Frameworks** | React and Solid (JSX) | JSX attribute rewrites are dial-independent; the class shorthand follows the active `react` option. |
| **Config Discovery** | `clint.config.json`, `.clintrc.json`, `.clint.json` | Auto-discovered in order from the repository root. Custom config paths supported via `--config <path>`. |
| **Civet Config Adapter** | `civet.json`, `civetconfig.json`, `.civetconfig.json` | Clint auto-discovers these three static JSON names, the nearest from the working folder up; broader Civet config formats are not yet supported. |
| **Interfaces** | CLI (`clint`), Node.js ESM API, Plugin API | Full CLI suite, typed programmatic exports, and modular `RuleRegistry` / `Plugin` interfaces. |

---

## Compiler Dependency & Raw AST

`civet-clint` uses `@danielx/civet` to parse Civet source files and compile candidates during safety verification. It resolves the project's dependency from the Clint config directory (or current working directory when no config is found), then falls back to the bundled compiler. Set top-level `"compiler": "bundled"` to force the bundled copy; per-file overrides accept the same setting.

- **AST Shape:** Clint consumes the raw AST produced by `compile(source, { ast: "raw" })`. Because raw AST shapes are not a frozen public API, the syntax adapter is tested against `0.11.5`, `0.11.15`, and `0.11.16`, including the JSX attribute shape change in `0.11.16`.
- **Compiler Dials:** Rules declare required compiler features in `meta.capabilities` (e.g. `autoLet`, `react`, `coffeeRange`, `coffeeIsnt`). When a required dial flag is absent in the project's configuration, Clint automatically skips the rule instead of proposing invalid syntax.

---

## Configuration Support Boundary

### Clint Configuration
Clint automatically discovers the following configuration files in order:
1. `clint.config.json`
2. `.clintrc.json`
3. `.clint.json`

For non-standard paths or names, pass `-c` / `--config <path>`.

### Civet Project Configuration
Clint's current adapter auto-discovers and reads `civet.json`, `civetconfig.json`, or `.civetconfig.json`: the nearest one, looking in the working folder and then each parent. A `civetConfig` in `clint.config.json` still overrides the search. The dotted `.civetconfig.json` form is recognized by Civet 0.11.15's official config loader as well as by Clint. `civet.json` remains supported for existing Clint consumers, but it is not one of Civet's standard config names.

> [!NOTE]
> **Scope of Civet Config Support:**
> Clint currently supports only these static JSON configuration files. Civet itself supports additional standard names, a `.config` directory, package configuration, and executable or YAML formats; adopting that full discovery/loading surface is future work.
> The following are currently **out of scope**:
> - Dynamic JavaScript/TypeScript/YAML config files (`civet.config.js`, `civet.config.ts`, `civet.yaml`).
> - Automatic expansion of umbrella options like `coffeeCompat` or `esCompat` into their constituent parse options. (Individual flags must be explicitly enabled if required by rules).
> - Custom compiler loaders or transpile hooks.

---

## Dial & Preset Matrix

| Preset | Purpose | Required Compiler Options | Default Rules |
|---|---|---|---|
| `default` | Standard, neutral Civet style | `{}` (none required) | `style/prefer-word-operators`<br>`style/prefer-concise-arrow`<br>`style/no-mixed-interpolation`<br>`style/no-trailing-semicolons` |
| `civet-idiomatic` | Standard, modern Civet idioms (Erik Demaine guide) | `{}` | 31 rules covering concise operators, declarations, condition/loop style, JSX shorthands, and syntax forms. |
| `coffee-react` | Idiomatic CoffeeScript-feel Civet + React | `{ "autoLet": true, "coffeeComment": true, "coffeeIsnt": true, "coffeeRange": true, "react": true }` | CoffeeScript-compatible syntax, `#` comments, and React JSX shorthands. |
| `coffee-to-standard` | Migrate legacy CoffeeScript-compatible source toward neutral Civet | `{ "autoLet": true, "coffeeComment": true, "coffeeIsnt": true, "coffeeRange": true, "react": true }` | Neutral rules plus compiler-identical `#` → `//`, `isnt` → `is not`, `:=` → `const`, and exported auto-bindings → `export let`. |

The migration preset intentionally keeps legacy parser options enabled while source is
being rewritten. After the migration check is clean, disable the corresponding
compiler options and switch to `default`; Clint does not mutate `civet.json` itself.
`style/prefer-is-not` is reported as skipped while `coffeeNot` remains enabled because
under that dial `is not` does not mean inequality.

---

- `lintSource(source, options)`: In-memory linting and compiler-equivalence verification.
- `lintFile(filePath, options)`: File-based linting and atomic writing.
- `rewriteFile(filePath, options)`: Conversion of JS/TS files to Civet with safety check, atomic rename, and in-place fixing.
- `loadConfig(explicitConfigPath?, cwd?, registry?)`: Configuration resolution with inheritance and overrides.
- `resolveConfigForFile(config, filePath, cwd?, registry?)`: Per-file override resolution.
- `RuleRegistry`, `createDefaultRuleRegistry()`: Extensible rule registry and plugin execution.

---

## Compiler Equivalence & Output Deltas

By default, Clint enforces strict, byte-for-byte identity on compiled JS output before accepting any autofix. For non-byte-identical transforms, rules may declare bounded output deltas verified against an independently compiled reference source:

| Output Delta | Rules | Permitted Difference |
|---|---|---|
| `quote-style` | `style/prefer-terse-imports` (opt-in `unquoteSingleQuotes`) | Module specifier quote character normalization (`'` ↔ `"`). |
| `semicolon-style` | `style/no-trailing-semicolons` | Trailing statement semicolons and trailing line whitespace. Semicolons altering AST semantics (e.g. statement blocks reparsed as object literals) remain strictly rejected. |
| `inequality-style` | `style/prefer-unless` | Whole-condition `!(a === b)` vs. `a !== b` output for `if a is not b`. |
| `new-call-style` | `style/prefer-new-shorthand` | Empty constructor parentheses, retaining grouping for chained member/index access. A `new X` that is a call's argument (`f(new X) : y`) is not a grouping and is left alone. |
| `block-brace-style` | `style/prefer-postfix-conditional`, `style/prefer-switch`, others | A single-statement block's braces after `)` or `else` (`else { return x }` vs `else return x`). |
| `placeholder-param` | `style/prefer-ampersand-shorthand` | A single direct-property callback parameter and its reference canonicalized to `$`; disabled unless explicitly opted in. |
| `range-loop` | `style/prefer-range-loop` | The hidden counter and per-iteration binding emitted for Civet ranges normalized to the equivalent guarded C-style loop. A counter whose body never mentions it (or `_`) is canonicalized to `_`, so `for i of [0..<n]` and `for _ of [0..<n]` are the same loop. |
| `function-declaration` | `style/prefer-function-declaration` | A guarded named const arrow block canonicalized to a function declaration. |
| `conditional-return` | `style/prefer-implicit-return` | A returned ternary (`return (c? a : (b || d))`) in Civet's if/else layout (`if (c) { return a} else return b || d`), which is what the same `if c then a else b` emits as a function's last statement. Only a ternary with one top-level `?`/`:` pair, a condition without an assignment or arrow, and an alternative without a comma; the pair of parens the ternary adds around a branch is dropped, an object literal's is kept. |
| `arrow-paren-style` | `style/prefer-implicit-arrow-arg` | The doubled parentheses Civet emits for `f (=> x)` (`f((() => x))`) dropped to `f(() => x)`. Only a single arrow closed directly by the call's paren qualifies; a top-level comma inside, a second argument, or any other parenthesised expression stays a mismatch. Declared only when such a site is fixed. |
| `whitespace-style` | `style/prefer-implicit-object-arg`, `style/prefer-indented-blocks`, `style/prefer-bare-conditions`, `style/prefer-switch`, `style/prefer-unclosed-jsx`, others | Layout only: whitespace outside strings, comments, template literals and regex literals, except where it separates two word characters. For `style/prefer-implicit-object-arg` this is the space inside the braces (`{ a: 1 }` vs `{a: 1}`). |
