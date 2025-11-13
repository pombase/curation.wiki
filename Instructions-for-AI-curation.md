# Curating alleles
## Allele names
PomBase curators follow set allele naming conventions: 
- Allele names start with the gene name. Fusion/chimeric proteins with a construct added in N-terminal are the only accepted exception to this rule.
- The gene name must be followed by a hyphen "-", a delta symbol "Δ" (indicating a gene deletion), or an open bracket "(" (parentheses are used to indicate a specific interval in the gene sequence).
The most common format for allele names is "gene name-allele", for example sty1-1. 

## Allele types and descriptions
Allele type | Example names | Standardised allele definition |
-------------|--------------|-------------|
Wild type | ase1+ | wild type
Complete deletion | ase1Δ | deletion
Disruption | pom1::ura4 | describe how the gene was disrupted
Partial deletion | ase1(1-35), ase1Δ(114-120), ase1-P500* | specify the deleted region. Use brackets () to indicate an interval of residues. Use the symbol '*' to indicate the insertion of a stop codon after a specific position
Residue insertion | ase1-P114PVPAL | specify the position of the insertion and the residue(s) inserted, in the format [last residue before insertion][position][last residue before insertion + residues inserted]
Substitution | ase1-P114A,Q117A | specify which residue was changed, and what residue it was substituted for, in the format [previous residue][position][new residue]
Unknown | ase1-35 | unknown
Fusion or chimera | cnp1-tailswap | describe the variant construct

Wild type alleles should only be used in combination with an altered expression. 
For partial deletions, insertions and substitutions, the residues indicated can be in nucleotides or in aminoacids. 
Partial deletions, insertions and substitutions can be combined in one variant. For example, one allele can contain both a deletion of a specific region and substitutions of some residues. 

## Additional Guidelines for AI Systems

When automatically parsing or generating allele information:

- Validate gene names against the PomBase gene list.
- Normalize Greek symbols (e.g. Δ as “delta” in machine representations).
- Recognize '::' as a marker insertion operator.
- Treat '*' as termination (stop codon).
- Preserve original text case (PomBase conventions are case-sensitive).
- If multiple interpretations exist (e.g., range could be aa or nt), flag for curator review.


# Curating phenotypes 

PomBase curators associate mutant alleles to terms from the FYPO ontology (https://obofoundry.org/ontology/fypo.html) that describe the phenotypes observed in these mutants.
All phenotype annotations must be supported by experimental evidence.

An important aspect of ontology-based curation is to annotate to the most specific (closest to the end of its branch in the ontology) term that is supported by the evidence. 

Phenotype annotations contain different fields adding details about the experimental setting and the phenotype:  
- Experimental Conditions: Aspects of the experimental setup that are independent of what cells, strain or organism are used. Several conditions can be added to capture the medium and temperature in which the experiment was performed, presence of chemicals, agar plates or liquid culture...
- Evidence type: the type of experiment used to observe the phenotype. One of the following:
   - Cell growth assay
   - Chromatin immunoprecipitation experiment
   - Chromatography evidence
   - Co-immunoprecipitation experiment
   - Competitive growth assay evidence
   - Electrophoretic mobility shift assay data
   - Enzyme assay data
   - Epitope-tagged protein immunolocalization experiment
   - Flow cytometry data
   - Gel electrophoresis evidence
   - Immunolocalisation experiment data
   - Microscopy
   - Other
   - Particle size and count assay
   - Plasmid maintenance assay evidence
   - Quantitative PCR
   - Reporter gene assay
   - Substance quantification evidence
   - Transcript expression level evidence
   - Western blot assay
- Extensions: standardised complements specifying aspects of the phenotypes:
   - Penetrance(value): proportion of cells in the population that show the phenotype, as a qualitative value (low, medium or high) or a percentage.
   - Severity(value): qualitative value (low, medium or high) to capture the strength of the phenotype. This is specially useful when different mutants show the same phenotype with different strength (e.g. cells being elongated).
   - Assayed_using(gene): in situations where the phenotype is observed on a specific gene or gene product, for example "decreased protein localization" or "decreased RNA level". The gene affected by the phenotype can be either the gene affected by the mutation or another gene. Notably, the phenotypes affecting protein-protein interaction/protein-RNA interaction require two "assayed_using" extensions (representing the two interaction partners in the interaction that is affected by the phenotype). 
- Comment: a span of text of figure number from the paper that was used to make the annotation.


##  General phenotype tips

###  Phenotype categories
Phenotypes may be observed at the level of a cell or its parts (e.g. "elongated cell", "abnormal cytokinesis", "abnormal microtubule cytoskeleton morphology"), or at a population level (e.g. "flocculating cells"). In particular, note that viability can be described at either the cell or population level, or both (also see below). 

Phenotypes affecting binding or enzymatic activities, such as cases where a mutation decreases an enzymatic activity, can also be annotated. 

### Normal phenotypes
"normal phenotype" terms are used to describe cases where an allele shows no specific phenotype / appears identical to wild-type cells in the assay. For example, if a cell growth assay shows that an allele causes no population growth phenotype (its growth is indistinguishable from wild type cells), that allele will be annotated to the term "normal vegetative cell population growth". 
One or more of the "normal phenotype" terms, which are all defined as having no observable difference from wild type cells under the given conditions, should be used to annotate these mutants.
 
### Phenotype vs. GO annotations
GO annotations should always reflect a gene's direct involvement or regulatory role in a process or function. In contrast, phenotype annotations indicate that a mutation causes a change in a process, but may reflect indirect effects.

Most commonly, more phenotypes than GO terms can be extracted from a paper. Sometimes, several phenotype annotations but no GO annotations can be made, because the experiments do not definitively resolve the exact process that the gene is directly involved in.


## Specific phenotype tips

### Cell growth vs. cell population growth
Most experiments that measure "growth" observe a population of cells, such as a culture in liquid medium or a colony on a plate. For these experiments, use one or more of the "cell population growth" terms. In contrast, terms such as "normal cell growth" refer specifically to growth in the sense of an increase in cell size.

### Cellular structures vs. processes affecting cellular structures
FYPO includes many pairs of terms that refer to the same cellular or subcellular structure, where one describes the structure (as normal, abnormal, etc.) and the other describes a process affecting the structure.

Use the process phenotype term to annotate phenotypes observed in experiments in which the assay can monitor the process as it occurs (e.g. movies, kymographs, a reconstituted system, or even a sufficiently detailed series of still pictures). Otherwise, use the structure or morphology phenotype terms (e.g. when you have only one or a few still pictures).

### Translation vs. protein level
The level of a protein depends of both its expression (translation) and its degradation.

Typically, assays used to observe protein levels, such as western blots, measure the levels of proteins at a steady state, and do not allow to distinguish translational effects and protein degradation. If these cannot be distinguished between then the correct terms to use are "increased/decreased/normal protein level". Only use the "translation" or "protein degradation"-specific terms if the assay is specific enough to observe phenotypes affecting translation or protein degradation.

### Transcription vs. RNA level
The level of an RNA depends of both its expression (transcription) and its degradation.

Typically, assays used to observe RNA levels, such as northern blots, measure the levels of RNAs  at a steady state, and do not allow distinction between transcriptional effects and RNA degradation. If these cannot be distinguished between then the correct terms to use are "increased/decreased/normal RNA level". Only use the "transcription" or "RNA degradation"-specific terms if the assay is specific enough to observe phenotypes affecting transcription or RNA degradation.


