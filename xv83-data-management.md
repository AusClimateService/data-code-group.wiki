Many of the CSIRO projects participating in the ACS will store data in the `xv83` project on NCI.
We therefore need a plan for managing `/g/data/xv83`.
This wiki page contains initial/draft thoughts on how to go about doing that for different types of datasets.

### Authoritative datasets

An authoritative dataset is the original/source version of a dataset.
For instance, the raw output (or raw with a minimal amount of post-processing)
from a model run or observational platform.
Many authoritative datasets are stored at NCI.
They are typically published on the [NCI data catalogue](https://geonetwork.nci.org.au),
which requires the authors to provide a bunch of detail about the dataset
(data description, contact information, license, etc)
for the public catalogue entry.
Upon publication, the dataset is issued with a DOI.

### Replica datasets

