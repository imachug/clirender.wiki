# [[clirender|Home]] / [[Usage]] / [[Libraries]] / Query

```xml
<Use lib="Query" />
```

Extends [[Layout API]] by watching nodes, [[defines|Usage Defines]] and refs.


## `byTagName(Layout self, str name) -> list(Element)`

Returns elements by tag name. This only applies to nodes and generators, not user-defined elements.


## `byDefineName(Layout self, str name) -> list(Element)`

Returns roots of `<Define>`s with given name. This doesn't return `<Define>` nodes because they don't exist in DOM.


## `byRef(Layout self, str ref) -> Element?`

Returns element by its `ref`. If no such element was found, returns *None*.

---

- Dependencies:
None
- Dependents:
None