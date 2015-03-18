**A CMIP5 dataset is a partitioned as a collection of files.** **Using `cdscan`command-line from the `cdat` python library, the CMIP5 files are fictitiously concatenated along time dimension through XML files.** These aggregations avoid to deal with the files splitting depending on model and frequency over a time period. **These XML aggregations contains all metadata, together with information describing how the dataset is partitioned into files.**

Each variable in the pipeline is scanned by `cdscan -x` command-line. **The produced XML follows the CMIP5 Data Reference Syntax and is stored on:**

**`/prodigfs/esg/xml/CMIP5/<experiment>/<realm>/<frequency>/<variable>/.`**

**as:**

**`cmip5.<model>.<experiment>.<ensemble>.<frequency>.<realm>.<MIP_table>.<variable>.<version>.xml`**

Consequently, **each variable directory groups the XML aggregations of all ensembles of all models**.

These aggregation can be used with `cdms` python-module from `cdat` using a simple: `cdms.open('aggregation.xml')`.