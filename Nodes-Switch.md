# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;Switch&gt;

`<Switch />` can be used inside `<StackPanel>` only. After several nodes were rendered along the main axis, `<Switch />` will return to the beginning of the main axis and jump down along the alternate axis.

Example: *Draw red and green rectangles on the first row and blue and yellow rectangles in the second row*
```xml
<StackPanel orientation="horizontal">
    <Rect width="4" height="2" bg="red" />
    <Rect width="4" height="2" bg="green" />
    <Switch />
    <Rect width="4" height="2" bg="blue" />
    <Rect width="4" height="2" bg="yellow" />
</StackPanel>
```

`<Switch />` will not help you to draw a table if the size of the items is different. For example:
```xml
<StackPanel orientation="horizontal">
    <Rect width="4" height="3" bg="red" />
    <Rect width="8" height="2" bg="green" />
    <Switch />
    <Rect width="8" height="2" bg="blue" />
    <Rect width="4" height="3" bg="yellow" />
</StackPanel>
```


## Stretch

`stretch` can be used as width or height on `<StackPanel>` children. This can only be used with `<Switch />` nodes.

Example: *Make E the size of A + B + C + D*
```xml
    <StackPanel orientation="horizontal">
        <A /><B /><C /><D />
        <Switch />
        <E width="stretch" />
    </StackPanel>
```

`stretch` is the size of the main axis. So, when you need the alternate axis (i.e. make all the items the same width), you can use the following trick:
```xml
    <StackPanel orientation="horizontal">
        <A width="200" /><Switch />
        <B width="stretch" /><Switch />
        <C width="stretch" /><Switch />
        <D width="stretch" /><Switch />
        <E width="stretch" />
    </StackPanel>
```

Example:
```xml
<StackPanel orientation="horizontal">
    <Rect width="stretch" height="1" bg="blue" />
    <Switch />
    <StackPanel orientation="vertical">
        <Rect width="2" height="stretch" bg="blue" />
        <Switch />
        <Rect width="3" height="2"></Rect>
        <Switch />
        <Rect width="10" height="stretch" bg="blue" />
    </StackPanel>
    <Switch />
    <Rect width="stretch" height="5" bg="blue" />
</StackPanel>
```

---

See also: [[&lt;StackPanel&gt;|Nodes StackPanel]]