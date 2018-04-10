# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;Text&gt;

`<Text>` is a text container.

Attributes:
1. width (default: *None*)
2. height (default: `1`)
3. bg (default: *None*)
4. color (default: *None*)
5. bright (default: *False*)
6. fill (default: *False*)
7. wrap (default: *False*)

`<Text>text</Text>` will render `text` in the place where `<Text>` is present. `width` can be set to make `<Text>` occupy more space if necessary. `bg` sets the background of text, including the part added by `width`. `color` sets the foreground color. `bright` makes the text both bright and bold on most terminals.

Finally, if `fill` is *True*, the character given inside `<Text>` will be duplicated `width` times in `height` lines. This is helpful if you don't know the size of the container, e.g. you want to draw a horizontal line:
```xml
<Text width="100%" fill="fill" color="#FFF | white">_</Text>
```

If the text is too large, it will be cropped. If you want to wrap the text, use `wrap` option.

Notice that though `bg` is *None* by default, on most terminals this will mean `black`. So make sure to set the background color correctly or use `bg="inherit"` if possible.