## Mechanism file

Mandatory. This file contains the chemical mechanism you wish to use. It must have extension “.fac”. All the reactions must be described in facsimile format, i.e. reaction rate, substrates and products, separated by signs “% : = ;”, i.e.
% k : A + B + ... = C + D + ... ;
The file must also contain the peroxy radical sum, i.e.
RO2 = RO2a + RO2b +...;
If there are no peroxy radicals, an empty sum should be used. Lines which do not start with “%” nor with “RO2=” are ignored.

Below is an example of a very simple mechanism file. The mechanism described contains only one reaction, A–>C occuring with reaction rate 1E-4 and there are no peroxy radicals.

    * ------------------------------------------------------------------- *;
    * SIMPLEST MECHANISM                                                  *;
    * ------------------------------------------------------------------- *;
    RO2 =;
    % 1e-4 : A = C ;

A more complex example of mechanism file can be viewed here. Subset mechanisms from the MCM website should be downloaded in Facsimile format and are suitable for direct input to the model.

## Initial concentration file

Mandatory. This file must have extension “.config”. It should contain two columns: first with MCM names of the species and second with the concentration in molecules cm-3. Concentration of -1 means end of input – anything following will be ignored. An example of initial concentration file is below.

    O          2192.515962496984
    O3         5.356756840167577E+11
    NO3        14010.124722567038
    end         -1
    all below is ignored
    NO         1.0992718929324424E+8
    NO2        1.8473660738403264E+09

Any species not included in this file will initialize with a default value of 0. It is not necessary to initialize species which are going to be constrained. Environmental variables have separate input fields below and should not be included in this file.

## Constraints

There are two types of constraints: species constraints and environmental constraints. These are provided as two zip files which contain a separate file for each constraint. Constraints can be provided on different timescales e.g. data every minute for NO and every hour for VOCs. The solver will interpolate between data points for less frequent data.

Important: When using constraining data the model start and stop time must be within the range of the constraining data to avoid undefined solver behaviour. The model start time is set in the model parameters section and the end time is determined by the size and number of steps.

### Species constraints file

Optional. This is a zip file containing data for any species you wish to constrain. The data for each species is contained in a separate file which is named with the MCM name for the species e.g. CH3COCH3. The first line of each file should be the number of data points contained in the file. Following this each line should have 2 numbers separated by spaces; the first number is the time that the data point occurs at in seconds, the second number is the species concentration in molecules cm-3.

All the data files should be placed in 1 zipped file with the file extension “.zip”

### Environmental constraints file

Optional. This is a zip file containing data for any environmental parameter you wish to constrain and the files have the same format as the species constraints. The environmental constraints are temperature, H2O, relative humidity (RH) (NB only 1 of H2O and RH should be provided to the model), pressure, M, dilution rate (DILUTE), declination angle (DEC), boundary layer height, JFAC, ROOFOPEN and photolysis rates. With the exception of the photolysis rates if these parameters are being constrained then the appropriate input in the Environment variables section should be set to CONSTRAINED

## Concentration output file

Optional. This is a file specifying which species concentrations you would like outputting from the model. It should be a list of MCM species names, 1 per line. This file should have the file extension “.config”

If this file is not provided by the user then the output will default to the same species as those in the initial concentrations file. The frequency of the output can be set in the model parameters section.

## Photolysis rates

Optional. This file allows the user to specify a different photolysis rate parameterization to the default parameterization used in the MCM. The format should use the same 3 parameter configuration (J = l*cosX@m*EXP(-n*secX) ) and the file should have the extension'.rates'

Example file: https://atchem.leeds.ac.uk/run/exdata/allfiles/photolysis_rates.rates

The photolysis rates file can also be used to specify a constant rate for each photolysis rate. The format for this file is number, rate coefficeint and name and the file should have the extension '.const'

Example file: https://atchem.leeds.ac.uk/run/exdata/allfiles/photolysis_rates.const
