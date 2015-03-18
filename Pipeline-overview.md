![](http://dods.ipsl.jussieu.fr/glipsl/SPPP.png)

Large size : [http://dods.ipsl.jussieu.fr/glipsl/SPPP.png](http://dods.ipsl.jussieu.fr/glipsl/SPPP.png)

***

This pipeline is based on SQLite database that allows a **parallel**, **orderly** and **asynchronous** post-processing on CMIP5 files stored in `/prodigfs/esg/CMIP5/.`. In fact, the workflow is divided into **two related pipelines**: the **variable pipeline** and the **dataset one**. A CMIP5 dataset groups a version several variables. **A dataset cannot be processed if all its variables do not reach the end of the variable pipeline without errors.** 

Each entry in the SQLite database describes and follows the post-processing progress of a variable or a dataset using different fields as an ID key, the transition (step) name, its state (`S0XXX` for variable pipeline and `S1XXX` for dataset pipeline), the status (`waiting`, `running`, `error` or `done`), the corresponding pipeline (`CMIP5_001` for variable pipeline and `CMIP5_002` for dataset pipeline) or its creation date. 

Then, a python daemon, called a `worker` and supported by an API, asks the database for waiting jobs regardless the step name. Each post-processing step is carried by a Python or Shell script. Accordingly to the job, the worker runs the corresponding script. Finally the worker updates the entry status in the database to go to the next transition.

**Consequently, a dataset is processed when all the corresponding variables reach the `done` status. No more jobs appears when all variables and datasets reach the `done` status.**