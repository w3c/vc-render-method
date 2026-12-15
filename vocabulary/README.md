# Render Method Summary Vocabulary

This directory holds the RDFS vocabulary, and the JSON-LD context generated from
it, for the `summary` render suite of the
[Verifiable Credential Rendering Methods](../index.html) specification.

- `vocabulary.yml`: the vocabulary definition. _Any change to the vocabulary must
  be made in this file._ See the [yml2vocab](https://github.com/w3c/yml2vocab)
  documentation for the format.
- `template.html`: the [ReSpec](https://respec.org/docs/) template used to
  generate the human readable vocabulary document.
- `v1rc1.jsonld`: the generated JSON-LD context, published at
  `https://www.w3.org/ns/credentials/render-method/summary/v1rc1`. It is included in the
  specification, so it is committed.

## Generating the vocabulary files

```sh
npm install yml2vocab
./node_modules/.bin/yml2vocab -c -v vocabulary/vocabulary.yml -t vocabulary/template.html
cp vocabulary/vocabulary.context.jsonld vocabulary/v1rc1.jsonld
```

The other generated files (`vocabulary.html`, `vocabulary.ttl`,
`vocabulary.jsonld`, and `vocabulary.context.jsonld`) are not committed.
