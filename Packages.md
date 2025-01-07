## adapters

Provides adapters which can be used with the build function in order to build for specific platforms like Cloudflare Pages

## build-package

This is used internally by the other packages and should not be used outside this monorepo

## build

This package does the bulk of the work by providing functions to build your site.

It exposes a few functions like `interact` which can be used in your project, but will mostly be used through the `buildSite` and `startDev` functions. If you're using the `@hd-web/create` package, look for `build.ts` and `dev.ts` for uses of each of these.

## components

Provides a number of components and hooks for you to use within your hd-web projects.

They are listed as either `local` or `global`, depending on whether their styling should be scoped to a single instance or to every instance.

For example, a button should only include minimal styling so that you can style all of your buttons consistently how you wish.

Whereas a header should try and style as much as possible so that you can just drop in the component and have it "work".

Also provides some helpers which may be used in your hooks and components.

## create

Includes everything you need to setup a new hd-web project via `npm init @hd-web`.

It is recommended to use this as it contains some helpful styling defaults and requires zero setup to get going.

## dev-server

Allows you to setup a simple dev server using the built in http server.

Don't use in production as it is incredibly basic and only includes minimal functionality.

## jsx

Provides types and functionality to turn jsx into an html string.