All of the tools provided by this module retrieve their data from a single materialized view. This provides a significant performance boost, as well as supports flexibility in the ways you can store your data. There are three supported ways you can store the data such that provided tools can make the materialized view. If your data deviates from the supported pattern, you can create a custom script to update the materialized view and still take advantage of all the functionality provided by this module.

###Comparison of Methods:

| Method | Name           | Custom Tables | Supports Meta-data | # Tables | Comments                                                                                                                                          |
|--------|----------------|---------------|--------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | ND Experiment  | No            | Yes                | 14       | Not suitable beyond 3 million genotype calls.                                                                                                     |
| 2      | Genotype Call  | Yes           | Yes                | 10       | Most efficient; although it touches the same number of tables as Method #3 there are less records per genotype call.                              |
| 3      | Stock Genotype | No            | No                 | 10       | A good alternative if you don't want to use custom tables but have a lot of data. Similar efficiency to Method #2 but less support for meta-data. |


**All three methods store Markers & Variants in the same way.** For the purposes of this module, a variant is a location on the genome where variation has been detected and has a type of SNP, MNP, Indel, etc. A marker then indicates which method the genotype calls associated with it were determined by. For example, you may have a variant on Chromosome 1 at position 45678 that you detected variation through two different methods. Each method would be indicated as a marker and all the genotype calls detected by that method would be attached to the appropriate marker and not directly to the variant. This has been determined necessary since the level of trust and how you interpret any quality meta-data will depend on the method.

## Method 1: The Chado Natural Diversity Experiment Tables.
This is the first method that was supported and the only method supported the for the 1.x versions of this module.
![](http://creately.com/jupiter/diagram/image/ipk5kqpu2)

To try to give you an idea of the records needed we will consider a single line in a VCF file where there are only two alleles and six stocks:

| # Records | Tables                                                     | Example                                           | Explanation                                                                                                                                                                                                                                  |
|-----------|------------------------------------------------------------|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2         | feature                                                    | "LcChr1p555" and "LcChr1p555 GBS Marker"          | One each for variant and marker where the variant may already exist.                                                                                                                                                                         |
| 2         | featureloc                                                 | Chr1:554-555 for each.                            | Locate each of the variant and marker on the chromsome.                                                                                                                                                                                      |
| 1         | feature_relationship                                       | "LcChr1p555 GBS Marker" is_marker_of "LcChr1p555" | Link the marker and variant.                                                                                                                                                                                                                 |
| 6         | genotype, feature_genotype                                 | "AA", "AC", "CC"                                  | One genotype record per unique allele call. NOTE: the allele call must be unique to the marker in order to be able to trace from marker to stock. Thus there will be a record for "T" for marker5 and a separate record for "T" for marker9. |
| 18        | nd_experiment_genotype, nd_experiment, nd_experiment_stock | All Foreign Keys                                  | Three records per stock in order to link the stock to it's allele through the natural diversity tables.                                                                                                                                      |
| 6         | stock                                                      | Stock1, Stock2, etc.                              | One per stock (may already exist)                                                                                                                                                                                                            |
| 6         | nd_experiment_project                                      | Again Foreign Keys                                | One per nd_experiment to link it to the project. Note there will be one nd_experiment per stock/marker combination.                                                                                                                          |

**Total: 41 records per line in a VCF with only 6 stocks and 2 alleles per variant.**

## Method 2: Custom Genotype Call Table.
![](http://creately.com/jupiter/diagram/image/ipkbi8wt)

## Method 3: via Stock Genotype Table.
![](http://creately.com/jupiter/diagram/image/ipkh4bqy)