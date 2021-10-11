## How can I load third-party JavaScript?

Find out from [this tutorial](https://github.com/bettyblocks/cli/wiki/Components:Tutorial:-Using-libraries).

## Why don't Components I drag onto the canvas reflect my changes?

You need to rebuild your Component Set with `bb components build`, or better yet, enable hot-reloading with `yarn dev`. This way you're serving code that include your changes. If this still doesn't work, disable/clear your browser cache.

## How do I link to another Page in my Application?

For now, see [the B.Link Component](https://github.com/bettyblocks/cli/wiki/Components:Component-Helpers#blink). More detailed instructions are coming soon.

## How can I see which version I'm on?

In your shell:

```bash
$ bb --version
22.31.0
```

## How do I upgrade the CLI to the most version?

In your shell:

```bash
$ yarn global upgrade @betty-blocks/cli
...
```