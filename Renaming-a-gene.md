 * In Artemis, fix the primary_name and make the old name a /synonym.
 * In Artemis, fix the label on any antisense gene names and make the old name a synonym.
 * Fix deletion allele names in Canto, making the old name a synonym (other alleles using the previous gene name do not need to be changed). Ensure that the deletion alleles are fixed for both genes if the previous name is now the primary name for another gene.
 * Fix or remove any deletion allele names from PHAFs files (the primary name is a non-mandatory column, so removing is fine). Ensure that the deletion alleles are fixed for both genes if the previous name is now the primary name for another gene.
 * Check after the next update that no alleles remain (It is easy to miss those in multi-allele genotypes)
 * Check that the gene name is not used in any annotation extensions