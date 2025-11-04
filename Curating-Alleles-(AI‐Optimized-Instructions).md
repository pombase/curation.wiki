This section defines how to represent and describe alleles (gene variants) in PomBase annotations.
It includes naming rules, variant classification, and examples to guide automated or semi-automated curation.

## 1. General Principles
- Every allele must:
  - Start with the gene name (e.g. ase1).
  - Clearly describe the type of change (deletion, substitution, etc.).
  - Follow standardized syntax rules for separators and symbols.
- Alleles describe genetic variants of a gene, not expression states or phenotypes.
- Only use wild-type alleles (gene+) when the experimental construct alters expression of the wild-type sequence (e.g. overexpression or ectopic expression).

## 2. Allele naming rules
Rule | Description | Example
-- | -- | --
Start with the gene name | Always begin with the PomBase-approved gene symbol. | sty1, ase1, pom1
Use a hyphen (-) to separate the gene name from the variant ID | Used for most allele types. | sty1-1, ase1-P114A
Use delta (Δ) for complete deletions | Indicates total gene removal. | ase1Δ
Use parentheses ( ) for regions or intervals | Used to indicate amino acid or nucleotide intervals. | ase1(1–35)
Allow nonstandard prefixes only for fusion constructs | Fusion proteins may begin with a construct name. | GFP-ase1

## 3. Variant Types
Each allele must be classified into one of the variant types listed below.
Include clear sequence or positional information whenever possible.

Variant Type | Syntax Example | Description and AI Parsing Rules
-- | -- | --
Wild Type | ase1+ | Represents the unmodified gene sequence. Only use when expression is altered (e.g., overexpression).
Complete Deletion | ase1Δ | The entire coding region is deleted. Equivalent to a null allele.
Disruption / Insertional Inactivation | pom1::ura4 | A marker (e.g. ura4) or cassette is inserted into the gene. Use double colon :: to indicate insertion.
Partial Deletion | ase1(1–35) or ase1Δ(114–120) | A specific region is deleted. Use ranges for amino acid or nucleotide intervals.
Truncation | ase1-P500* | Use an asterisk (*) to indicate a premature stop codon at the given residue or base.
Residue Insertion | ase1-P114PVPAL | Indicates residues inserted after a specific position. The position and inserted residues should be explicit.
Substitution / Point Mutation | ase1-P114A or ase1-P114A,Q117A | Indicates residue(s) changed to another. Multiple substitutions are comma-separated. Format: [gene]-[originalResidue][position][newResidue].
Unknown / Uncharacterized Variant | ase1-35 | Use when the molecular change is known to exist but its nature (e.g., substitution vs. deletion) is unclear.
Fusion / Chimera | cnp1-tailswap | For alleles where sequences from different genes or constructs are fused or swapped. Name should describe the construct (e.g., “tailswap”, “GFP-tag”, “chimera”).

</div></div>

</div></div>