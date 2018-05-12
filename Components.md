# What are components
Components are very tiny `class`. They are meant to live inside Groups, and render single elements.

# How to use them:
Here is a small example:
```js
class Component extends P.Component {
    render() {
        this.component.innerHTML = "Hello World 🌎!"
    }
}
class Group extends P.Group {
    init() {
        this.component = this.mountComponent(
            this.group.querySelector(".component"),
            Component
        )
    }
}
```
# Next: [Manage Data](https://github.com/arguiot/ProType/wiki/Manage-Data)