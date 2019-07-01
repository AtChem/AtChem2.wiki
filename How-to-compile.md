# Compilation

## version 1.1.*

```
./tools/build.sh model/mechanism.fac src/gen/ model/configuration/ mcm/
```

## version 1.0 and earlier

```
./tools/build.sh ./path/to/mechanism.fac ./src/ ./path/to/modelConfiguration/
```

# Execution

## version 1.2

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

## version 1.1.*

```
./atchem2 model/output/
          model/output/reactionRates/
          model/configuration/
          mcm/
          model/constraints/species/
          model/constraints/environment/
          model/constraints/photolysis/
```

## version 1.0 and earlier

```
./atchem2 modelOutput/
          instantaneousRates
          modelConfiguration/
          speciesConstraints/
          environmentConstraints/
```
