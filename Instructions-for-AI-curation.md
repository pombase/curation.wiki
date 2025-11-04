# General phenotype tips
## Phenotype vs. GO annotations
GO annotations should always reflect a gene's direct involvement in, or regulatory role in, processes or functions. In contrast, phenotype annotations indicate that a mutation causes a change in a process, but may reflect indirect effects.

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