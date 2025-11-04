# Curating alleles
## Allele names
PomBase curators follow set allele naming conventions: 
- Allele names start with the gene name. Fusion/chimeric proteins with a construct added in N-terminal are the only accepted exception to this rule.
- The gene name must be followed by a hyphen "-", a delta symbol "Δ" (indicating a gene deletion), or an open bracket "(" (parentheses are used to indicate a specific interval in the gene sequence).
The most common format for allele names is "gene name-allele", for example sty1-1. 

## Variant types and descriptions
Variant type | Example names | Description |
-------------|--------------|-------------|
Wild type | ase1+ | wild type
Complete deletion | ase1Δ | deletion
Disruption | pom1::ura4 | describe how the gene was disrupted
Partial deletion | ase1(1-35), ase1Δ(114-120), ase1-P500* | specify the deleted region. Use the symbol * to indicate the insertion of a stop codon after a specific position
Residue insertion | ase1-P114PVPAL | specify the position of the insertion and the residue(s) inserted
Substitution | ase1-P114A,Q117A | specify which residue was changed, and what residue it was substituted for
Unknown | ase1-35 | unknown
Fusion or chimera | cnp1-tailswap | describe the variant construct

Wild type alleles should only be used in combination with an altered expression. 
For partial deletions, insertions and substitutions, the residues indicated can be in nucleotides or in aminoacids. 
Partial deletions, insertions and substitutions can be combined in one variant. For example, one allele can contain both a deletion of a specific region and substitutions of some residues. 


# Curating phenotypes 

PomBase curators associate specific alleles to terms from the FYPO ontology  describing the phenotypes observed in a specific mutant.
Annotation extension: this field appears once you have selected a phenotype term. Always click the Add button to see if you can specify:
Penetrance: proportion of cells in the population that show the phenotype, can be a qualitative value or a percentage.
Severity: qualitative value to capture the strength of the phenotype. This is specially useful when several mutants show the same phenotype with different strength (e.g. cells being elongated).
Others: certain terms allow for other extensions. In general they are self-explaining, but here some important clarifications:
Other extensions
Evidence code: the type of experiment where the phenotype was observed.
Conditions: Conditions are aspects of the experimental setup that are independent of what cells, strain, organism, etc. are used. Type and select from the autocomplete options. Several conditions can be added, and capture the medium or temperature used, presence of chemicals, agar plates or liquid culture, etc.
Comment: it's very useful for us if you indicate the figure or table where this phenotype comes from.
# General phenotype tips
## Phenotype vs. GO annotations
GO annotations should always reflect a gene's direct involvement or regulatory role in a process or function. In contrast, phenotype annotations indicate that a mutation causes a change in a process, but may reflect indirect effects.

Most commonly, more phenotypes than GO terms can be extracted from a paper. Sometimes, several phenotype annotations but no GO annotations can be made, because the experiments do not definitively resolve the exact process that the gene is directly involved in.

## Phenotype categories
Phenotypes may be observed at the level of a cell or its parts (e.g. "elongated cell", "abnormal cytokinesis", "abnormal microtubule cytoskeleton morphology"), or at a population level (e.g. "flocculating cells"). In particular, note that viability can be described at either the cell or population level, or both (also see below). 
Phenotypes affecting binding or enzymatic activities, such as cases where a mutation decreases an enzymatic activity, can also be annotated. 

## Normal phenotypes
Often, a mutant will be assayed for a phenotype but will appear identical to wild-type cells in the assay. One or more of the "normal phenotype" terms, which are defined as having no observable difference from wild type under the given conditions, can be used to annotate these mutants. 
A mutant may show a normal phenotype in one aspect, but abnormal phenotypes in others (for example, cells may grow at a normal rate, but have an abnormal morphology). It is not necessary to annotate all respects in which a mutant cell is normal, only those that are unexpected or otherwise interesting.

## Targets of mutated genes
For any phenotype where an effect on the amount, stability, localization, etc. of a specific gene or gene product (protein or RNA) was measured, an extension should be included to identify the genes, RNAs, or proteins used in the experiment. For example, if a mutation on gene A results in an increased amount of RNA transcribed from gene B, the phenotype annotation should be made with an extension specifying that gene B is affected. 
Sometimes it may be necessary to specify two targets, For example, if a mutation in gene A causes "decreased binding" between protein B and protein C, include extensions for both genes B and C.

If the localization of a protein or RNA is altered in a mutant compared to wild type, this should be annotated as a phenotype of the mutated gene (which may be different from the gene encoding the mislocalized product). Include an extension to identify the mislocalized protein/RNA, as described above. For example, if deletion of gene A causes gene B to localize to the cytoplasm instead of the nucleus, annotate A to an "abnormal protein localization" term (such as "abolished protein localization to nucleus, with protein mislocalized to cytoplasm"), and mention B in an extension.

# Specific phenotype tips
## Cell growth vs. cell population growth
Most experiments that measure "growth" observe a population of cells, such as a culture in liquid medium or a colony on a plate. For these experiments, use one or more of the "cell population growth" terms. In contrast, terms such as "normal cell growth" refer specifically to growth in the sense of an increase in cell size.

## Slow growth, decreased cell density and decreased growth
"Slow cell population growth" refers specifically to when the rate of growth (slope) of a cell population is decreased. "Decreased cell density in stationary phase" refers to when a population reaches stationary phase at, and maintains, a lower cell density than wild type (the rate of growth may still be the same as wild-type). An allele may be annotated to both terms. If you do not know which of these is decreased (typically if cells are grown on agar plates for a number of days and then observed) use "decreased cell population growth".

## Cellular structures vs. processes affecting cellular structures
FYPO includes many pairs of terms that refer to the same cellular or subcellular structure, where one describes the structure (as normal, abnormal, etc.) and the other describes a process affecting the structure.
Use the process phenotype term to annotate experiments in which the assay can monitor the process as it occurs (e.g. movies, kymographs, a reconstituted system, or even a sufficiently detailed series of still pictures). Otherwise, use the structure or morphology phenotype terms (e.g. when you have only one or a few still pictures).

## Translation vs. protein level
Typically, assays such as western blots do not distinguish between increased translation or decreased degradation. If these cannot be distinguished between then the correct terms to use are increased, decreased, or normal protein level. If the assay is specific enough, then the translation or degradation terms may be used (e.g. "decreased translation" or "increased protein degradation"). In either case, the protein(s) assayed must be specified in extensions.

## Transcription vs. RNA level
Typically, assays such as northern blots do not distinguish between increased transcription or decreased degradation. If these cannot be distinguished between then the correct terms to use are increased, decreased, or normal RNA level. If the assay is specific enough, then the transcription or degradation terms may be used (e.g. a run-on assay can support annotation to "decreased transcription"). In either case, the gene(s) assayed must be specified in extensions.

Septation
Usually, "abnormal septum assembly" (FYPO:0000117), "normal septum assembly" (FYPO:0000673), or one of the more specific "septum assembly" terms will apply. Also consider annotating to a "actomyosin contractile ring contraction" term (abnormal, FYPO:0001364; normal, FYPO:0004097; or a more specific term) in cases where "septation" is used to refer to the coordinated processes of ring contraction and septum formation.