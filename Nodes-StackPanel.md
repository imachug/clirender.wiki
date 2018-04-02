# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;StackPanel&gt;

`<StackPanel>` is a container.

Attributes:
1. `width` (default: *None*)
2. `height` (default: *None*)
3. `bg` (default: *None*)
4. `orientation` (default: `horizontal`)
5. `wspacing` (default: `0`)
6. `hspacing` (default: `0`)
7. `optimize` (default: `safe`)

`orientation` is the main axis. `wspacing` is the horizontal distance between items. `hspacing` is the vertical distance.

Example: *Draw a yellow rectangle next to a red rectangle*
```xml
<StackPanel>
    <Rect width="20" height="10" bg="red" />
    <Rect width="25" height="5" bg="yellow" />
</StackPanel>
```

Example: *Draw a yellow rectangle unders a red rectangle*
```xml
<StackPanel orientation="vertical">
    <Rect width="20" height="10" bg="red" />
    <Rect width="25" height="5" bg="yellow" />
</StackPanel>
```

Example: *Draw a yellow rectangle next to a red rectangle, both inside a green rectangle. The height is the sum of the height of the children, i.e. 15*
```xml
<StackPanel width="30" bg="green">
    <Rect width="20" height="10" bg="red" />
    <Rect width="25" height="5" bg="yellow" />
</StackPanel>
```

## Optimization

Pretend the following StackPanel:

```
+-------+-------+---------------+-------+
|       |       |               |       |
|   A   |   B   |       C       |   D   |
|       |       |               |       |
+-------+-------+---------------+-------+
```

### no/safe

`optimize=no`: If you change the size of B, the whole container will be rerendered, including A which isn't changed at all.

`optimize=safe`: If you change the size of B, then B, C and D will be rerendered.

### safe/agressive

`optimize=safe`: If you change the size of B by `3` and change the size of C by `-3`, then B, C and D will be rerendered.

`optimize=aggressive`: If you change the size of B by `3` and change the size of C by `-3`, then B and C will be rerendered.

---

See also: [[&lt;Switch&gt;|Nodes Switch]]