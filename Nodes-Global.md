# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;Global&gt;

`<Global>` can be used to define a global slot.

Any attributes can be passed. In this case, the name of the attribute is the name of the slot, and its value is the value of the slot.

Example:
```xml
<Global mainColor="#FF0" />

<StackPanel :bg="mainColor">
    ...
</StackPanel>
```

It can also be used to define methods (see also: [Values](https://github.com/imachug/clirender/wiki/Usage-Values#expressions)):

```xml
<Global ::getData="sqlQuery('select ...')" />

<For slot="item" :in="getData()">
    ...
</For>
```

...or use previously defined slots:

```xml
<Global mainColor="#FF0" />
<Global secondaryColor="#F0F" />

<Global :panelColor="mainColor" />
<StackPanel :bg="panelColor">
    ...
</StackPanel>
```