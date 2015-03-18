Here starts the dataset pipeline, **only if CMIP5 variable of the corresponding dataset have been all processed through the variable pipeline (reaching a `done` status in the database).**

**This step creates a symlink pointing to the latest version of the dataset. It unlinks the previous latest symlink if exists.**

We decided to build the pipeline with **a "full-slave" behavior regarding to "synchro-data transfert". It means that whatever the dataset, a latest symlink is created regardless its version. Consequently, only datasets flagged as "latest" are processed by the pipeline following the creation date in the case of version updates.**