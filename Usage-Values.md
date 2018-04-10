# [[clirender|Home]] / [[Usage]] / Values

Attributes can be specified for nodes. However, some of them have special meaning.

## Inheritable

Some of attributes are inheritable, i.e. `name="inherit"` will be parsed as *name=the value of this attrubute of parent*. However, your structure may be deep:

```xml
<A>
    <B>
        <C name="asdf"></C>
        <C name="asdf"></C>
    </B>
    <B>
        <C name="asdf"></C>
        <C name="asdf"></C>
    </B>
</A>
```

You may want to specify `asdf` only once:

```xml
<A name="asdf">
    <B name="inherit">
        <C name="inherit"></C>
        <C name="inherit"></C>
    </B>
    <B name="inherit">
        <C name="inherit"></C>
        <C name="inherit"></C>
    </B>
</A>
```

However, `<A>` or `<B>` may not have `name` attribute, or you may want not to apply `name` to them. Then you can use `inherit-name` attribute:

```xml
<A inherit-name="asdf">
    <B inherit-name="inherit">
        <C name="inherit"></C>
        <C name="inherit"></C>
    </B>
    <B inherit-name="inherit">
        <C name="inherit"></C>
        <C name="inherit"></C>
    </B>
</A>
```


## Size

Such attributes as `width` and `height` are parsed using special rules.

When just a number (integer or float) is present, it is interpreted as the count of characters (i.e. columns and rows).

If a percent sign is added at the end, this is parsed as percentage of the parent size. For example, `width="80%"` means `parent_width * 0.8`. If parent size is not defined (i.e. the parent is a container which adjusts its size according to the size of its children), the size of the parent of the parent is checked, and so on.

The keyword `stretch` can be used if the parent is a container adjusting its size, then `stretch` means *the size of container along the main axis*. An example will be given in `<Switch />` section.

Expressions can be used. For example, `stretch * 0.8` means *80% of the size of container along the main axis*.


## Color

Attributes `bg` and `color` (on most figures) are parsed as colors.

`#RRGGBB` or `#RGB` can be used on terminals supporting 24-bit colors. `black`, `yellow`, `red` and a few other names can be used everywhere. For terminals that don't support 24-bit colors, a fallback should be present: `#RRGGBB | name` (e.g. `#FFF | white`).


## Expressions

Sometimes you may want to evaluate an expression. Python-like syntax can be used, and the attribute can prefixed with a colon. Example: `:bg="'#' + 'AB' + 'C'"`. This will work like `bg="#ABC"`.

You may also define functions via `::name=code` syntax. For example: `<Global ::getData="sqlQuery('select ...')" />`. Here `sqlQuery` is a function from some library. Then you can use `getData()` in `:` and `::` expressions, e.g.: `<For :in="getData()">...</For>`. See also: [[&lt;Global&gt;|Nodes Global]]

---

When you need to pass a function, you may also use `<Method>` tag, e.g.:

```xml
<MainNode>
    <Method name="hello">
        return [0, 1, 2]
    </Method>
</MainNode>
```

This is the same as:

```xml
<MainNode ::hello="return [0, 1, 2]" />
```

...but allows multiline functions.


## Refs

Each node may have a `ref` attribute. Its value can be used to get element via API. Each reference must be used only once (i.e. only 1 node may have ID).