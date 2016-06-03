This page exists to reproduce the discussion from a PR to a previously existing version of this repository regarding a fix to the `pin1at` node in `psmc_check`. Each comment is prepended by the name of the person who wrote it.

@richardjedgar

ACIS Ops please review these changes...

I've added code to psmc_check.py to make it roll aware.

Tom and I have come up with a decent-fitting model, which is rather different in most details from the previous one. This is essentially his fit5_psmc_spec.json file, with minor changes of mine.

I have bumped the VERSION number from 0.3 to 0.4.

Comparison between the old and new PSMC models can be done on recent weeks by looking at these web pages:

old: http://cxc.cfa.harvard.edu/acis/PSMC_thermPredic/APR1816/oflsa/
new: http://cxc.cfa.harvard.edu/acis/tmp/psmc_APR1816/index.html

old: http://cxc.cfa.harvard.edu/acis/PSMC_thermPredic/APR0416/oflsc/
new: http://cxc.cfa.harvard.edu/acis/tmp/psmc_APR0416/index.html

The Detector Housing Heater was turned on on 2015:223. To assess how much of an overprediction we should expect from the present model (0.4) if we turn the heater off again, I've plotted residuals in guifit (data minus model vs. data) for two time periods, using this model: [a] the 400 days prior to turning the heater on in 2015, and [b] the 245 days after turning the heater on. In the hot case, it appears that the model overpredicts the heater-off case by 1 to 2 degrees C, which we can live with until such time as there's enough heater-off data to recalibrate if need be.

Before the heater was turned off: 
![guifit_5b_2015_222_400days](https://cloud.githubusercontent.com/assets/9807359/14653896/384dc6c2-0649-11e6-8d64-e8518bfa692c.png)

After the heater was turned on:
![guifit_5b_2016_102_245days](https://cloud.githubusercontent.com/assets/9807359/14653901/44f36832-0649-11e6-94da-7088f443f4c5.png)

