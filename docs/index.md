# docs index

entrypoints:
- [changelog](../CHANGELOG.md)
- [contributing](../CONTRIBUTING.md)

how to use this tool:

- fetch a schema from a live infrahub instance or read from a file
- produces an entity-relationship diagram in graphviz dot, mermaid, plantuml, or
  d2 format
- pipe dot output to `dot` for png, svg, or pdf rendering

quick start:

```bash
# from a live instance
INFRAHUB_URL=http://localhost:8000 INFRAHUB_TOKEN=... infrahub-erd > schema.dot
dot -Tpng schema.dot -o schema.png

# from a file
infrahub-erd --schema-file /path/to/schema.graphql > schema.dot
```

output formats:

`--format` selects the diagram syntax: `dot` (the default), `mermaid`,
`plant-uml`, or `d2`. render dot output with graphviz; the mermaid, plantuml,
and d2 output render with their respective tools.

filtering:

`--include` and `--exclude` take a regex matched against entity names. include
keeps only matching entities, exclude drops matching entities, and when both are
given include is applied first. relationships to filtered-out entities are
pruned so no dangling edges remain.

branch:

`--branch <name>` fetches the schema from a specific branch of a live instance;
it is ignored when reading from `--schema-file`.

entity detection:

when any object type in the schema implements `CoreNode` or `CoreGroup`, the
entities are the object types that implement one of the two. a schema where none
does, such as a partial or hand-written one, falls back to taking every object
type with an `id` field.

either way, these object types are never entities:

- attribute wrappers: the types implementing `AttributeInterface`, such as
  `TextAttribute` and `Dropdown`. only when no type in the schema implements it
  does the name decide, and every `*Attribute` type counts as a wrapper
- the profile kinds infrahub generates, which implement `CoreProfile`
- root types and `PageInfo`, by name: `Query`, `Mutation`, `Subscription`
- edge and connection types, by name prefix: `NestedEdged*`, `NestedPaginated*`,
  `Edged*`, `Paginated*`

a field is a relationship when its type is a drawn entity, or a drawn entity's
name behind one of infrahub's prefixes: `NestedPaginated`, `NestedEdged`,
`Paginated`, `Edged` or `Related`. the two `Paginated` prefixes and list types
mean many, everything else means one.

generics:

infrahub emits its generics (`CoreGroup`, `CoreGenericRepository`,
`BuiltinIPNamespace`, …) as graphql interfaces rather than object types. a
generic is drawn as an entity (with its own attributes and relationships)
when some entity, or the profile infrahub generates for it, has a relationship
pointing at it, so relationships whose target is a generic appear in the
diagram instead of being dropped. a generic nothing points at is left out, as
is `AttributeInterface`, whose implementors stay attribute wrappers.

each entity that implements a drawn generic gets an inheritance edge pointing at
it, in a notation distinct from a relationship edge: a dashed hollow-headed
arrow in dot, `--|>` in plantuml, and a dashed `is a` arrow in d2. mermaid's er
syntax has no inheritance arrow, so the edge is spelled as a non-identifying
`}o..||` relationship labelled `is a`. `CoreNode` is left out: every infrahub
node implements it, so the edge would say nothing. `CoreGroup` is drawn, because
only the group types implement it; nodes reach groups through
`member_of_groups`/`subscriber_of_groups` instead. an inheritance edge whose
generic the diagram does not draw, or that `--include`/`--exclude` filtered out,
is pruned with it.

graphql makes an implementor re-declare every field of the generics it
implements. a member it inherits unchanged from a generic it has an inheritance
edge to is drawn on the generic only: an attribute with the same name and type,
or a relationship with the same field name, target and cardinality. a member the
implementor changes stays in its own box, and so does everything it shares with
a generic that is not drawn or was filtered out. an implementor that adds
nothing is drawn as an empty box.

infrahub gives every node a `member_of_groups`, `subscriber_of_groups` and
`profiles` field. these resolve for every entity at once, so they are not drawn;
including them would collapse the diagram into a star around `CoreGroup` and
`CoreProfile`. the profile kinds infrahub generates, the object types that
implement `CoreProfile`, are not drawn either, and neither are the `ancestors`
and `descendants` of a hierarchical kind, which infrahub computes from its
`parent` and `children`.

attributes:

fields whose types are attribute wrappers render as attributes on the entity. a
field whose type is a graphql `enum` is shown as an attribute too, with its
allowed values listed inline: an
`enum DeviceStatus { ACTIVE MAINTENANCE DECOMMISSIONED }` used as
`status: DeviceStatus` renders as
`DeviceStatus(ACTIVE,MAINTENANCE,DECOMMISSIONED)`, so the choices stay visible in
the diagram instead of hidden behind the type name. mermaid output separates the
values with `-` instead of `,`.
