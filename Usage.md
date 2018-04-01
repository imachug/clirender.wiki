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

[[Values|Usage Values]]

## Nodes

- [[&lt;Rect&gt;|Nodes Rect]]
- [[&lt;StackPanel&gt;|Nodes StackPanel]]
- [[&lt;Switch&gt;|Nodes Switch]]
- [[&lt;Text&gt;|Nodes Text]]
- [[&lt;Container&gt;|Nodes Container]]
- [[&lt;AlignRight&gt;|Nodes AlignRight]]

## Defines

[[Defines|Usage Defines]]