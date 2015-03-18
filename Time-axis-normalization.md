Time axis often is mistaken in CMIP5 files and leads to flawed studies or unused data.  Consequently, these files cannot be used or, even worse, produced erroneous results, due to problems in the time axis description.  We developed **a python program to check and rebuild a CMIP5-compliant time axis if necessary.** 

This step of the pipeline:
* **always checks time axis squareness depending on calendar, frequency, realm and time units,**
* **checks consistency between last theoretical date and end date in filename,**
* **corrects all mistaken timesteps,**
* **deletes time boundaries if necessary,**
* **changes time unites according to CMIP5 requirements if necessary,**
* saves diagnostic.

**WARNING: this script is based on (i) uncorrupted filename period dates and (ii) properly-defined times units, time calendar and frequency NetCDF attributes.**
***
To use our script as a stand-alone command-line: [https://github.com/Prodiguer/cmip5-time-axis](https://github.com/Prodiguer/cmip5-time-axis)