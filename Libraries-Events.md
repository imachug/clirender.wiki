# [[clirender|Home]] / [[Usage]] / [[Libraries]] / Events

```xml
<Use lib="Events" />
```

Adds `on...` attributes to nodes and generators. When events are emitted (e.g. `myEvent`), a property prefixed with `on` and with first letter capitalized (e.g. `onMyEvent`) is called. `self` slot will be set to [[Node API instance|Node API]]. All `**kwargs` will be passed as slots. All `*args` will be passed with `argID` name, starting with `arg0`. The names of `**kwargs` and `*args` are specified in each event's docs.

The event may also be called not on target, if the event was *propogated* - emitted on ancestors. The emitter may choose whether the event should be propogated.

This adds `emit` and `on` to low-level API that other libraries may use.

---

- Dependencies:
None
- Dependents:
None