This rule provides best practice and guidelines for using Exa Search and Ref for research.

## Priority Order

1. Prefer Exa overall. Within exa, call `get_code_context_exa` first for code-aware context
2. Use `web_search_exa` only if `get_code_context_exa` does not surface useful results.
3. Use `ref` when explicitly asked, or if results from Exa contradict, or after two unsscessful attempts to fix an external API/library where documenentation changes are suspected due to model cut-off.

## Ref Usage Best Practices

- Use only `ref_search_documentation` for Ref lookups.
- Never use `search_docs` or `my_docs`
- Use `ref_read_url` to read primary  docs pages (official documentation, quickstarts, readmes, or API docs) when:
 * The user requests specific docs/quickstart/readmes, or
 * They would materailly clarify what is returned by Exa