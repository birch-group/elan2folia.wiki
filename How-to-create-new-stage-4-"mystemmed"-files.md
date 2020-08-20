This task is performed by running a Python script.

### Prerequisite
The Python (version 3) environment needs to have the following third-party packages installed:
* [pymystem3](https://github.com/nlpub/pymystem3)
* [pympi-ling](https://github.com/dopefishh/pympi)
* [folia](https://github.com/proycon/foliapy) (version 2.2.2: pip install folia==2.2.2)

### Assumption
The folder structure on your computer is the same as the folder structure on [this GitHub page](https://github.com/birch-group/elan2folia).

### Script execution
For example, to create a new stage-4 "mystemmed" file from _**I_2016_07_18_0.eaf**_ in "**data**" subfolder of "**elan2folia**" folder:
* run the following command line under "**elan2folia**" folder:
  ```shell
  python elan2folia.py data/I_2016_07_18_0.eaf
  ```
    ![python elan2folia B_2014_10_24_1](https://birch.flowlu.com/files/download/34a40f55-b86a-11e9-b3dc-fa163e7d9ee1)
* look for the output file, _**I_2016_07_18_0.folia.xml**_ , in "**data**" subfolder after the script has been executed

**Note:** _elan2folia.py_ depends on _tokenization.py_ and _morphology.py_.