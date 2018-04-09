# [[clirender|Home]] / [[Usage]] / Layout API

**Layout API** exposes `Layout` methods to user code safely. The API is usually available in user code via `layout` variable.


## LayoutAPI class

### `Layout self[str attr] -> any`

Most properties of low-level `Layout` class are safe and don't expose anything that can damage nodes, so `__getattr__` is overloaded to proxy `Layout` class.


### `@property root(Layout self) -> Node`

Returns `NodeAPI` of the root node of the layout.