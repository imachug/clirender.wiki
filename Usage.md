# [[clirender|Home]] / Usage

`clirender` should usually be used with XML. After a valid clirender-XML document is created, it can be rendered like this:

```python
from clirender import easyRender

with open("myapp.xml") as f:
    xml = f.read()

easyRender(xml)
```


## XML format

The syntax is just an XML. The document should not be surrounded by `<?xml` tag. If absolutely necessary, it can be surrounded by `<Container>` and `</Container>`.


## Docs

- [[Values|Usage Values]]
- [[Nodes]]
  * [[&lt;Rect&gt;|Nodes Rect]]
  * [[&lt;StackPanel&gt;|Nodes StackPanel]]
  * [[&lt;Switch&gt;|Nodes Switch]]
  * [[&lt;Text&gt;|Nodes Text]]
  * [[&lt;Container&gt;|Nodes Container]]
  * [[&lt;AlignRight&gt;|Nodes AlignRight]]
  * [[&lt;Global&gt;|Nodes Global]]
- [[Defines|Usage Defines]]
- [[Libraries]]
  * [[Conditional|Libraries Conditional]]
  * [[KeyPress|Libraries KeyPress]]
  * [[Loops|Libraries Loops]]
  * [[TabSwitch|Libraries TabSwitch]]
  * [[Scrollable|Libraries Scrollable]]
  * [[Events|Libraries Events]]
  * [[Query|Libraries Query]]
- [[Node API]]
- [[Layout API]]