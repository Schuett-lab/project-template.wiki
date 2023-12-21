As we handle data collected about human subjects in much of our research and sometimes handle quite large amounts of data, we need to be relatively careful about how to do that to comply with data protection regulations and effectively. This page describes our way of doing that.

## Handling data we collected

Data that we collect ourselves should be created such that it can be anonymized as soon as possible and can be published alongside our publications for open science and reuse of the data. To enable this our general approach is:

1. Collect personal data and experimental data separately. 
  - Personal data should be restricted to the minimum (typically: name, e-mail, age) and collected on paper only to document consent & payment and to enable organisation of the experiment.
  - Experimental data should be collected electronically the experimental computer without any personally identifiable information and under an anonymous key that cannot be extracted from the personal data provided, i.e. sub-23 in random order, not the initials of the person or sub-01 for the first one.
  - It may be necessary to keep the information which key belongs to which person during the experiment to link different experimental sessions or similar things. If this is done, the link should be removed once data collection is complete. Data shall not leave the experimental machine before the link is irreversibly deleted.
2. Once data collection is complete, data should go to your synchronised project folder such that is available to all lab members that work on the project easily. It should never be edited in place. Until the data/project is published the data should be kept internal.
3. Once a publication is made about the data, the experimental data will be made publicly available. For this purpose, we usually use OSF.

## Handling large data sets
Large datasets should be copied around as little as possible. To enable this, follow the following guidelines:
- Put large datasets in shared folders such that they can be used by others, too. On the cluster, large ML datasets are stored under /mnt/irisgpfs/projects/bigdata_sets/
- Write all your code such that the place where the data is stored can be adjusted with a configuration file. 
