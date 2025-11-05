
## 1. Purpose
Phenotype curation links a **mutant allele** to a **phenotype term** from the *Fission Yeast Phenotype Ontology (FYPO)*.  
Each annotation describes *what phenotype was observed*, *under what conditions*, and *based on what experimental evidence*.

---

## 2. Choosing the Phenotype Term
- Always select the **most specific FYPO term** that fits the experimental observation (the lowest valid “leaf” term in the ontology).  
- Only create a **“normal” phenotype** annotation if the paper explicitly reports that the mutant was tested and found *indistinguishable from wild type* in that assay.  
- Do **not** annotate every normal phenotype — only those mentioned or relevant to the experiment.

---

## 3. Required Metadata for Each Phenotype Annotation

Each phenotype annotation must include the following metadata fields:

### a. Conditions
Describe the **experimental setup** that is independent of the strain or allele itself.  
**Examples:**
- Growth medium (e.g. YES, EMM)
- Temperature (e.g. 25°C, 37°C)
- Chemical treatments (e.g. HU, caffeine)
- Environment (agar plate, liquid culture)

### b. Evidence Type
Specify the **experimental method** used to observe the phenotype, between these:
- Cell growth assay
- Chromatin immunoprecipitation experiment
- Chromatography evidence
- Co-immunoprecipitation experiment
- Competitive growth assay evidence
- Electrophoretic mobility shift assay data
- Enzyme assay data
- Epitope-tagged protein immunolocalization experim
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
  

### c. Extensions (Optional but Recommended)
Use extensions to add **quantitative or contextual qualifiers** to the phenotype.

| Extension | Description | Example values |
|------------|--------------|----------------|
| `Penetrance(value)` | Fraction of cells showing the phenotype | `Penetrance(80%)`, `Penetrance(high)` |
| `Severity(value)` | Strength of the phenotype | `Severity(low)` |
| `Assayed_using(gene)` | The gene or gene product tested | `Assayed_using(cdc25)` |

> **Note:** For interaction phenotypes (e.g. protein–protein or RNA–protein interactions), include **two** `assayed_using()` extensions — one for each partner.

### d. Comment
Add any text or figure number from the publication that was used to make the annotation, such as:

---

## 4. Choosing Between Similar Phenotype Terms

To avoid confusion between closely related terms, follow these rules:

| Case | Use this term | Avoid this term |
|------|----------------|----------------|
| Growth of a cell population (colony or culture) | *abnormal cell population growth* | *abnormal cell growth* |
| Growth of an individual cell (size increase) | *abnormal cell growth* | *abnormal cell population growth* |
| Observation based on static morphology (e.g. microscopy image) | *abnormal morphology of X* | *abnormal process of X* |
| Observation based on a dynamic process (e.g. live imaging of cytokinesis) | *abnormal process of X* | *abnormal morphology of X* |
| Protein abundance measured (e.g. western blot) but cause unknown | *abnormal protein level* | *abnormal translation* or *abnormal degradation* |
| RNA abundance measured but cause unknown | *abnormal RNA level* | *abnormal transcription* or *abnormal RNA decay* |

---

## 5. Scale of the Phenotype
FYPO terms describe phenotypes at different biological scales:
- **Single-cell or structure level** (e.g. “elongated cell”, “abnormal microtubule morphology”)  
- **Population level** (e.g. “flocculating cells”)  
- **Viability** can appear at either scale — note which applies.

---

## 6. Summary Checklist for AI Curation
For each allele–phenotype pair:

1. ✅ Identify the most specific FYPO term describing the observation.  
2. ✅ Add metadata: conditions, evidence, extensions (if any), and comment.  
3. ✅ Confirm that evidence supports the phenotype experimentally.  
4. ✅ Ensure the correct biological scale (single cell vs population).  
5. ✅ Apply the appropriate distinction (structure vs process, protein vs translation, etc.).  

---

## 7. Example

**Observation:**  
Cells lacking *cdc25* are elongated when grown in EMM at 30°C and show delayed mitosis under microscopy.

**Annotation:**
- **Phenotype term:** `elongated cell morphology`  
- **Conditions:** EMM medium, 30°C  
- **Evidence:** microscopy  
- **Extensions:** `Severity(high)`  
- **Comment:** Fig. 2A, elongated morphology visible

---
