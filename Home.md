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

Option 2 can ship with minimal js, but still has a learning curve and may require you to do things "their way". If you change your mind about a particular builder, you may have to change a lot of code to get it to work with another.

Option 3 gives you more control, but comes at the cost developer experience. If you find yourself reusing any html (like a header), you need to start copy and pasting html or using html templates with js.

Hd-web leverages the convenience and composability of using a framework / builder, but without the learning curve and dependencies which can come with them.

## So, how does it work?

Each page is created using jsx components to build the body of the html for that page, run at build time.

This means all of your page's html is generated on build, with no special hydration needed.

If you don't want any interactivity in a component, leave it as-is and no js will accompany it at all, meaning a truly static site won't contain any js.

If you do want some interactivity, use the `interact` function from `@hd-web/build` (more on that later) to add any number of js functions which will be run on the client on load.

And that's it! Apart from a few specifics, your site will end up being almost entirely vanilla html, css and js which you can port to a different framework (or none at all) if you so choose.

Start with the "Getting Started" section to begin creating your first static site!