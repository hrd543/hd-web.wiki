After you've read "Getting Started" and "Adding Interactivity", you'll have covered pretty much everything hd-web has to it.

Here are a few advanced options / topics which you may end up needing at some point

## Dynamic Imports

Each time you use a dynamic import, that code will be split into a separate chunk so that it can be downloaded in parallel.

This behaviour is the default and cannot be changed.

## Joining Titles

By default, hd-web will join titles of your page together.

This means a page at `example.com/about/person-one` might have a title `"Person One | About | Example.com"`

You can disable this feature via the `joinTitles` prop within the `buildSite` function from `@hd-web/build`