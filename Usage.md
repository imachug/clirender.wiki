`clirender` should usually be used with XML. After a valid clirender-XML document is created, it can be rendered like this:

```python
from clirender.layout import xml_parser, Layout

with open("myapp.xml") as f:
    xml = f.read()

root = xml_parser.fromXml(xml)

layout = Layout(root)
layout.render()
```


## XML format

The syntax is just an XML. The document should not be surrounded by `<?xml` tag. If absolutely necessary, it can be surrounded by `<Container>` and `</Container>`.


## Values

[[Usage Values]]

## Nodes

- [[&lt;Rect&gt;|Nodes Rect]]
- [[&lt;StackPanel&gt;|Nodes StackPanel]]
- [[&lt;Switch&gt;|Nodes Switch]]
- [[&lt;Text&gt;|Nodes Text]]
- [[&lt;Container&gt;|Nodes Container]]
- [[&lt;AlignRight&gt;|Nodes AlignRight]]

## Defines

When some code is used several times, one may want to use `include` directive or something like that. `clirender` has *defines* for this case.

The simpliest define looks like this:
```xml
<Container>
    <Define name="Hello">
        <Text color="red" bg="white">Hello!</Text>
    </Define>

    <StackPanel orientation="vertical">
        <Hello />
        <Hello />
    <StackPanel>
</Container>
```

This is equal to:
```xml
<StackPanel orientation="vertical">
    <Text color="red" bg="white">Hello!</Text>
    <Text color="red" bg="white">Hello!</Text>
<StackPanel>
```

Notice that `<Container>` is used in the first case. This is so because XML syntax doesn't accept several nodes at the top. `<Define>` is not a real node, but XML parser doesn't know about this, so `<Container>` is a way to explictly say that.


## Slots

Most parts of code are similar, not equal. So you may want to define some code but a single node. Slots can probably help you.

Let's adjust our `<Hello>` node:
```xml
<Container>
    <Define name="Hello">
        <Slot define="name" />
        <Text color="red" bg="white">Hello, <Slot name="name" />!</Text>
    </Define>

    <StackPanel orientation="vertical">
        <Hello name="world" />
        <Hello name="clirender" />
    <StackPanel>
</Container>
```

`<Slot define="..." />` defines a slot `...`, so later `<DefineName ...=value>` can be used. `<Slot name="..." />` will be replaced with the value of the attribute `...` of `<DefineName />`. This is similar to functions, methods or procedures in modern programming languages.

Slot ` ` (empty string) can also be used:
```xml
<Container>
    <Define name="Hello">
        <Slot define="" container="text" /> <!-- Define empty slot for text -->
        <Text color="red" bg="white">Hello, <Slot />!</Text>
    </Define>

    <StackPanel orientation="vertical">
        <Hello>world</Hello>
        <Hello>clirender</Hello>
    <StackPanel>
</Container>
```

Slot ` ` will also work for nodes, not text:

```xml
<Container>
    <Define name="Hello">
        <Slot define="" container="text" />
        <Text color="red" bg="white">Hello, <Slot />!</Text>
    </Define>
    <Define name="Bye">
        <Slot define="" container="text" />
        <Text color="green" bg="white">Bye, <Slot />!</Text>
    </Define>

    <Define name="Brackets">
        <Slot define="" container="node" /> <!-- Define slot for nodes -->

        <StackPanel orientation="horizontal">
            <Text bg="yellow" color="black">[</Text>
            <Slot />
            <Text bg="yellow" color="black">]</Text>
        </StackPanel>
    </Define>

    <StackPanel orientation="vertical">
        <Brackets><Hello>world</Hello></Brackets>
        <Brackets><Bye>world</Bye></Brackets>
    <StackPanel>
</Container>
```

Slots may also have default values:
```xml
<Container>
    <Define name="Hello">
        <Slot define="" container="text" default="world" />
        <Text color="red" bg="white">Hello, <Slot />!</Text>
    </Define>

    <StackPanel orientation="vertical">
        <Hello />
        <Hello>clirender</Hello>
    <StackPanel>
</Container>
```


## Slots inside attributes

Using slots for nodes and text is awesome, but what about e.g. colors?

```xml
<Container>
    <Define name="Hello">
        <Slot define="" container="text" default="world" />
        <Slot define="fg" default="red" />
        <Text :color="fg" bg="white">Hello, <Slot />!</Text>
    </Define>

    <StackPanel orientation="vertical">
        <Hello />
        <Hello fg="yellow">clirender</Hello>
    <StackPanel>
</Container>
```

We can define the slot as usual and use `:attr="slot"` structure which will set the value of `attr` to the value of slot `slot`.