## What is it?

A set of open source packages to help you quickly create static websites with a splash of interactivity using the html, css and js you already know.

**If you like JSX but only need a bit of interactivity**, give hd-web a try!

## When should I use it?

Typically, a website will be mostly static except for the addition of some event listeners to listen for clicks, drags or resize events.

If you want to create one, you tend to have a few options:

1. Use a js framework like NextJs or SvelteKit
2. Use a static site builder like astro
3. Use plain html, css and js

Option 1 is easy to use if you already know how, but can be confusing in some cases, particularly when trying to render something server side.
It can also be overkill and end up including unnecessary js if all you want to do is build a static site.

Option 2 is a much better fit for static sites, but including js per component can be cumbersome. It can also be a bit overkill when you know you only need a very simple site, and it uses file-based routing.

Option 3 gives you more control, but comes at the cost developer experience. If you find yourself reusing any html (like a header), you need to start copy and pasting html or using html templates with js.

Hd-web leverages the convenience and composability of using a framework / builder, but without the learning curve and dependencies which can come with them.

## So, how does it work?

Each page is created using jsx components to build the body of the html for that page, run at build time.

This means all of your page's html is generated on build, with no special hydration needed.

If you don't want any interactivity in a component, leave it as-is and no js will accompany it at all, meaning a truly static site won't contain any js.

If you do want some interactivity, you can associate each component with a class which will be initialised on the client. See the [Adding interactivity](https://github.com/hrd543/hd-web/wiki/Adding-Interactivity) section for more details.

And that's it! See the [Getting Started](https://github.com/hrd543/hd-web/wiki/Getting-Started) section to begin creating your first static site!

## Examples

Have a look at [some examples](https://github.com/hrd543/hd-web/tree/master/packages/examples) to see an hd-web site in action