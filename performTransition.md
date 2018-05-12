# What is it?
This method will help you switch between View Controllers and animate this transition using CSS.

# How to use it?
From any class or Groups, you can perform a transition using the following code:
```js
const P = new ProType();
... // Your code
P.performTransition(to, { // to is a String representing a View name.
    animation: "none", // animation name in CSS
    animTime: "1s", // duration of the animation
    senderGroup: false // If you want to use a Group for performing a transition, give an Element.
}
```

# Next: [Router](https://github.com/arguiot/ProType/wiki/Router)