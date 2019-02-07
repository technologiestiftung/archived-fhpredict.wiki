These are some notes on steps taken during development. Might be useful for others - might not.

To test the stdin/stdout functionality the package exports a function called `io()`. To use it run the following commands in the REPL.

```R
devtools::install_github("technologiestiftung/fhpredict", ref="v0.1.0-beta")
```

Create a script `testio.R` and add the following code: 

```R
fhpredict::io()
```

Run this command in bash:  

```bash
$ echo '{"foo":"bah"}' | RScript ./testio.R
> {"foo":"bah"}
```