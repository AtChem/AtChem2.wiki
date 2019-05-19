A rough guide

Rather than positional arguments, the atchem executable now takes `--model`, `--output`, `--reactionRates`, `--configuration`, `--constraints`, `--env_constraints`, `--photo_constraints`, `--spec_constraints`, `--mcm`, and `--shared-lib`.

The 'default' directory structure looks like
```
                                 model_dir                                          mcm_dir        shared_lib_dir
                                      | 
     +--------------------------------+--------------------------+
     |                                |                          |
 output_dir                     configuration_dir           constraints_dir
     |                                                           |
reactionRates_dir                       +------------------------+----------------------+
                                        |                        |                      |
                              env_constraints_dir   photo_constraints_dir  species_constraints_dir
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
