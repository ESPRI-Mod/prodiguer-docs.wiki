This step **highlights chunked files producing overlaps in a time series.** The period covered y a CMIP5 variable is spitted in several files depending on the model, the frequency, the period, etc. Sometimes, an overlap occurs leading to deprecated file(s).

We decided to check the period part of the filename to create a graph of nodes and found the shortest path between the start and end dates. **If a shortest path is found and overlapping files exist, we remove the corresponding hard link in `/prodigfs/esg/CMIP5/process/.`**. When no shortest path cannot be found (i.e., a gap appears in the time series), nothing happens.

**WARNING: we always refer to filenames and assume that they are correct.**