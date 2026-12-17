---
name: "taxon-direction-binomial-test"
description: "Count, for each taxon in a set of curated differential-abundance signatures, how many independent reports found it increased versus decreased in cases, and test whether the two directions are equally likely with a two-sided exact binomial test."
version: "1.0.0"
authors:
  - name: "Kirk Persaud"
date: "2026-12-16"
status: draft
type: "atomic"

license: "CC-BY-4.0"
collection_doi: "10.5281/zenodo.22731694"
protocol_citation: "10.5281/zenodo.22731694"
method_origin_citation: "10.1098/rstl.1710.0011"
upstream_repositories:
  - "https://github.com/waldronlab/bugSigSimple"
database_urls:
  - "https://bugsigdb.org"
protocols_used: []
key_packages: [bugsigdbr, bugSigSimple]
category: "Statistical Analysis"
tags: [bugsigdb, binomial-test, differential-abundance, direction, frequency]
---

# Taxon Frequency Table with a Binomial Test of Reported Direction

This protocol takes a set of curated differential-abundance signatures that all compare cases with
controls for the same condition, and produces one row per taxon: how many independent reports found
the taxon increased in cases, how many found it decreased, and, where enough reports exist, a
two-sided exact binomial test of the null hypothesis that a report is equally likely to point in
either direction. It answers "is the published evidence for this taxon directionally consistent?",
not "is this taxon reported more often than expected by chance?".

## Materials

- **Input data:**
  - `signatures` — a table of curated signatures, one row per signature, for example the output of
    `bugsigdbr::importBugSigDB()` after filtering. Each row must carry: a study identifier (PMID,
    DOI or equivalent) that is identical for every signature from the same publication; an
    experiment identifier unique within its study; a direction, which must be exactly `increased` or
    `decreased` (the BugSigDB field `Abundance in Group 1`); and the list of taxa in the signature,
    each identified by an NCBI Taxonomy ID or, where none exists, by the name as curated.
  - Every signature must compare the same orientation of groups: Group 1 must be the case or
    condition group and Group 0 the control or reference group. A signature in which Group 1 is the
    control group must have its direction reversed before input, and the reversal must be recorded;
    a signature whose groups cannot be assigned to case and control must be excluded before input.
  - The signatures should all address one condition and one body site. Pooling conditions or body
    sites changes what "increased in cases" means; if the input mixes them, warn and record which
    were pooled.
  - The input should contain signatures from at least 6 distinct independent units (see `unit`);
    with fewer, no taxon can reach significance and the output will contain counts only. Warn if so.
- **Parameters:**
  - `unit` — the unit of independent observation: `study`, `experiment` or `signature`. Default
    `study`. It must be chosen and recorded before any counts are inspected. `experiment` must only
    be used when each experiment within a study analyses a different set of participants (for
    example, separate cohorts reported in one paper), and that justification must be recorded.
    `signature` should only be used to reproduce an earlier analysis that counted signatures; if it
    is used, warn that the results are not independence-adjusted and label them as such.
  - `min_reports` — the minimum number of independent reports (`n`, below) a taxon must have before
    a p-value is computed. Default `10`; must be an integer ≥ 6.
  - `adjustment` — the multiple-testing adjustment across tested taxa: `BH` (Benjamini–Hochberg
    false discovery rate) or `none`. Default `BH`. `none` must only be used when a single taxon was
    named as the hypothesis before the data were assembled, and that taxon must be recorded.
  - `alpha` — the significance level applied to adjusted p-values. Default `0.05`; must be between
    0 and 1.
