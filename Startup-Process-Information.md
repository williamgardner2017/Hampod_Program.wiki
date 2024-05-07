
## Context
Since The Hamlib Library currently being used supports multiple rigs, the Hampod needs a system which can handle this list. The startup process will have the option to grow dynamically to include the new radios Hamlib adds when it updates. This is done via creating and updating a group of text files whenever Hamlib updates. This creates an internal database that links each of the companies to each of their models and the respective Hamlib radio ID.  

|     Make and Model Text Files                        |                                                      |
|------------------------------------------------------|------------------------------------------------------|
|     File Name                                        |     Description                                      |
|     Company_List.txt                                 |     List of all the companies supported by Hamlib.   |
|     <COMPANY>_Model.txt   (e.g. Icom_Model.txt)      |     List of models for each respective company.      |
|     <COMPANY>_Hamlib.txt   (e.g. Icom_Hamlib.txt)    |     List of Hamlib IDs for each respective model.    |