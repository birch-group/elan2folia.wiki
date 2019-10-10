This task is performed by running a Python script.

### Prerequisite
The Python (version 3) environment needs to have [folia](https://github.com/proycon/foliapy) installed.

### Assumption
The folder structure on your computer is the same as the folder structure on [this GitHub page](https://github.com/birch-group/elan2folia).

### Script execution
For example, to compare _**I_2016_07_18_0_annotator1.folia.xml**_ and _**I_2016_07_18_0_annotator2.folia.xml**_ in "**data**" subfolder of "**elan2folia**" folder:
* run the following command line under "**elan2folia**" folder to create _**I_2016_07_18_0.csv**_ supposedly in "**data**" subfolder:
  ```shell
  python morphological_pairwise_comparison.py data/I_2016_07_18_0_annotator1.folia.xml data/I_2016_07_18_0_annotator2.folia.xml data/I_2016_07_18_0.csv
  ```
* upload _**I_2016_07_18_0.csv**_ to **Google Drive** and open it with **Google Sheets**

**Note:** _morphological_pairwise_comparison.py_ depends on _morphological_features.py_.