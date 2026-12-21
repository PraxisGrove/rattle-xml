# rattle-xml

Pure-Rattle **XXE-immune XML 1.0 parser**, namespace-aware element tree, and **escape-safe XML writer** for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **XXE & Billion-Laughs Immune Parser (`parse_xml`)** — Rejects `<!DOCTYPE` and `<!ENTITY` declarations by design, enforces bounded element nesting (`MAX_XML_DEPTH = 64`), and decodes predefined + decimal/hexadecimal Unicode character references (`&#...;`, `&#x...;`) and `<![CDATA[...]]>` sections.
- **Namespace-Aware Element Querying (`XmlElement`)** — Fast lookup helpers (`local_name`, `prefix`, `attr`, `child`, `children_named`, `child_text`, `text_content`).
- **Escape-Safe Serializer (`XmlWriter`, `escape_xml_text`, `escape_xml_attr`)** — Deterministic round-trip XML emission.

## Bazel Usage

```python
bazel_dep(name = "rattle_xml", version = "0.1.0")
git_override(
    module_name = "rattle_xml",
    remote = "https://github.com/PraxisGrove/rattle-xml.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
