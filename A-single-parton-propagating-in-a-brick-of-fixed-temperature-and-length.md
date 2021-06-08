## Configuring the XML option file in JETSCAPE

Example of XML for the brick test, JETSCAPE/config/jetscape_user_brick.xml:
```
<?xml version="1.0"?>

<jetscape>
  
  <nEvents> 10000 </nEvents>
  
  <!--  JetScape Writer Settings -->
  <outputFilename>brick_out</outputFilename>
  <JetScapeWriterAscii> on </JetScapeWriterAscii>

  <!-- Hard Process -->
  <Hard>
    <PGun>
      <pT>120</pT>
      <parID>21</parID>
    </PGun>
  </Hard>
  
  <!-- Hydro  Module  -->
  <Hydro>
    <Brick>
      <T>0.2</T>
    </Brick>
  </Hydro>
  
  <!--Eloss Modules -->
  <Eloss>

    <deltaT>0.01</deltaT>
    <maxT>1</maxT>

    <Martini>
      <alpha_s> 0.3 </alpha_s>
      <pcut> 1.0 </pcut>
    </Martini>
  </Eloss>
  
</jetscape>
```

## Running

```
cd /rhic-ags-school/JETSCAPE-rhic-ags/build
./runJetscape ../config/jetscape_user_brick.xml
```

## Generating final state partons using Ascii output
```
cd /rhic-ags-school/JETSCAPE-rhic-ags/build
makedir ../../JETSCAPE-output
./FinalStatePartons brick_out.dat ../../JETSCAPE-output/my_final_state_partons.txt
```
Understanding the raw ASCII JETSCAPE output and processing the raw ASCII JETSCAPE output using "JETSCAPE/examples/FinalStatePartons.cc"


## Calculating the single-parton energy distribution using Python script
JETSCAPE/analysis/plot_energy_distribution.py

```
import numpy as np
import matplotlib.pyplot as plt

data = np.loadtxt("my_final_state_partons.txt")
energy_list = data.T[3]
n_bins = 100

plt.figure()
plt.hist(energy_list, n_bins, density=True, histtype='step', stacked=True, fill=False)
plt.xlabel('E (GeV)')
plt.ylabel('dN/dE')
plt.yscale('log')
plt.savefig("parton_energy_distribution.pdf")
```