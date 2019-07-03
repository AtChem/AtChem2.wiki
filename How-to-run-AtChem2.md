The `atchem2` executable takes a number of arguments, which indicate the location of the configuration files, of the model constraints and of the output files.

In **AtChem2 v1.1.1** (and previous versions), the `atchem2` executable requires the arguments to be provided in a precise order (positional arguments). From **AtChem2 v1.2**, a system of flags is used to pass the arguments to the `atchem2` executable.

## version 1.2

Rather than positional arguments, the atchem executable now takes `--model`, `--output`, `--reactionRates`, `--configuration`, `--constraints`, `--env_constraints`, `--photo_constraints`, `--spec_constraints`, `--mcm`, and `--shared-lib`.


```
                                                                      ./atchem2
                                                                          |
                                        +---------------------------------+-------------------+
                                        |                                 |                   |
                                    model_dir                          mcm_dir        shared_lib_dir
                                        | 
        +-------------------------------+--------------------------+
        |                               |                          |
    output_dir                  configuration_dir           constraints_dir
        |                                                          |
reactionRates_dir                         +------------------------+--------------------------+
                                          |                        |                          |
                                 env_constraints_dir     photo_constraints_dir     species_constraints_dir
```

and the inputs 'cascade down', e.g. setting `--constraints=path/to/cons` will make atchem look under that for the 3 constraints subdirectories unless their own flag is also supplied.

So now instead of running something like 
```
./atchem2 model/output model/output/reactionRates model/configuration mcm model2/constraints/species model2/constraints/environment model2/constraints/photolysis
```
we can run
```
./atchem2 --constraints=model2/constraints
```
as most are the default locations, apart from the constraints all being held under `model2/constraints`.

Finally, using the `--help` flag will display a help message showing the usage, and then exit.

## version 1.1.*

`atchem2` has 7 positional arguments:

1. path to the output directory - default = `model/output/`
2. path to the output reaction rates directory - default = `model/output/reactionRates/`
3. path to the model configuration directory - default = `model/configuration/`
4. path to the MCM data files directory - default = `mcm/`
5. path to the chemical constraints directory - default = `model/constraints/species/`
6. path to the environment constraints directory - default = `model/constraints/environment/`
7. path to the photolysis constraints directory - default = `model/constraints/photolysis/`

```
./atchem2 ./model/output/ ./model/output/reactionRates/ ./model/configuration/ ./mcm/ ./model/constraints/species/ /model/constraints/environment/ ./model/constraints/photolysis/
```

## version 1.0 and earlier

`atchem2` has 5 positional arguments:

1. path to the output directory - default = `modelOutput/`
2. path to the output reaction rates directory - default = `instantaneousRates/`
3. path to the model configuration directory - default = `modelConfiguration/`
4. path to the chemical constraints directory - default = `speciesConstraints/`
5. path to the environment and photolysis constraints directory - default = `environmentConstraints/`

```
./atchem2 ./modelOutput/ ./instantaneousRates/ ./modelConfiguration/ ./speciesConstraints/ ./environmentConstraints/
```
