# Example Applications
You can have a look on the following example applications:
## DalitzAnalysis_D0KsKK
Example analysis of a Dalitz plot analysis of the decay D<sup>0</sup> = K<sup>0</sup><sub>S</sub>K<sup>-</sup>K<sup>+</sup>.
The application is build automatically when calling <code>make</code> (for building only this application and its dependencies call <code>make DalitzFitD03K</code>). 
Example files for configuration and amplitude model are located in <code>[Examples/DalitzAnalysis_D0KsKK/](https://github.com/ComPWA/ComPWA/tree/master/Examples/DalitzAnalysis_D0KsKK)</code>. Copy them to a directory outside the ComPWA source directory and run <code><COMPWA_BUILD_PATH>/bin/DalitzFitD03K</code> from that directory.
According to the model file a data sample is generated and the same model is fitted afterwards to that sample. Various plot are generated and saved to <code>pwa.root</code> and <code>pwa-invmass.pdf</code>.
An [python example](https://github.com/ComPWA/ComPWA/blob/master/Examples/DalitzAnalysis_D0KsKK/dalitzfit.py) with roughly the same functionality is also available.
