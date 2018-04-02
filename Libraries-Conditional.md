# [[clirender|Home]] / [[Usage]] / [[Libraries]] / Conditional

Adds `<If>` node.

## Syntax 1

```xml
<If is="condition">
    <Then>
        Code A
    </Then>
    <Else>
        Code B
    </Else>
</If>
```

First the condition is evaluated, then, based on the result, `<Then>` or `<Else>` are rendered. No other nodes may appear. 

If `condition` evaluates to True, `<Else>` won't be executed, and if `condition` evaluates to False, `<Then>` won't be executed.

## Syntax 2

```xml
<If is="condition" slot="slot" then="Expression A" else="Expression B">
    Code
</If>
```

Based on the result of `is`, `slot` is set either to `then` or `else`. In `Code` section, `:slot` can be used.

---

## Expressions

It doesn't have sense for `is` to be constant. To evaluate an expression, use `:is=...` syntax. This also applies to `then` and `else` attributes (if 2nd syntax is used). Though, notice that both `then` and `else` will be evaluated.

---

- Dependencies:
None
- Dependents:
None