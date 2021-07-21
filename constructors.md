### This is a general page for any constructor.

```
constructor() {
    super()
    this.state={}
    this.function = this.function.bind(this)
}
```

`super()` runs the React.Component constructor that we just overrode.

`this.state = ` Sets the state (the class' properties that cause the component to re-render when changed.)
`this.function = this.function.bind(this)` allows this.function to use this inside of it. NOTE: there's one of these per function.