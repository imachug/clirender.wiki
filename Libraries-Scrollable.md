# [[clirender|Home]] / [[Usage]] / [[Libraries]] / Scrollable

```xml
<Use lib="Scrollable" />
```

Adds `<Scrolled>` node.

## &lt;Scrolled&gt;

Attributes:

1. `x` (default: `0`)
2. `y` (default: `0`)

Example:

```xml
<Scrolled y="2">
    <StackPanel orientation="vertical">...</StackPanel>
</Scrolled>
```

In this case, if `<StackPanel>` has much content, by changing `y` of `<Scrolled>` you can scroll `y` characters down.

---

- Dependencies:
None
- Dependents:
None