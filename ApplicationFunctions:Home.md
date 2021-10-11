## Introduction

ApplicationFunctions are functions that can then be published to the Actions IDE so that they can be used as Steps in Actions. 
We currently only support functions written in Javascript.

Functions can be initialised, validated and published using the `bb functions` namespace of the CLI.

Each function consists of two parts. 
1) The implementation of the function itself, written in Javascript
2) A description of the function and its workings, described in a JSON format

This wiki contains information on how to create new functions, validate them and then publish them.