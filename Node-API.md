# [[clirender|Home]] / [[Usage]] / Node API

**Node API** is special API designed for use in event handlers or other code blocks. When event handlers are run, the API is exposed as `self` variable, an instance of `NodeAPI` class. You may get other instances via [[Layout API]]. Node API may be extended by libraries.


## NodeAPI class

### `getBoundaryBox(Node self) -> dict`

Returns normalized boundary box of a previously rendered node. The result is a `dict` with keys `left`, `right`, `top`, `bottom`, `width` and `height`, each being size/offset along X or Y axis, self-explaining their values (may be `float` in some cases).


### `@property children(Node self) -> list(Element)`

Returns all *boxed* children, i.e. they may be both `Node`s and `Generator`s.


### `@property childNodes(Element self) -> list(Node)`

Returns all *unboxed* children - i.e., all `Generator` objects are generated. For example, `<Focusable>` generator will be replaced by its content, `<If>` will be replaced by correct statements, etc.


### `@property parent(Element self) -> Element`

Returns so-called `gen_parent`, i.e. the list of ancestors includes `Generator`s.


### `nearest(Element self, f(Element -> bool), bool including=False) -> Element`

Returns the link to the first ancestor, for which `f` returns *True*. If `including` is *True*, the element itself is also checked.


### `isNode(Element self) -> bool`

Returns whether the `Element` corresponding to `NodeAPI` is `Node`.


### `isGenerator(Element self) -> bool`

Returns whether the `Element` corresponding to `NodeAPI` is `Generator`.


### `@property nodeName(Element self) -> str`

Returns the name of `Element`.


### `Element self[str name] -> any`

Returns the property of an element (usually the same as the attribute of XML element, but sometimes transformed to int, float, str, bool, function, etc.).


### `Element self[str name] = any value -> NoneType`

Sets the property of an element.