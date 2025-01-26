By now, you should have a very basic website up and running in localhost (If you haven't yet, please see the "Getting Started" section on how to do so).

But what if we want to add some interactivity using js to our site?

For that, we're going to need the `interact` function from @hd-web/build

## The interact function

In order to make your site interactive, create a "hook" (js function) which you want to be run as soon as the client js loads.

Then, inside your component function, call `interact` with this hook as its argument.

Let's see an example:

```
const useFunc = () => console.log("We've loaded!")

const Component = () => {
  interact(useFunc)

  return <div />
}
```

Now, for each instance of `Component` which is used inside your site, we will call `useFunc()`.

[It's very important that the hook be defined outside the scope of your component, so best practice would be to write it in a separate file so that you don't forget]

[I've called the hook `useFunc`, similar to how React titles hooks with `useX` - this is just a convention I thought I'd use, it's not strictly necessary but can help avoid naming conflicts between components and their interactive functions.]

### What if I have multiple pages?

Each hook will only be run on the pages it was called on, with those specific arguments; there's no need to check for the page and only run conditionally as this will be done under the hood!

## Accessing specific elements

You're probably going to want to get a reference to the instance of your component in your hooks, most likely using `document.querySelector(...)`.

However, since each component can call the associated hook multiple times, how do you make sure that you only target the specific instance?

The `interact` function returns an integer, which will be a unique id that can be associated to the component (or ignored if you don't need it).

That same id will also be passed into the hook via its first argument, so that you can access it there too.

Each hook can be typed using `InteractCallback` from `@hd-web/build` to help you remember this:

```
const useComponent: InteractCallback = (id) => {
  // This refers to the exact instance of Component within the dom
  const container = document.querySelector(`#${id}`)
}


const Component = () => {
  const id = interact(useComponent)

  return <div id={id} />
}
```

While that helps a bit, there's still a fair bit of repetition, and it would also mean I'd have to use my `id` prop for this, which can be annoying if you are relying on an id for other things like scroll or internal links.

Instead, there are two helper functions from `@hd-web/components` we can use:
- `attachIdToElement` - Used in your component to assign the unique id to a `data-hd-id` attribute
- `getContainerElement` - Used in your hook to get the dom element which had been assigned the id

For example, we can modify the above example to get:
```
const useComponent: InteractCallback = (id) => {
  // This refers to the exact instance of Component within the dom
  const container = getContainerElement(id)
}


const Component = () => {
  const id = interact(useComponent)

  return <div {...attachIdToElement(id)} />
}
```

## Passing props into the hook

So far, we haven't achieved much that we couldn't have done in our `index.tsx` file.

But, if we want to make our components a bit more generic, there's a good chance we'll want to pass in some arguments to the hook depending on our component props.

As an example, you might have a button which changes its title on click. By passing props into the hook, you can pass the changed title into the button component, and also its hook, so that you can access it there too. E.g.:

```
type ButtonProps = { title: string }

const useButton: InteractCallback<ButtonProps> = (id, { title }) => {
  // This will be the same title as is passed into Button
  console.log(title)
}

const Button: JSX.FuncComponent<ButtonProps> = (props) => {
  interact(useButton, props)

  return <button />
}

```

NB - You must only pass things which can be easily serialised using JSON.Stringify as props. Things like functions will not work as expected. Think of it like passing an attribute to an html element.