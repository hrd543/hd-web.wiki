By now, you should have a very basic website up and running in localhost (If you haven't yet, please see the "Getting Started" section on how to do so).

But what if we want to add some interactivity using js to our site?

For that, we're going to need to start writing some client classes.

## The client Behaviour class

Every component you write using jsx will be run at build time in order to generate your site's html.

However, you can make your DOM elements interactive on the client by creating classes inside separate `.client.ts` files which extend the hd-web `Behaviour` class.

Once you've written your client class, you need to associate it with the specific DOM element via the `Enhance` object.

Let's see an example...

## A simple example

```
// Test.tsx

import { View, Enhance } from 'hd-web'
import TestBehaviour from './Test.client.ts'

export const Test: View = () => (
  <Enhance.div with={TestBehaviour} tabindex={-1}>Test</Enhance.div>
)
```

```
// Test.client.ts

import { Behaviour } from "hd-web"

export default class TestBehaviour extends Behaviour {
  static key = "Test"
  // What goes here?
}
```

In this example, the `Enhance.div` will render itself as a div and will use the `TestBehaviour` to enhance it.

Since the element is just a div, you can pass any html specific attributes alongside the reserved `Enhance` props. See how we assigned a `tabindex`

One `TestBehavour` class will be initialised per instance of the specific `div` in the html, and that `div` element will be passed into the `TestBehaviour` class's constructor (and made available by its `el` property).

It's important that any client classes be the default export within a file whose name ends with `.client.ts`. This is so that hd-web can optimise the js to only include the components which were actually used in your site.

Each client component class must have a unique key associated with it, in this case it's `Test`.

This is already quite useful, as it would allow us to run functions when our element is loaded into the DOM (via the constructor), however, what should actually go in the component class?

There are two main use cases which hd-web solves: adding listeners, and referencing DOM elements.

## Adding listeners

Currently, event listeners can be added in the constructor using `element.addEventListener` as you usually would. Please raise an issue if you would like a new method of doing this, or if you think you have a good solution.

## Referencing DOM elements

Quite often you'll want to do something like `document.getElementById(...)` which is useful, but does mean you need to make sure your ids are unique, especially when reusing components.

Instead, you can assign an element with a `ref` prop to get a reference to exactly that element on demand.

Let's see it in action.

```
// Test.tsx

export const Test: View = () => (
  <Enhance.div with={TestBehaviour}>
    <span ref="span" />
  </Enhance.div>
)
```

```
// Test.client.ts

export default class TestBehaviour extends Behaviour {
  static key = "Test"
  
  constructor(e) {
    // logs the span element
    console.log(this.ref("span"))
  }
}
```

And now we have a reference to exactly that `span` element whenever we need it.

NB you can only reference children of your wrapping DOM element with the ref function. If you need to access an element outside of its children, consider restructuring your logic so that this isn't needed.

## Props

Now we have listeners and DOM elements, but how could I access props inside my client component which have been passed into the server components?

By default, no props are passed into the client. This is to avoid unnecessary js being added, especially since all your props are not likely to be intended for both server and client.

To pass props to the client, use the `with` prop on the `Enhance.X` component. (This naming is so that the function call flows nicely in spoken english)

Access them in your client component via `this.props`

## Things to remember

- Enhance DOM elements with the `Enhance.tag` functions
- Attach behaviour via `with`
- Attach props via `using`
- Reference DOM elements via `ref`
- Client behaviours must have a unique key via `static key = "..."`
- Client behaviours must be the default export
- Client behaviours must be in a file whose name ends with `.client.ts`
- Only code which is in a client component class will be run on the client, so put any side effects inside the constructor