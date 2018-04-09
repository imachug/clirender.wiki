# [[clirender|Home]] / [[Usage]] / [[Libraries]] / TabSwitch

```xml
<Use lib="TabSwitch" />
```

Handles <kbd>TAB</kbd> and <kbd>CTRL</kbd><kbd>TAB</kbd> keypresses and changes focus to the next (or previous in case of <kbd>CTRL</kbd><kbd>TAB</kbd>) `<Focusable>` item. The current focused item has `:focused=True`.

Example:

```xml
<Define name="Button">
    <Focusable>
        <Text bg="blue" color="white"> <Slot name="focused" /> </Text>
    </Focusable>
</Define>

<StackPanel orientation="vertical">
    <Button />
    <Button />
    <Button />
</StackPanel>
```

When you press <kbd>TAB</kbd>, `True` jumps to the next button. You should usually use `<If>` to handle focus gracefully:

```xml
<Define name="Button">
    <Slot define="text" />

    <Focusable>
        <If :is="focused" then="yellow" else="blue" with="bg">
            <Text :bg="bg" color="white"> <Slot name="text" /> </Text>
        </If>
    </Focusable>
</Define>

<StackPanel orientation="vertical">
    <Button text="1" />
    <Button text="2" />
    <Button text="3" />
</StackPanel>
```

## &lt;Focusable&gt;

Attributes:

1. `disabled` (default: *False*)

When the `<Focusable>` node is disabled, it cannot be chosen, and when <kbd>TAB</kbd> is pressed, disabled items are ignored. When a node is disabled while being focused, the first focusable node is focused instead.

Events:

1. `onFocus(old)`

Called when the node is focused. `old` is the node that was previously focused. This is not called for pre-focused node (i.e. the first `<Focusable>` node).

2. `onBlur(new)`

Called when another node is focused, and this node was focused before. `new` is the new focused node.

---

- Dependencies:
  * [[KeyPress|Libraries KeyPress]]
- Dependents:
None