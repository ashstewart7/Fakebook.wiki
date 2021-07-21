```
function changeHandler(event) {
    this.setState({value:event.target.value})
}
```
When called by a change to a form, set state to the new state