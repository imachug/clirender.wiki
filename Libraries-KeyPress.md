# [[clirender|Usage]] / [[Usage]] / [[Libraries]] / KeyPress

```xml
<Use lib="KeyPress" />
```

`KeyPress` library itself doesn't have any interface, but it provides API for other libraries. Besides, it makes the interface update infinitely.

When some keyboard event is called (e.g. `::onKeyPress`), you may use `KeyCodes`, `Ctrl` and `Shift` variables.

## `KeyCodes`

This is enum of `Key`s, defined as the following: https://github.com/imachug/clirender/blob/master/clirender/layout/libs/keypress.py#L52-L109

Keys may be compared via `==` operator.

## `Ctrl` and `Shift`

Usual keys (from KeyCodes) have no modificators. `Ctrl` and `Shift` are methods transforming `Key`s. For example:

```
if key == Ctrl(KeyCodes.Tab): # Ctrl + Tab
    # Do something
```

---

- Dependencies:
None
- Dependents:
  * [[TabSwitch|Libraries TabSwitch]]