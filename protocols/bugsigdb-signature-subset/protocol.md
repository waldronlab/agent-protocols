---
name: bugsigdb-signature-subset
description: Assemble and quality-control a reproducible subset of BugSigDB microbial signatures using metadata selection, exact taxonomic rank, abundance direction, and redundancy handling.
version: "1.0.0"
authors:
  - name: Milan R Akbari
    orcid: "0009-0009-4300-7353"
date: 2026-12-02
status: draft
license: CC-BY-4.0
type: atomic
protocol_citation: "10.5281/zenodo.22731694"
collection_doi: "10.5281/zenodo.22731694"
upstream_repositories:
  - "https://github.com/waldronlab/bugSigSimple"
  - "https://github.com/waldronlab/bugsigdbr"
database_urls:
  - "https://doi.org/10.5281/zenodo.5606165"
  - "https://doi.org/10.5281/zenodo.19740649"
protocols_used: []
key_packages: [bugsigdbr]
category: "Curation & Data Preparation"
tags: [bugsigdb, microbiome, microbial-signatures, filtering, quality-control, taxonomy, reproducibility]
---

# Assemble and QC a BugSigDB signature subset for a condition

Assemble a reproducible set of curated microbial signatures from a fixed BugSigDB release using explicit study or metadata selection criteria. Restrict the signatures to one exact taxonomic rank and the requested abundance direction, apply the specified redundancy policy, and record the effects of each operation.

## Materials

