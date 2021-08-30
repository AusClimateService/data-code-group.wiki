Many ACS researchers working at CSIRO will be able to store data and code on `xv83`.
They can essentially do what we like in their own personal directory on `xv83`
(e.g. `/g/data/xv83/you123`),
but when it comes to sharing data with other researchers there will need to be some
standards/guidelines to ensure usability, transparency and reproducibility. 
This wiki page contains initial/draft thoughts on what those standards should be.

### Authoritative datasets

`/g/data/vx83/authoritative`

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

`/g/data/vx83/replica`

Many analyses conducted for the ACS will involve authoritative datasets
that aren't already available on NCI (e.g. a global reanalysis).
If there isn't a natural home elsewhere on NCI,
it may be necessary to download a (partial or complete) replica
of such a dataset and store it in `xv83`.

### Processed data  

`/g/data/vx83/processed`

While it isn't always necessary to store and share processed data
(because if you make the code and raw/original data available the processed data can be recreated),
it many cases it can be useful.
Examples of processed data might be simple manipulations of authoritative datasets
to achieve a desired grid resolution, temporal frequency or file format,
through to more complex processing to calculate a statistical quantity or climate diagnostic.
While the simple manipulations are likely to only be of use to other researchers within the ACS,
the complex products might be made available to stakeholders and/or the public. 
