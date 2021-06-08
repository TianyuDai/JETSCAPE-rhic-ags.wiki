# Adding a new module to energy loss directory
Find `CustomModule.cc`, `CustomModule.h`, `Lorenz.h` in `analysis/new_modules`, and copy them to `src/jet/`
```
cp /rhic-ags-school/JETSCAPE-rhic-ags/analysis/* ../src/jet
``` 
Re-compile JETSCAPE
```
cd  /rhic-ags-school/JETSCAPE-rhic-ags/build
cmake –DUSE_MUSIC=ON ..
make -j
```
Create a new XML file, `config/jetscape_user_custom.xml`, add the new module into it
```

```
Run JETSCAPE with the new energy loss module
```
cd  /rhic-ags-school/JETSCAPE-rhic-ags/build
./runJetscape ../config/jetscape_user_custom.xml
```
Run `FinalStatePartons` to process Ascii output file, and plot the final parton energy distribution. Remember to change the file name in `plot_energy_distribution.py`! 
```
./FinalStatePartons custom_brick_out.dat ../../JETSCAPE-output/custom_final_state_partons.txt
cd ../analysis
python3 plot_energy_distribution.py
```
