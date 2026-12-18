---
name: Feature request
about: Something the library should do and does not
labels: enhancement
---

## What you need, and what for

<!-- The use case matters more than the proposed API: these libraries add
     capability on evidence from real consumers rather than speculation. -->

## Which layer it belongs to

<!-- The RDF libraries are strictly layered: parser (formats and data
     model) → record (the store and its read API) → sparql / shacl. A
     capability usually belongs to the lowest layer that can provide it. If
     you are asking an engine for something the record should expose, say
     so — that is a record issue with a consumer's evidence attached.
     odin-rdf-kv, the key/value store, stands apart from that stack: it
     imports nothing from the family and nothing in the family imports it. -->

## Scope check

<!-- Each project's README and vision list what is deliberately out of
     scope: servers and protocol layers, federation, inference, other
     serializations. If this looks like one of those, make the case. -->
