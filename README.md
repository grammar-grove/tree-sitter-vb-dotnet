# tree-sitter-vb-dotnet

[![CI](https://github.com/grammar-grove/tree-sitter-vb-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-vb-dotnet/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for VB.NET, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [repowise-dev/tree-sitter-vb-dotnet](https://github.com/repowise-dev/tree-sitter-vb-dotnet), a fork of
[CodeAnt-AI/tree-sitter-vb-dotnet](https://github.com/CodeAnt-AI/tree-sitter-vb-dotnet), and detached from its fork
network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

## Limitations

- XML literals (`Dim x = <a/>`) are not parsed: matching their tags needs a scanner, which the grammar does not have.
- `#If`/`#Else` that splits a construct (two alternative `Class` headers sharing one `End Class`) is not parsed, since
  directives are read as statements without evaluating them.
- A bare `End` statement is only recognised when nothing but spaces follows it on the line.
- Some contextual keywords need `[brackets]` in places: `Async`, `Iterator` and `Custom` cannot name a field or start
  an assignment or a call, `Async` and `Iterator` cannot be read in an expression, `On` cannot start an assignment or a
  call, and `Await` cannot be assigned to.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
