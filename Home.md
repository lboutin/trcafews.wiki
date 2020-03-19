Welcome to the trcafews wiki!

This is where documentation can be added on input and output parameters.

EPASWMM module that export precipitations from FEWS and export simulation results to be loaded back into FEWS.

Documentation from Deltares for Python:
https://publicwiki.deltares.nl/display/FEWSDOC/Python+model+adapters+within+FEWS

Example of iMOD adaptor:
https://publicwiki.deltares.nl/display/FEWSDOC/iMOD+Adapter#iMODAdapter-Folderorganization



Getting started
===============

.. code:: python

   import trcafews as adaptor

   # read and write IPF files to pandas DataFrame
   df = adaptor.ipf.read('FEWS.ipf')
   adaptor.ipf.save('EPASWWM-out.ipf', df)


Authors
=======
This Python package was written primarily by Peter Bishop and Louis-Charles Boutin at Matrix Solutions Inc. for TRCA.