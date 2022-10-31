# Block Store

Via the Block Store, you can share action functions between organizations and applications.

## Introduction

It often happens that you want to share action functions with other builders. This can be done by sharing action functions via the Block Store. You can publish function blocks from your functions project. [Click here](https://github.com/bettyblocks/cli/wiki/Functions:Commands) for more information about initializing a new function project.

## bb blocks new
New blocks can be initialized with:
`bb blocks new <your-block-identifier>`

Example:
```
$ bb blocks new my-first-block

blocks/my-first-block.json created
```

This command will create a blocks folder in the root of your function project and inside that folder, there will be a JSON file named by the given identifier.

