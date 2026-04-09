This is an explanation of some VEP plugins that produce score of potential interest (also within the Variant Interpretation Pipeline)
___
REVEL - (A variant-level missense pathogenicity score. Higher values indicate higher likelihood of pathogenicity).
- Plugin explanation: https://github.com/Ensembl/VEP_plugins/blob/release/115/REVEL.pm
- Data download: https://sites.google.com/site/revelgenomics/downloads
- Comments:
  - needs the additional parameter `--assembly GRCh38` to run
  - did not work for me as a VEP plugin. Instead I extracted the needed data from the file (see Data download) via ID matching in a python script

CADD - A variant-level deleteriousness score (PHRED-like scaled). Higher values indicate greater predicted deleteriousness.
- Plugin explanation: https://github.com/Ensembl/VEP_plugins/blob/release/115/CADD.pm
- Data download: https://cadd.gs.washington.edu/download

SpliceAI - A variant-level splice disruption probability score, representing the strongest predicted splice effect.
- Plugin explanation: https://github.com/Ensembl/VEP_plugins/blob/release/115/SpliceAI.pm
- Data download: # https://basespace.illumina.com/s/otSPW8hnhaZR 