# [[clirender|Home]] / [[Usage]] / [[Libraries]] / Loops

```xml
<Use lib="Loops" />
```

Adds `<Range>` and `<For>` loops.

## &lt;Range&gt;

Attributes:

1. `from` (required)
2. `to` (required)
3. `step` (default: `1`)
4. `slot` (default: *None*)

Example:

```xml
<Range from="1" to="5" slot="i">
    <Text color="red"><Slot name="i" /></Text>
</Range>
```

Walks from `from` to `to` (inclusively) and executes the code inside, settings `slot` to current value. If `slot` is not set, the current value isn't saved.

## &lt;For&gt;

Attributes:

1. `in` (required)
2. `slot` (default: *None*)

`in` must be a list or a type that can be converted to a list. Current value is saved to `slot`. If `slot` is *None*, the value is not saved.

Example:

```
<For slot="value" :in="[1, 2, 3]">
    <Text color="yellow"><Slot name="value" />
</For>
```

---

- Dependencies:
None
- Dependents:
None