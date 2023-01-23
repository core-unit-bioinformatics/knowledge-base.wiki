author | date | tags
--- | --- | ---
SW | 2023-01-23 | software, svim, control, parameters

# SVIM

Structual vartiant callerStructural variant identification using raw long reads 

## Citable sources

- [2019 initial release](https://doi.org/10.1093/bioinformatics/btz041):
    ```
    David Heller, Martin Vingron, SVIM: structural variant identification using mapped long reads, Bioinformatics, Volume 35, Issue 17, 1 September 2019, Pages 2907-2915
    ```

## FAQ

### Important information regarding analysis and filtering
Unlike many other SV callers, **SVIM does not filter its output but writes out all SV calls and their respective scores**. This means that even low-scoring calls supported by only a single read are contained in the output. Actually, often the majority of calls output by SVIM are calls supported by one or two reads. These calls with very low score are almost always caused by sequencing or alignment errors. It is therefore **highly recommended to filter the variant calls** that SVIM produces based on these scores.

***How is the score defined that each variant call receives?***
SVIM outputs a score between 0 and 100 for each variant call (a higher score meaning that the call is more trustworthy). You can find the scores in the QUAL column of the VCF output. Since the publication of our manuscript, we changed the score formula so that it is now mainly based on the number of supporting reads. Additionally, the agreement between the supporting reads concerning the span and position of the SV is taken into account.
For more details go to https://github.com/eldariont/svim/wiki

***How do I filter the SV calls after running SVIM?***
The filtering of variant calls is always a trade-off between precision and recall. Filtering more strictly usually increases precision and removes false positives but also decreases recall/sensitivity. Applying more lenient filtering has the opposite effect.

Generally, filtering the variant calls produced by SVIM is as easy as removing all calls with a score below a certain threshold, e.g. only including calls with score >= 10: 
    ```
    bcftools view -i 'QUAL >= 10' variants.vcf'   
    ```

Because the score depends on the number of supporting reads, its distribution varies with the sequencing coverage in the input. Therefore, we cannot make a general statement about suitable score cutoffs. **For high-coverage datasets (>40x), we would recommend a threshold of 10-15.** For low-coverage datasets, the threshold should be lower.

A good approach could also be to select a cutoff that returns the expected or desired number of calls. A recent study by the Human Genome Structural Variation Consortium (HGSVC), for instance, estimated the average number of deletions and insertions per individual to be 9,488 and 15,337, respectively (Chaisson et al., 2019, https://www.nature.com/articles/s41467-018-08148-z).

## Additional information regarding SVIM-asm
There is a related tool for haploid or diploid genome-genome alignments called SVIM-asm (https://github.com/eldariont/svim-asm), but this tool doesn't calculate a QUAL score and therefore you can't filter for trustworthy calls, which results in very high number of calls for all categories.

Sources:
- [github.com/eldariont/svim](https://github.com/eldariont/svim)
- [github.com/eldariont/svim-asm](https://github.com/eldariont/svim-asm)
