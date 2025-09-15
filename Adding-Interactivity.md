By now, you should have a very basic website up and running in localhost (If you haven't yet, please see the "Getting Started" section on how to do so).

But what if we want to add some interactivity using js to our site?

For that, we're going to need to start writing some client classes.

## The client component class

Every component you write using jsx will be run at build time in order to generate your site's html.

However, you can make these components interactive on the client by creating a class inside a separate `.client.ts` file which extends the hd-web `Component` class.

Then once you've written your client class, you need to associate it with your component via the `registerClient` function.

Let's see an example...

## A simple example

```
// Test.tsx

import { FuncComponent, registerClient } from "hd-web"
import TestClient from "./Test.client.ts"

export const Test = () => <div>Test</div>

registerClient(Test, TestClient)
```

```
// Test.client.ts

import { Component } from "hd-web"

export default class TestClient extends Component {
  static key = "Test"
  // What goes here?
}
```

In this example, one `TestClient` class will be initialised per instance of the `Test` component in the html, and the wrapping element of `Test` will be passed into the `TestClient` constructor.

For example, `TestClient` would receive the `div` element in this case.

It's important that any client classes be the default export within a file whose name ends with `.client.ts`. This is so that hd-web can optimise the js to only include the components which were actually used in your site.

Each client component class must have a unique key associated with it, in this case it's `Test`.

This is already quite useful, as it would allow us to run functions when our element is loaded into the DOM (via the constructor), however, what should actually go in the component class?

There are two main use cases which hd-web solves: adding listeners, and referencing DOM elements.

## Adding listeners

Let's modify our example to show how we might add some js to be run whenever the div is clicked.

We can do this by adding the `$click` prop to the div (you could replace click with any event you like, even custom ones).

```
export const Test = () => (
  <div $click="handleClick">Test</div>
)
```

This will run the `handleClick` method of our associated class component whenever the div is clicked.

Right now, our site won't build because our class doesn't have a `handleClick` method, so let's add one.

```
export default class TestClient extends Component {
  handleClick() {
    console.log("I've been clicked")
  }
}
```

And that's it! You can add multiple listeners to the same element, and add them to any element within your component as long as your associated client class has a matching method on it.

All events will be automatically passed into your client class's method. You can access types for the events via the `Html` import from hd-web, like `Html.TypedMouseEvent<HTMLButtonElement>`

## Referencing DOM elements

Quite often you'll want to do something like `document.getElementById(...)` which is useful, but does mean you need to make sure your ids are unique, especially when reusing components.

Instead, you can assign an element with a `ref` prop to get a reference to exactly that element on demand.

Let's see it in action.

```
export const Test = () => (
  <div $click="handleClick">
    <span ref="span">I'm being ref'd</span>
  </div>
)
```

```
export default class TestClient extends Component {
  handleClick() {
    console.log(this.ref("span"))
  }
}
```

And now we have a reference to exactly that `span` element whenever we need it.

NB you can only reference DOM elements within the same (stateful) component. This means that you could pass a ref down to a bog-standard functional component without any associated class, but not one which has a client class attached to it. This is because otherwise your ref names would have to be unique globally which is a bit unmanageable. Please raise an issue if you would like me to investigate if this is possible

## Props

Now we have listeners and DOM elements, but how could I access props inside my client component which have been passed into the server components?

By default, no props are passed into the client. This is to avoid unnecessary js being added, especially since all your props are not likely to be intended for both server and client.

To make a prop available on the client, start its name with an underscore, like `_itemCount`. This should hopefully make it obvious which props will be included in your bundle so that your prop choice can be more deliberate.

Access them in your client component via `this.props`

All client props must be primitives so that they can be serialised properly.

## Things to remember

- Add listeners with `$click`
- Reference DOM elements via `ref`
- Client components must have a unique key via `static key = "..."`
- Client components must be the default export
- Client components must be in a file whose name ends with `.client.ts`
- Only code which is in a client component class will be run on the client, so put any side effects inside the constructor
- Only props which start with an underscore are included in the client; they must be primitives