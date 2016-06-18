All of the tools provided by this module retrieve their data from a single materialized view. This provides a significant performance boost, as well as, supports flexibility in the ways you can store your data. There are three supported ways you can store the data such that provided tools can make the materialized view. If your data deviates from the supported pattern, you can create a custom script to update the materialized view and still take advantage of all the functionality provided by this module.

## Method 1: The Chado Natural Diversity Tables.
This is the first method that was supported and the only method supported the for the 1.x versions of this module.
![](http://creately.com/jupiter/diagram/image/ipk5kqpu2)

## Method 2: Custom Genotype Call Table.
![](http://creately.com/jupiter/diagram/image/ipkbi8wt)

## Method 3: via Stock Genotype Table.
![](http://creately.com/jupiter/diagram/image/ipkh4bqy)