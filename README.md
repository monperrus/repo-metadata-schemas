# repo-metadata-schemas

Schemas of `repo-metadata.toml`, a small file at the root of a repository. The root schema knows no
domain field: the file is a list of blocks, and each block pins its own schema by commit. Anyone can
host a block schema.

```toml
schema = "https://github.com/monperrus/repo-metadata-schemas/blob/<commit>/root.schema.json"

[links]
schema = "https://github.com/monperrus/repo-metadata-schemas/blob/<commit>/links.schema.json"
public_url = "https://example.org"

[codemeta]
schema = "https://github.com/codemeta/codemeta/blob/3657b0fa6c75cbf8e541ac1ab9af9acfb080f2c0/codemeta.jsonld"
developmentStatus = "active"
referencePublication = "https://doi.org/10.1000/example"
```

- [`root.schema.json`](root.schema.json): every table must have a `schema`, pinned to a full commit SHA.
- [`links.schema.json`](links.schema.json): `public_url`, and `private_url` for private
  repositories. Each is one URL or a list of URLs.
- [`deployment.schema.json`](deployment.schema.json): host, platform, app and deploy command.

A block schema is one of:

- a JSON Schema. `"x-private-only": true` means that the block, or the
  property that carries it, is allowed only in a private repository.
- a JSON-LD context, such as the one of [CodeMeta](https://codemeta.github.io) 4.0: keys must be terms
  of the context, terms of type `@id` hold URLs, and terms of type `Date` hold dates.
