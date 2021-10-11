## Introduction

Welcome to the GitHub repository for the Betty Blocks command-line interface (CLI). 
This CLI lets you develop Component Sets and ApplicationFunctions among others, for Betty Blocks, a no-code platform for business users. 
Not using Betty Blocks yet? Find out more at [https://www.bettyblocks.com](https://www.bettyblocks.com).

## Installation

To install the CLI globally you will need [a recent version of Node.js](https://nodejs.org/en/).

```bash
$ npm install -g @betty-blocks/cli
```
## Update

```bash
$ npm update -g @betty-blocks/cli
```

## Usage
After install, you will have access to the `bb` command in your terminal.

Use `bb help` to get a list of available commands.

```
$ bb help

Usage: bb [options] [command]

Betty Blocks CLI

Options:
  -v, --version       output the version number
  -h, --help          output usage information

Commands:
  [components](https://github.com/bettyblocks/cli/wiki/Components:Home) [cmd]    manage your component sets
  [functions](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Home) [cmd]     manage your custom functions
  interactions [cmd]  manage your interactions
  bundle [cmd]        manage your vendor bundle
  help [cmd]          display help for [cmd]
```