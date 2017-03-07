=== Welcome! ===
Welcome to the documentation wiki of the Common Partial-Wave-Analysis Framework (ComPWA). This wiki is meant to provide information about the installation of the framework, documentation of the ongoing development as well as howtos to get things running. Have fun!

=== Wiki Overview ===
:To learn how to install ComPWA, check these pages:
;[[Installation|Installation]]
;[[Useful-Links|Useful Links]] 
:If you want to contribute to the development, please notice our coding conventions and try using git:
;[[ComPWA-Coding-Conventions|Coding Convention]]
;[[Using-Git-to-contribute-to-ComPWA|Using Git]]

=== External pages ===
The Doxygen documentation of the source code can be found on the github pages of ComPWA:<br />
http://ComPWA.github.io/ComPWA<br />
<br />
The log of the automatic build can be found at TravisCI:<br />
https://travis-ci.org/ComPWA/ComPWA<br />

=== About ComPWA ===
ComPWA is a project to provide a flexible and modular Partial-Wave-Analysis framework for various use-cases. It was initiated and is developed by the [http://www-panda.gsi.de/ Panda] Collaboration (antiProton ANnihilation at DArmstadt) at [http://www.fair-center.eu/ Fair] (Facility for Antiproton and Ion Research). But ComPWA will not just be used for the Panda physics program, but also for various other experiments to provide a commonly used tool which is stable, efficient and provides comparable results.
At the moment there are many PWA-tools on the market, most used just for specific experiments and specific physics cases, some experiments even have multiple tools. But why write the same software again and again? E.g. the model describing physical processes should stay the same independent where and how there was a measurement of the process. Using the actual same implementation of the model does not only save a lot of time, it also ensures that two experiments are comparing the same thing. The same argument holds for optimization-routines and estimation-functions. It might even allow combined fitting of different experiments instead of taking the average of the results!<br />
The natural modularization, following the considerations above, would be to separate into experiment specific information, physics (models, formalisms), estimation how good the model fits the data and optimization of free parameters. The first considerations on this where discussed with experts from different experiments and different technologies where discussed and tested. The result of this process is the first <a href="pwa_requirements.pdf">requirement document</a> of the new PWA-Framework.<br />
This sketch illustrates the modular concept:
[[/fw.png|border|700px|Sketch of ComPWA modules]]