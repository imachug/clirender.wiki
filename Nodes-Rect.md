# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;Rect&gt;

`<Rect />` can be used for rendering rectangles.

Attributes:
1. `width` (required)
2. `height` (required)
3. `bg` (default: *None*)

A rectangle of color `bg`, or a transparent rectangle if `bg` is not present, will be drawn.

Example:
```xml
<Rect width="20" height="10" bg="red" /> <!-- a square on most terminals -->
```