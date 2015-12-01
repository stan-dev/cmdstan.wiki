## Set up CmdStan

1. Clone CmdStan.
    
    ```{bash}
    git clone https://github.com/stan-dev/cmdstan.git
    ```
2. Initialize and update Stan (within CmdStan).
    
    From the cmdstan home directory:
    ```{bash}
    make stan-update
    ```

## Build a Stan Model

The make target `help` will display options.

1. Build all tools (optional): `make build`
2. Build a model `foo/bar.stan`
    
    linux / mac: `make foo/bar`
    
    windows: `make foo/bar.exe`

## An example

From the cmdstan home directory, compile the `bernoulli.stan` model specified in the `examples/bernoulli` folder:
```{bash}
make examples/bernoulli/bernoulli
```
Run the default sampling algorithm using the data specified in `bernoulli.data.R`. This prints out information while the algorithm runs and outputs a file `output.csv` in the current directory:
```{bash}
examples/bernoulli/bernoulli sample data file=examples/bernoulli/bernoulli.data.R
```
Use the `stansummary` script to summarize the information and print to standard output:
```{bash}
bin/stansummary output.csv
```

## Other tips

### Using a different Stan branch

If the branch is `feature/foo-bar`, from the cmdstan home directory:
```{bash}
make stan-update/feature/foo-bar
```

### Keeping CmdStan up-to-date

Simply run `make stan-update` from the cmdstan home directory.

### On the file structure

It may be helpful at times to run manual git commands in the repos. Stan is a submodule within CmdStan and is located in the `stan/` folder. The math library is a submodule within Stan and is located in the `stan/lib/stan_math` directory.

To keep everything up-to-date manually, run `git pull` within the home directory of each repo (cmdstan, stan, and math). Similarly, to change branches for one of these repos, simply `git checkout` that branch within the home directory of that repo.

### More information
Comprehensive documentation is available on the [homepage](http://mc-stan.org/interfaces/cmdstan.html).