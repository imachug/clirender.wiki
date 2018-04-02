# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;AlignRight&gt;

`<AlignRight>` is a one-node container. It aligns the child to the right of itself.

Attributes:
1. width (required)
2. height (default: *None*)
3. bg (default: *None*)

Example:
```xml
<AlignRight width="40" bg="red">
    <StackPanel orientation="horizontal" bg="inherit">
        <Rect width="0" height="1" /> <!-- top offset -->
        <Switch />

        <Text bg="inherit" color="yellow">Hello world!</Text>
        <Rect width="2" height="0" /> <!-- right offset -->

        <Switch />
        <Rect width="0" height="1" /> <!-- bottom offset -->
    </StackPanel>
</AlignRight>
```