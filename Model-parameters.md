Model Parameters

Number of steps and step size: The total time of the model run is determined by the number of steps and the step size. The step size controls how often the concentration output is produced. To run a model for 2 hours with output every 5 minutes would require a step size 300s and 24 steps

Max nr. of constrained species and Max. nr of constrained species:

These control the maximum size of a constraint file and maximum number of constrained species and can usually be left as the default values

Rates output step size: Frequency of output for the production and loss rates (seconds)

Model start time: Seconds. If using constraining data the model start time must be within the range of the constraint data and the total run time of the model (determined by the number of steps and the step size) must give a model end time which is also within the range of the constraining data.

Jacobian output step size: This function is no longer available due to problems caused by the large output files created.

Latitude and longitude: Should be set to the location of the experiment

Day, month and year: Should be set to the date of the experiment

Inst. Rates output step size: Frequency of output for the instantaneous rates for every reaction in the model (seconds). The output is produced as 1 file for each step and the name of the file corresponds to the time in seconds
Other

Job name – Only use A-Z0-9_– characters and do not use spaces. The server will append an integer to the name to ensure that each job has a unique ID.

Description – this can be used to record any information you like about the model and is optional.

JFAC species: Used to compare a constrained photolysis rate to the photolysis rate calculated by the model. The factor by which they differ is used to correct the other calculated photolysis rates.

Production and Loss rates output: These are used to specify which species the production and loss rates should be output for.
