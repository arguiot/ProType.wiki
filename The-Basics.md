# Introduction
ProType is **Object Oriented**, which mean you'll need to define your objects using `class`.  
According to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes):
> Classes are in fact "special functions", and just as you can define function expressions and function declarations, the class syntax has two components: class expressions and class declarations.

Here is a simple example of a ViewController class using ProType:
```js
const P = new ProType() // This line will initiate the ProType instance.

class MainController extends P.ViewController {
    willShow() {
        this.pEl = this.view.querySelector("p") // selects an element in the view
        this.pEl.innerHTML = "The main view is visible"
    }
    willDisappear() {
	this.pEl.innerHTML = "The main view is hidden, and you can't see me"
    }
}
```

# Creating an instance of ProType
To use ProType, you'll need to create an instance. You'll need to create an instance every time you need ProType. Just copy and paste the following line to create an instance of ProType:
```js
const P = new ProType()
```

# Next: [View Controllers](https://github.com/arguiot/ProType/wiki/View-Controllers)