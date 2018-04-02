# [[clirender|Home]] / [[Usage]] / [[Nodes]] / &lt;Container&gt;

`<Container>` is somewhat a proxy for nodes. `<Container><Node /></Container>` passes all data to `<Node />`, so it is equal to just `<Node />`. `<Container>` does not work with `inherit-...` attributes - they are inherited automatically.