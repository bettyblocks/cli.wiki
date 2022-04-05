## Frequently Asked Questions
***
### My functions aren't working anymore after I rebased my application
  With the way application functions are currently implemented, a rebase of an application overwrites the functions in your sandbox.
  Meaning that any changes you made to application functions in your sandbox are lost on a rebase.

  You can work around this issue, by consolidating the code of the application functions from the parent application and the sandbox and then 
  publishing this to the sandbox.

***