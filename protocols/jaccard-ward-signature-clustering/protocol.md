---
name: jaccard-ward-signature-clustering
description: Calculate Jaccard similarity between microbial signatures at one taxonomic rank, then cluster them by Ward linkage on one minus that similarity.
version: 1.0.2
authors:
  - name: Otto Infield-Harm
    orcid: 0009-0009-8629-6124
date: 2026-12-20
status: draft

license: CC-BY-4.0
type: composite

protocol_citation: "10.5281/zenodo.22731694"

artifact_doi: ~
collection_doi: "10.5281/zenodo.22731694"

database_urls: []

protocols_used:
  - name: jaccard-signature-similarity
    repository: waldronlab/agent-protocols
    version: 1.0.0
  - name: ward-linkage-signature-matrix-clustering
    repository: waldronlab/agent-protocols
    version: 1.1.1
key_packages: []
category: "Statistical Analysis"
tags: [jaccard, similarity, signatures, clustering, hierarchical-clustering, composite]
---

# Jaccard Similarity and Ward Clustering of Microbial Signatures

This composite runs `jaccard-signature-similarity` and passes its matrix to
`ward-linkage-signature-matrix-clustering`. It produces the similarity matrix
and the Ward hierarchy of the signatures. It fixes the hand-off between the
two; each step's method is specified by its own protocol and not restated
here.

## Materials

- **Input signatures:** the signature table and pinned taxonomy mapping that
  `jaccard-signature-similarity` requires, under the conditions it states.
- **Parameters:**
  - `taxonomic_rank` and `minimum_signature_length`, passed to
    `jaccard-signature-similarity` unchanged, with its defaults of `genus` and
    `2`.
  - `direction_pairing` must be all pairs and `same_study_pairs` must include
    same-study pairs, their defaults. Ward clustering requires every entry of
    the matrix, and either restriction leaves entries missing. A request for
    a restriction stops execution: say the restriction is incompatible with
    clustering, which needs a complete matrix.
  - `tie_rule`: the default of `ward-linkage-signature-matrix-clustering`, the
    only rule it defines.

## Steps

### Step 1: Calculate the similarity matrix

Execute `jaccard-signature-similarity` with the signatures, the taxonomy
mapping, `taxonomic_rank`, and `minimum_signature_length`, with all pairs
compared. Keep its matrix, its signature ordering, the distinct-taxon count
of every input signature, and the numbers of retained and removed signatures.

### Step 2: Stop if fewer than two signatures remain

Ward clustering needs at least two signatures. If Step 1 retained fewer than
two, stop and report that fewer than two signatures remain after
harmonization and the minimum-length rule. Do not report a hierarchy.

### Step 3: Cluster the matrix

Execute `ward-linkage-signature-matrix-clustering` on the matrix from Step 1,
with rows and columns in the ordering Step 1 recorded, so that its tie rule
uses that ordering. Pass study, direction, and distinct-taxon count from Step
1 as annotations, joined by signature identifier, and condition and body site
when the input has them.

### Step 4: Record the outputs

Record the outputs of both protocols: the similarity matrix, the
distinct-taxon count of every input signature, the numbers of retained and
removed signatures, the Ward merge heights in merge order, the cophenetic
distance between every pair of retained signatures, and whether a tie
occurred. Record the name and version of each protocol executed.

## Notes

A protocol that composes these two steps alongside others, such as the
systematic review composite proposed in issue #10, pins both directly rather
than pinning this composite, because a composite composes atomic protocols
only.

## History & Reviews
<!-- Newest versions at the top -->

### Version 1.0.2 (2026-12-20)

#### Changes
- Pin `ward-linkage-signature-matrix-clustering` 1.1.1, which reports merge heights only as distances.

#### Reviews
*No reviews yet.*

### Version 1.0.1 (2026-12-08)

#### Changes
- Set `protocol_citation` to the collection DOI: a first definition. No publication describes this composite as written here.

#### Reviews
*No reviews yet.*

### Version 1.0.0 (2026-12-06)

#### Changes
- Initial protocol creation.

#### Reviews
*No reviews yet.*
