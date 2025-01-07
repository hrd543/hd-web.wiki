When you're ready to create your first site, use [@hd-web/create](https://github.com/hrd543/hd-web/tree/master/packages/create); you can initialise a basic project using `npm init @hd-web`

To try it out, run `npm run dev` in order to start a dev server at `localhost:8080`. You should see "Hello world!" when you visit.

When you're done, running `npm run build` will build the site into html, css and js files inside a `build` folder.

### Getting started

Open `src/index.tsx` and explore the hello world example- it contains a page function, which is the default export.

This page function will dictate your site's content by returning an object containing `body` - this will be the html body content for this specific page.

Try changing the jsx inside the body to see it update on the server (it should reload the page automatically if you're still running the dev server, otherwise run `npm run dev` to start it if you haven't already)

You've now built your first page, but what if we want to create a subpage, like `example.com/about`?

### Subpages

In order to create subpages, hd-web uses dynamic routing.

Add a `routes` object after the `body` prop in your page function, like so

```
const App: Page = () => ({
	body: <div>Hello world!</div>,
	routes: {}
})
```

Each key of this `routes` object defines a subpage, and the value is another page, just like the one above.

So, if you wanted an about page, you might have:

```
const App: Page = () => ({
	body: <div>Hello world!</div>,
	routes: {
		about: () => ({
			body: <div>About!</div>
		})
	}
})
```

Try going to `localhost:8080/about` to see your second page!

Each page must have some body content, and may optionally have subpages, like our about page, meaning the about page could also have subpages if we added a `routes` object after the `body` prop.

(The page functions can be asynchronous, which could be useful if you wanted to fetch a list of blog posts for example)

### 404 Content

If you want to customise your 404 pages, you can use the `content404` prop on the page to do so. Providing this will create a `404.html` page at the given location with the given body.

### Using custom components

One of the advantages of using jsx over regular html is creating reusable components which can then be used in your pages.

Let's say you had a header component which you wanted to be visible on every page (or even across different projects). you might do something like:

```
import { type JSX } from "@hd-web/jsx"

export const Header: JSX.FuncComponent<HeaderProps> = (props) => {...}
```

If you've used React before, then this will be familiar as a functional component, where we use `hd-web/jsx` for the types (similar to `React.FC`)

You can then use the component via `<Header />` in any or all of your pages.

### HTML template

Hd-web uses a single `index.html` file as a template for building all your pages.

If you're using `hd-web/create` (recommended), then this file is ready to go with everything needed to work out of the box.

However, you may wish to modify this template to add metadata, or to add things like fonts. as long as you don't edit the `%hd-web-X` tags within it, you can edit this file as you wish in order to match your needs.

### Styling and assets

Any css files you import will automatically be bundled into on big css file and attached to all of your html files.

Any images (currently supports `png/webp/jpg`) are also handled automatically using esbuild's file loader. See [this page](https://esbuild.github.io/content-types/#file) for an explanation on how to work with images.

If you require support for another asset type, please raise an issue and I will try to implement it.

## Advanced Options

With the above tutorial, you should be able
