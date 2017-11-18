Library `markdonw-it` was finally chosen as our markdown parser due to [#156](https://github.com/Lemoncode/LeanMood/issues/156).

This library represents the core of the parser to support markdown specification. However, syntax can be extended and enriched by the use of plugins. The following plugins have been evaluated successfully:

- `markdown-it-abbr` [v1.0.4] [5kB / 3kB minified]

- `markdown-it-checkbox` [v1.1.0] [3kB / 2kB minified]
- `markdown-it-emoji` [v1.4.0] [46,3kB / same minified]
- `markdown-it-footnote` [v3.0.1] [12kB / 6kB minified]
- `markdown-it-ins` [v2.0.0] [3kB / 2kB minified]
- `markdown-it-mark` [v2.0.0] [3kB / 2kB minified]
- `markdown-it-sub` [v1.0.0] [2kB / same minified]
- `markdown-it-sup` [v1.0.0] [2kB / same minified]
Subscript and superscript syntax.

Markdown example:
```
- 19^th^
- H~2~O
```
Render:
