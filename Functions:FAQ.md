## Frequently Asked Questions

### My functions aren't working anymore after I rebased my application
  With the way Functions are currently implemented, a rebase of a Betty Application overwrites the Functions in your Sandbox.
  Meaning that any changes you made to Functions in your Sandbox are lost on a rebase.

  You can work around this issue, by consolidating the code of the Functions from the parent Application and the Sandbox and then 
  publishing this to the Sandbox.

***