- **Software & Repositories:**
  - Any implementation of the exact binomial test, for example `binom.test()` in base R or
    `scipy.stats.binomtest()` in Python ≥ 1.7.
  - `bugSigSimple` (https://github.com/waldronlab/bugSigSimple) — optional; `createTaxonTable()`
    counts signatures per taxon (see Notes).
- **Databases & Reference Data:**
  - BugSigDB (https://bugsigdb.org), when the signatures come from it; record the export date or
    release used.

## Steps

### Step 1: Fix the unit of independent observation and the thresholds

Record `unit`, `min_reports`, `adjustment` and `alpha` before counting anything.

Report this power statement in the output, before any results:

- With 5 or fewer reports, no p-value can fall below 0.05 (smallest attainable: `2 × 0.5^5 = 0.0625`).
- With 6, it first can, and only if all agree (`2 × 0.5^6 = 0.031`).
- With 10, one discordant report still gives p = 0.021; 10 is the working minimum.

### Step 2: Prepare one taxon list per signature

For every signature, take its list of taxa and remove duplicate entries of the same taxon within that
signature. Identify a taxon by its NCBI Taxonomy ID; where the ID is stored as a lineage (as in
BugSigDB's `NCBI Taxonomy IDs` field), use the last ID in the lineage. Two entries with different
names but the same ID (for example a synonym and its current name) are the same taxon. A taxon with no NCBI ID is
identified by its curated name, exactly as written, and is never merged with a taxon that has an ID.

Count each taxon at the taxonomic level at which it was reported. Do not propagate reports up or
down the taxonomy: a report of a species is not a report of its genus, and a report of a genus is
not a report of any species in it. A species and its genus therefore appear as separate rows, and
each row's counts include only reports made at that exact taxon. Record the taxonomic rank of each
taxon.

### Step 3: Collapse reports to the chosen unit

For each taxon and each unit (study, experiment or signature, per `unit`), find the directions of all
signatures in that unit that contain the taxon.

- If every such signature has direction `increased`, the unit contributes one `increased` report.
- If every such signature has direction `decreased`, the unit contributes one `decreased` report.
- If the unit contains the taxon in both directions, the unit is **conflicting** for that taxon. It
  contributes to neither count and is tallied separately as `n_conflicting`.

When `unit = signature`, no unit can be conflicting.

### Step 4: Tabulate counts

For each taxon, record:

- `n_increased` — units contributing an `increased` report;
- `n_decreased` — units contributing a `decreased` report;
- `n` = `n_increased + n_decreased` — the number of trials for the binomial test;
- `n_conflicting` — units excluded under Step 3;
- the taxon's identifier, name and rank.

A taxon with `n = 0` (it appears only in conflicting units) is listed with its counts and no test.
Taxa that appear in no signature are not listed; this protocol does not report zero-count rows for
taxa absent from the input.

### Step 5: Test taxa that meet the minimum

For each taxon with `n ≥ min_reports`, apply a two-sided exact binomial test of `n_increased`
successes in `n` trials with success probability 0.5, for example
`binom.test(n_increased, n, p = 0.5)$p.value` in R. A tie (`n_increased = n_decreased`) gives p = 1.

For each taxon with `n < min_reports`, do not compute a p-value. Report its counts with the p-value
field set to "not tested (n below min_reports)".

### Step 6: Adjust for multiple testing across taxa

With `adjustment = BH`, apply the Benjamini–Hochberg procedure to the p-values from Step 5. The
family is exactly the set of taxa tested in Step 5: taxa below `min_reports` are not tested and are
not part of the family. Taxa at different ranks are included in the same family. Record the family
size. A taxon is reported as directionally consistent when its adjusted p-value is below `alpha`, and
its direction is `increased` if `n_increased > n_decreased`, otherwise `decreased`.

With `adjustment = none`, report unadjusted p-values for the single prespecified taxon only.

### Step 7: Report

The output is the taxon table from Steps 4–6, one row per taxon, with columns: taxon identifier,
name, rank, `n_increased`, `n_decreased`, `n`, `n_conflicting`, p-value (or "not tested"), adjusted
p-value, and the consistent direction where significant. Sort by `n` descending, then by adjusted
p-value.

Report alongside the table: the power statement from Step 1; `unit`, `min_reports`, `adjustment`,
`alpha` and the family size; the number of signatures, experiments and studies in the input; any
signatures whose direction was reversed or that were excluded before input and why; the conditions
and body sites pooled; and the BugSigDB export date or release.

## Notes

**Why the study is the default unit.** The binomial test treats each report as an independent trial.
Signatures from one study share participants, sequencing and authors, so counting them separately
would let one study vote several times. For the same reason, a unit reporting a taxon in both
directions is set aside rather than voting twice.

**Why under-powered taxa get no p-value.** Below the minimum, the test can only return a
non-significant p-value, which readers take as evidence of no direction. Counts alone avoid that
misreading.

**What a significant result means.** A small p-value says the published reports for a taxon point
in one direction more consistently than a fair coin would. It does not say the taxon is more often
reported than other taxa, that its effect is large, or that the underlying studies are free of
shared bias; publication bias and shared methods can produce consistent directions. Whether a taxon
is reported more often than expected is a different question, answered by the Monte Carlo
recurrence null, which is a separate protocol.

**Relation to `bugSigSimple::createTaxonTable()`.** That function counts signatures, tests only the
top `n` most frequent taxa, and reports unadjusted p-values with no minimum number of reports.
`unit = signature` reproduces its counts, not its p-values.

**Citations.** The method is the sign test, a binomial test with success probability 0.5 on the
directions of paired observations, first published by Arbuthnott (1710), who tested whether male christenings
exceeded female christenings in 82 consecutive years of London records more often than chance
would allow. That paper is `method_origin_citation`. No publication describes the procedure as
written here — the choice of independence unit, the handling of conflicting units, the
reported-level counting rule and the minimum-report thresholds — so `protocol_citation` names this
collection, as a first definition.

**Out of scope.** This protocol does not retrieve or filter signatures from BugSigDB, curate or
reorient signatures, resolve taxonomic synonyms beyond matching NCBI IDs, build a study
characteristics table, perform the Monte Carlo recurrence test, propagate reports across taxonomic
ranks, or plot results.

## History & Reviews
<!-- Newest versions at the top -->

### Version 1.0.0 (2026-12-16)

#### Changes
- Initial protocol creation, from issue #6.

#### Reviews
*No reviews yet.*