- **Source data:** An unmodified `full_dump.csv` from a fixed BugSigDB release, with its version and version-specific DOI. The schema below is verified for [v1.4.0](https://doi.org/10.5281/zenodo.24379934). Other stable releases may be used only if they satisfy the same schema and encoding requirements. Mutable development exports are not acceptable. Stable releases are available in the [legacy collection](https://doi.org/10.5281/zenodo.5606165) and [current collection](https://doi.org/10.5281/zenodo.19740649).
- **Required schema:** The CSV must have an initial export-information line followed by a header and standard quoted CSV records. Required columns are `BSDB ID`, `Study`, `Experiment`, `Signature page name`, `PMID`, `Condition`, `Body site`, `Study design`, `Sequencing type`, `Group 0 sample size`, `Group 1 sample size`, `Curator`, `Curated date`, `Abundance in Group 1`, `MetaPhlAn taxon names`, and `NCBI Taxonomy IDs`. Study and experiment identifiers must be nonmissing. Nonmissing PMID and study-design values must be consistent within studies; condition, body site, sequencing type and group sizes must be consistent within experiments (including missingness for active filters). Curator and curation date are signature-level annotations and need not agree within an experiment. Missing values are empty strings or the literal `NA` after trimming whitespace. Reject incompatible schemas before execution.
- **Selection parameters:** All eight criteria below default to no restriction. Supplied lists must be nonempty and contain nonblank values. Identifier lists must declare whether they contain PMIDs or BugSigDB study IDs. The sample-size threshold must be a positive integer. Date boundaries must be valid calendar dates in YYYY-MM-DD format, with start no later than end.

  | Criterion | Input |
  |---|---|
  | Study list | PMIDs or BugSigDB study IDs |
  | Condition | Include and/or exclude lists of curated labels |
  | Body site | Include and/or exclude lists of curated labels |
  | Minimum sample size | Minimum count in each experimental group |
  | Experimental design | Include list of curated design labels |
  | Sequencing type | Include list of curated sequencing labels |
  | Curator | Include list of curator names |
  | Curation date | Inclusive start and/or end date |

- **Taxonomic rank:** Required, no default. Exactly one rank must be supplied: kingdom, phylum, class, order, family, genus, species or strain, supported by the release's curated rank convention. Mixed or cumulative extraction is not permitted.
- **Abundance direction:** Increased, decreased or both; defaults to both. The value must be one of these choices.
- **Redundancy policy:** Retain all or remove similar signatures; defaults to retain all. When removal is enabled, a Jaccard threshold must be supplied as a decimal number greater than zero and at most one. No threshold is used otherwise.
- **Reference implementations:** [bugSigSimple](https://github.com/waldronlab/bugSigSimple) and [bugsigdbr](https://github.com/waldronlab/bugsigdbr). No particular programming language or package is required. Record software versions if used.

## Steps

### Step 1: Import the pinned release

Skip the initial export-information line and parse the remaining CSV with quoted fields respected. Preserve identifiers as strings and trim surrounding whitespace. Record the version-specific DOI, release version, filename, SHA-256 checksum of the input file, column names and encoding rules, protocol version and all execution parameters, including defaults.

Identify studies by `Study`, experiments by (`Study`, `Experiment`), and signatures by (`Study`, `Experiment`, `Signature page name`). Preserve `BSDB ID` as the source record identifier. Collapse identical records; stop with an error if conflicting records have the same signature key. Records with no signature identifier may represent experiments without signatures; count their studies and experiments but not a signature. Record initial distinct counts before filtering and after identical-record collapse.

### Step 2: Establish the selection and audit rules

Apply enabled criteria in Steps 3–10 conjunctively. Within each inclusion list, a match to any value is sufficient. An exclusion match overrides an inclusion match. Omitted criteria impose no restriction. Match categorical labels exactly, case-sensitively, after trimming leading and trailing whitespace. For documented multivalue fields, match individual decoded labels; do not split arbitrary punctuation, expand synonyms, or infer ontology relationships.

When a criterion is active, exclude records with unknown or unusable values for that criterion, including exclusion-only criteria. Log the reason. Check each supplied list value against the original imported field and warn if absent. Warn if an active criterion yields no surviving records. An exclusion list with no matching values also warrants a warning but need not terminate execution.

After each filtering operation, record distinct surviving study, experiment and signature counts and the number of signatures removed. Mark skipped filters with unchanged counts. If a filter leaves no records, or no signatures remain after Step 11 or any later step, stop with an error and preserve the available diagnostic records.

### Step 3: Select studies

If enabled, retain all records whose `PMID` or `Study` value, according to the declared identifier type, matches any supplied identifier (for example, a Study value includes its literal Study prefix). Do not interchange the two identifier systems.

### Step 4: Select conditions

Apply the include and exclude lists to the curated `Condition` field. Split multiple condition labels only at commas that are not immediately followed by a space. Preserve commas followed by a space within individual condition labels (e.g., `Genital neoplasm, female`). Trim leading and trailing whitespace from each resulting label after splitting. If an inclusion list is supplied, require at least one matching label. Reject records containing any excluded label. Do not substitute experimental group names for curated conditions.

### Step 5: Select body sites

Apply the same inclusion and exclusion logic to the curated `Body site` field. Split multiple body site labels only at commas that are not immediately followed by a space. Preserve commas followed by a space within individual body site labels. Trim leading and trailing whitespace from each resulting label after splitting. Do not infer body sites from study titles or other fields.

### Step 6: Select experimental designs

If enabled, retain studies whose `Study design` contains any requested design label. Split multiple study design labels only at commas that are not immediately followed by a space. Preserve commas followed by a space within individual design labels (e.g., `cross-sectional observational, not case-control`). Trim leading and trailing whitespace from each resulting label after splitting. Apply selection to all records of eligible studies.

### Step 7: Select sequencing types

If enabled, retain experiments whose complete `Sequencing type` value matches any requested label. Do not infer equivalence between distinct sequencing annotations.

### Step 8: Apply the minimum sample-size restriction

For each experiment, examine Group 0 sample size and Group 1 sample size. If the filter is enabled, retain the experiment only if both are valid nonnegative integer counts and both meet or exceed the threshold. Exclude all records from experiments with unknown, invalid or insufficient counts. Do not use total study size or the sum of group sizes as a substitute.

### Step 9: Select curators

If enabled, retain records whose complete `Curator` annotation matches at least one supplied name using the categorical matching rules in Step 2. Apply this filter to individual signature records, not whole experiments. Do not infer curator identity from authorship or partial names.

### Step 10: Select curation dates

If enabled, parse `Curated date` as day, full English month name, and four-digit year (for example, 6 August 2021). Apply this filter to individual signature records. Retain dates on or after the supplied start and on or before the supplied end, applying only supplied boundaries. Exclude unparseable or missing dates; do not substitute publication or export dates.

### Step 11: Remove empty and unusable signatures

Remove records with missing `Signature page name`; these represent experiments without signatures. Split `MetaPhlAn taxon names` at commas and `NCBI Taxonomy IDs` at semicolons, preserving empty positions. If either complete field is missing, exclude the signature. Require equal member counts and pair members by position. Remove positions where both members are missing; if only one is missing, exclude the signature and warn. Split each paired lineage at vertical bars, trim components and require equal component counts; exclude the signature and warn if correspondence is ambiguous. Discard paired taxa with empty terminal names or terminal NCBI IDs that are not positive integers, logging the reason. Remove signatures with no usable paired taxa.

### Step 12: Extract the exact taxonomic rank

For each paired annotation, determine its terminal rank from the curated name lineage using the release's rank convention. Match terminal prefixes `k__`, `p__`, `c__`, `o__`, `f__`, `g__`, `s__`, `t__` for kingdom, phylum, class, order, family, genus, species and strain, respectively. Domain is not an eligible rank. Retain only annotations whose terminal rank equals the requested rank. Do not promote more specific taxa to ancestors or include taxa at other ranks.

Represent each retained taxon by its terminal NCBI Taxonomy ID from the corresponding ID lineage. Do not remap IDs with a changing external taxonomy. Collapse repeated identifiers within each signature. Record the number of taxa removed as well as the surviving entity counts.

### Step 13: Remove signatures empty after rank restriction

Discard signatures with zero retained taxa. Record their keys and the updated counts.

### Step 14: Select abundance direction

Use Abundance in Group 1 relative to Group 0. Retain signatures annotated as increased for increased selection, decreased for decreased selection, and either for both. Exclude missing or unsupported direction values and log the reason. Preserve the original comparison and keep opposite directions as separate signatures; do not assume Group 1 is diseased.

### Step 15: Resolve near-duplicate signatures

If the policy is retain all, skip this operation. Otherwise, group signatures by BugSigDB study identifier and abundance direction. For two nonempty sets A and B calculate Jaccard similarity as the size of their intersection divided by the size of their union.

Within each group, order signatures by decreasing number of unique taxa, resolving ties by ascending complete signature key. Compare key components as strings in Unicode code-point order, study first, experiment second, signature third. Retain the first signature. For each subsequent candidate, compare it against all previously retained signatures in that group. Remove it if any similarity meets or exceeds the threshold; otherwise retain it. Compare the fractions to the supplied decimal threshold without rounding. Associate each removed candidate with the retained signature of highest similarity, breaking ties by ascending complete key. Record both keys, intersection size, union size, similarity and threshold. Do not compare across studies or opposite directions for removal.

### Step 16: Return the filtered signatures and execution records

Return the following structured outputs, independent of file format:

- **Filtered signature sets:** one record per retained signature with study, experiment and signature IDs, PMID where available, source BSDB ID, original abundance direction, requested rank, unique terminal NCBI IDs and signature size. Sort records by complete key as defined in Step 15, and taxon IDs numerically.
- **Filtering audit:** initial counts and one row after each filtering operation with step, operation, status (applied, skipped, failed or not reached), distinct study count, distinct study–experiment count, distinct signature-key count and signatures removed relative to the preceding operation. Counts for operations not reached are unavailable, not zero. Count no-signature experiment records as experiments but not signatures. Record taxon removal separately from signature removal.
- **Provenance:** protocol name and version, execution date, exact dataset DOI and version, filename, checksum, column names and encoding rules, all parameters and defaults, taxonomic convention, identifier system and any software versions used.
- **Warning and exclusion log:** step, severity, criterion where applicable, affected identifiers or requested values, reason and action. Preserve diagnostics if execution fails after starting.
- **Redundancy log:** removed and retained complete keys, study, direction, intersection and union sizes, similarity and threshold for each redundancy removal. Distinguish skipped removal from an applied operation with no removals.

Verify that all returned signatures are nonempty, have unique IDs at the requested exact rank and satisfy every active criterion. When redundancy removal is enabled, verify that no pair of retained signatures within the same study and direction meets or exceeds the threshold. Reconcile final distinct counts with the output. Report successful completion or failure; do not present partial results as a successful subset.

## Notes

Different releases may yield different subsets. Exact-label matching does not include synonyms or related anatomical sites automatically. Excluding unknown metadata can reduce coverage. Per-group sample-size restriction does not establish statistical power. Exact-rank restriction can remove otherwise relevant evidence. Abundance direction depends on the original comparison.

The Jaccard-based greedy retention rule is a proposed redundancy policy, not evidence that similar signatures arise from equivalent experiments. Different thresholds can change the representation of evidence. This operation belongs to the subset preparation procedure and does not constitute a separate inferential analysis.

The procedure is limited to subset assembly and quality control. Statistical testing, enrichment, effect-size estimation, biological interpretation and plotting are outside scope.

Supporting references:

- Geistlinger et al. (2024). BugSigDB captures patterns of differential abundance across a broad range of host-associated microbial signatures. Nature Biotechnology, 42, 790–802. https://doi.org/10.1038/s41587-023-01872-y
- bugSigSimple source and vignettes: https://github.com/waldronlab/bugSigSimple
- bugsigdbr signature extraction: https://waldronlab.io/bugsigdbr/reference/getSignatures.html
- bugsigdbr import: https://waldronlab.io/bugsigdbr/reference/importBugSigDB.html
- Stable BugSigDB exports: https://doi.org/10.5281/zenodo.5606165 and https://doi.org/10.5281/zenodo.19740649

Draft limitations: the schema was inspected on v1.4.0; other releases have not been tested. Rank prefixes represent the curated encoding, not independently verified biological ranks (some subfamily annotations may use the species prefix). The first-definition citation and redundancy policy require maintainer review. Core filtering and genus-level redundancy tests were performed using a temporary reference implementation; complete audit and warning outputs, all ranks, official validation and expert benchmark review remain unverified.

## History & Reviews
<!-- Newest versions at the top -->

### Version 1.0.0 (2026-12-02)

#### Changes
- Initial protocol creation: metadata selection, exact-rank and direction filtering, empty-signature and redundancy handling, and reproducible execution records.

#### Reviews
*No reviews yet.*
