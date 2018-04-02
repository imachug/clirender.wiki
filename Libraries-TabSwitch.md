# [[clirender|Home]] / [[Usage]] / [[Libraries]] / TabSwitch

```xml
<Use lib="TabSwitch" />
```

Handles <kbd>TAB</kbd> keypresses and changes focus to the next `<Focusable>` item. The current focused item has `:focused=True`.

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

---

- Dependencies:
  * [[KeyPress|Libraries KeyPress]]
- Dependents:
None