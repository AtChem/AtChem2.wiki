Chemical mechanisms (`*.fac`) extracted recently from the MCM website may cause an error when compiling the model. The build process is interrupted with the following message:
```
Reading input file
looping over inputted RO2s
Traceback (most recent call last):
  File "./build/mech_converter.py", line 503, in <module>
    main()
  File "./build/mech_converter.py", line 498, in main
    convert(input_filename, mech_dir, mcm_dir)
  File "./build/mech_converter.py", line 281, in convert
    new_rhs = tokenise_and_process(value, variablesDict)
  File "./build/mech_converter.py", line 94, in tokenise_and_process
    new_rhs += 'q(' + str(variablesDict[varname]) + ')'
KeyError: 'NO'
```

The error is caused by the following lines in the `Complex reactions` section of the `.fac` file:
```
KNO = KRO2NO*NO ;
KHO2 = KRO2HO2*HO2*0.706 ;
KRO2 = 1.26D-12*RO2 ;
KNO3 = KRO2NO3*NO3 ;
KTR = KNO + KHO2 + KRO2 + KNO3 ;
K16ISOM = (KTR*5.18D-04*EXP(1308/TEMP)) + (2.76D07*EXP(-6759/TEMP)) ;
```

The `K16ISOM` rate coefficient is part of **CRI**, the reduced version of the MCM (http://cri.york.ac.uk/), and has been included in the MCM database by mistake. It is unclear when this mistake will be corrected on the MCM website. In the meantime, the recommended workaround is to delete or comment (using `*`) the above lines in the `.fac` file and rerun the `build_atchem2.sh` script.