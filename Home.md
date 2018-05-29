Welcome to the gcamland wiki!

## Installing `gcamland`

The package can be installed directly from its github repository using the R `devtools` package.  From an R prompt, run the command: 

```R
devtools::install_github(‘jgcri/gcamland’)
```

## Running `gcamland`

Documentation on how to use `gcamland` is found in the help pages associated with the packages. These can be accessed using the following command: 

```R
??gcamland
```

## Examining `gcamland` outputs

There are several ways to access `gcamland` outputs, depending on how `gcamland` was run. If you have run a single scenario, `run_model` returns the results. Alternatively, you can write the outputs to disk as a `rds` file using the `aVerbose = TRUE` option for `run_model`. If you have saved the outputs to disk, these can be exported to a `csv` file using `export_results(scenInfo)` or plotted using `plotRegionalLandAllocation(scenInfo)`.

## Modifying the land nest

