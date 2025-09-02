When you're ready to create your first site, use [@hd-web/create](https://github.com/hrd543/hd-web/tree/master/packages/create); you can initialise a basic project using `npm init @hd-web`

To try it out, run `npm run dev` in order to start a dev server at `localhost:8080`. You should see "Hello world!" when you visit.

When you're done, running `npm run build` will build the site into html, css and js files inside a `build` folder.

## The Basics

Open `src/index.tsx` and explore the hello world example- it contains a `SiteFunction`, which is the default export.

This function will dictate your site's content by returning an object containing `body` - this will be the html body content for this specific page.

Try changing the jsx inside the body to see it update on the server (it should reload the page automatically if you're still running the dev server, otherwise run `npm run dev` to start it if you haven't already)

It also contains meta information contained within the `head` element via the `head`, `title` and optional `description` props. These can be used, among other things, to add fonts to your site or improve its SEO.

You've now built your first page, but what if we want to create a subpage, like `example.com/about`?

## Build configs

You may notice the presence of an `hd.config.js` file. This is used to pass options to your build and dev commands, similar to other packages like Vite.

Please see the jsDoc comments within the code for more information on each of the options that can be passed.

## Subpages

In order to create subpages, hd-web uses dynamic routing.

Add a `routes` object after the `body` prop in your page function, like so

```
const App: SiteFunction = () => ({
  ...,
  body: () => <div>Hello world!</div>,
  routes: {}
})
```

Each key of this `routes` object defines a subpage of type `SubPageFunction`, and the value is another page, similar to the one above.

So, if you wanted an about page, you might have:

```
const App: SiteFunction = () => ({
  ...,
  body: () => <div>Hello world!</div>,
  routes: {
    about: () => ({
      ...,
      title: "About",
      body: () => <div>About!</div>
    })
  }
})
```

Try going to `localhost:8080/about` to see your second page!

Each page must have some body content, a title, and may optionally have subpages, like our about page, meaning the about page could also have subpages if we added a `routes` object after the `body` prop.

If you don't specify the `head` prop on a subpage, it'll use the html from the parent page, meaning you really only need to specify the `head` on your entry point in order to have all other pages use a similar template.

(The page functions can be asynchronous, which could be useful if you wanted to fetch a list of blog posts for example)

## 404 Content

If you want to customise your 404 pages, just add a route with the key `404` as you would any other page.

## Using custom components

One of the advantages of using jsx over regular html is creating reusable components which can then be used in your pages.

Let's say you had a header component which you wanted to be visible on every page (or even across different projects). you might do something like:

```
import { type FuncComponent } from "hd-web"

export const Header: FuncComponent<HeaderProps> = (props) => {...}
```

If you've used React before, then this will be familiar as a functional component, where we use `hd-web` for the types (similar to `React.FC`)

You can then use the component via `<Header />` in any or all of your pages.

## Styling and assets

Any css files you import will automatically be bundled into on big css file and attached to all of your html files.

Any images (currently supports `png/webp/jpg`) are also handled automatically using esbuild's file loader. See [this page](https://esbuild.github.io/content-types/#file) for an explanation on how to work with images.

More file types can be supported using the `fileTypes` option when building.
