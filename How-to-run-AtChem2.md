The `atchem2` executable takes a number of arguments, which indicate the location of the configuration files, of the model constraints and of the output files.

In AtChem2 **v1.1.1** and previous versions, the arguments have to be provided in a precise order (positional arguments). From **v1.2**, a system of flags is used to pass the arguments to the `atchem2` executable (named arguments).

## version 1.2

`atchem2` has 10 named arguments:

1. `--model`: path to the model directory
2. `--output`: path to the output directory
3. `--reactionRates`: path to the output reaction rates directory
4. `--configuration`: path to the model configuration directory
5. `--constraints`: path to the constraints directory
6. `--spec_constraints`: path to the chemical constraints directory
7. `--env_constraints`: path to the environment constraints directory
8. `--photo_constraints`: path to the photolysis constraints directory
9. `--mcm`: path to the MCM data files directory
10. `--shared-lib`: path to the `mechanism.so` shared library

In addition, the `--help` flag displays a help message.

If a flag is not specified, AtChem2 will assume the default values, following this scheme:

```
                                                                      ./atchem2
                                                                          |
                                        +---------------------------+-------------------+
                                        |                           |                   |
                                    --model=`model/`           --mcm=`mcm/`  --shared_lib=`mechanism.so`
                                        | 
        +-------------------------------+------------------------------------------------------+
        |                               |                                                      |
    --output=`model/output/`      --configuration=`model/configuration/`           --constraints=`model/constraints/`
        |                                                                                      |
reactionRates=`model/output/reactionRates/`                    +------------------------+--------------------------+
                                                               |                        |                          |
                                       env_constraints=`model/constraints/environment`     photo_constraints=`model/constraints/photolysis`     species_constraints=`model/constraints/species`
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
