# hDRG circRNA Atlas: summary data (v1.4)

Summary-level circular RNA (circRNA) data from human lumbar dorsal root ganglia (DRG), accompanying
Koch MR, Bon Andrino Campomayor N, Bustillos-Lopez M, Demeter JB, Montoya J, Leyrita QJ, Ehsanian R, Price TJ, de la Peña JBI. Spatial mapping reveals neuron-enriched circular RNAs in the human dorsal root ganglia. bioRxiv, 2026. Browse at https://delapenalab.com/circrna-atlas/.

These files contain **summary statistics only**: no donor identifiers, no per-donor or per-section values and no donor traits.
The RNA sequencing and Xenium data will be deposited in public repositories, with raw sequencing data from human
donors under controlled access. Until accession numbers are issued, the data are available from the corresponding
author on reasonable request.

## Files

| File | Contents |
|---|---|
| `circRNA_catalog.csv` | One row per circRNA in the high-confidence consensus set (30,057): identifiers, coordinates, type, length, detection, abundance, circular fraction, Xenium and validation status, rodent junction match, detection in cultured human DRG neurons |
| `circRNA_expression_summary.csv` | Distribution of batch-corrected abundance (BSJ CPM) across the 35 donors: n, min, quartiles, median, max |
| `circRNA_celltype_xenium.csv` | Xenium in situ expression for the 110 QC-passing circRNA probes by major cell class, and for the 94 circRNAs tested in neurons by transcriptomic subtype, functional class and fibre type, pooled over 10 sections |
| `circRNA_conservation.csv` | Per circRNA: abundance decile, mouse and rat junction match and abundance, host-gene ortholog status, flanking-intron lengths, inverted Alu pairs within 1, 2 and 5 kb, detection and abundance in culture (Supplementary Table 6) |
| `xenium_panel.csv` | The 480-probe Xenium panel and negative controls: target, category, circRNA probe sequence and design scores, total transcripts over the 10 sections, QC result (Supplementary Table 3, without per-section counts) |
| `host_gene_enrichment.csv` | circRNA expression per gene for 23 cellular compartments (GO slim) and the SynGO synapse set, with length-matched and per-kb versions (Supplementary Table 2) |
| `circRNA_validation.csv` | The eight circRNAs validated by RNase R RT-qPCR, RT-PCR and Sanger sequencing, and the two linear controls (GAPDH, SMARCA5): primers, product sizes, Ct values, results and Sanger reads (Supplementary Table 5) |
| `data_dictionary.csv` | Every column: description, units, allowed values |
| `VERSION.txt` | Export date and matching manuscript version |

## Bulk total RNA-seq (35 donors)

- **Samples:** lumbar DRG from 35 organ donors; total RNA, rRNA-depleted, strand-specific libraries (Novogene),
  NovaSeq X Plus, 150-bp paired-end; 45–83 million read pairs per library after filtering (median 57 million);
  three sequencing batches.
- **Genome and annotation:** GRCh38 primary assembly, Ensembl release 116.
- **Processing:** fastp v1.3.6; STAR v2.7.10b (chimeric detection enabled); BWA-MEM v0.7.19 for reads unmapped by
  STAR; gene counts with featureCounts (Subread v2.0.3, reverse-stranded).
- **circRNA detection:** CIRI3 v1.8.0 (per-sample discovery, then quantification of all candidates in every donor),
  CIRCexplorer2 v2.3.8, find_circ v1.2 (bowtie2 v2.5.4).
- **Consensus set:** a circRNA was detected by an algorithm when supported by ≥ 2 back-splice-junction (BSJ) reads in
  ≥ 2 donors. CIRI3 junctions were kept if CIRCexplorer2 or find_circ also detected them in ≥ 25% of the donors in
  which CIRI3 did, or if the identical junction is in circAtlas 3.0 (≥ 2 algorithms, ≥ 50 samples). Junctions were
  removed if on non-primary chromosomes, in the MHC region (chr6:28.51–33.48 Mb), explainable by linear
  transcripts or template switching (junction sequence aligning contiguously to the genome), with both flanks
  multi-mapping, or with an end inside a small structural RNA gene. Result: 30,057 circRNAs.
- **Detection per donor (`n_donors_detected`):** ≥ 2 BSJ reads in that donor (CIRI3 quantification).
- **Normalization:** BSJ counts per million (CPM) using the TMM-normalized library sizes of the gene-level counts
  (edgeR v3.32.1), so circRNA and gene expression share a scale.
- **Batch correction (descriptive values in these files):** per circRNA, log₂ CPM (prior count 2) was modeled as
  batch + sex + age by least squares and only the centered batch component was removed (as limma
  removeBatchEffect), then back-transformed. Statistical tests in the paper used uncorrected counts with batch as a
  covariate.
- **Circular fraction (`circular_fraction_median`):** 2B/(2B + F) per donor from uncorrected counts, median over donors
  with 2B + F ≥ 5. A value of 0 is measured (linear reads but no BSJ reads in most donors), not missing.
- **Spliced length:** defined for exonic circRNAs only; intronic and intergenic circRNAs have `genomic_span` only.

## Xenium in situ (10 donors)

- **Panel:** custom 480-probe Xenium panel (design 876H63): 380 junction-spanning circRNA probes, 81 cell-type and
  subtype marker genes (two of which, PIEZO2 and SCN7A, are also circRNA host genes) and 19 further linear host-gene
  probes. 110 circRNA probes passed QC (total count across the ten sections above 1.5 times the mean total count of the
  negative-control probes).
- **Sections:** 10 lumbar DRG sections from 10 donors on four slides (Xenium Analyzer; instrument software 4.1.0.0,
  analysis software 4.0.2.2; on-board cell segmentation). 570,031 segmented cells.
- **Cell classes:** clustering and annotation used the 81 marker genes only: Harmony integration by section, Leiden
  clustering, classes assigned from marker-set scores. Clusters without a clear class (6% of cells) are excluded.
  The 39,231 neurons were re-clustered (Leiden, resolution 2.0) and assigned to nine transcriptomic subtypes that
  combine 20 of the 22 neuron types of the human DRG reference atlas (Bhuiyan et al. 2025), to functional classes and
  to fibre types. A subcluster was given a subtype only if its best marker score exceeded the second best by 0.3 or
  more; the rest are labeled Ambiguous. Thermoreceptors appear as the C-Thermo subtype.
- **Statistics:** % of cells expressing and mean transcripts per cell per class, pooled over sections; class vs all
  other cells at the same level by Wilcoxon rank-sum test with Benjamini–Hochberg correction. Values are relative
  (one junction probe per circRNA) and are not molecular copy numbers.

## Rodent and culture comparison

Mouse (C57BL/6, 15 libraries) and rat (Sprague-Dawley, 10 libraries) DRG total RNA-seq and primary cultures of human DRG
neurons (GSE300240, 6 samples) were processed with the same pipeline, thresholds and consensus rules. A junction is
shared when both ends match a human junction within 10 nt after liftover. Per-circRNA values in these files use the
full cohorts. The paper's headline numbers use equal sample numbers (10 per species, or 6 tissue donors against the 6
culture samples; 200 random draws) and therefore differ.

## Validation

Eight abundant circRNAs (bulk ranks 1 to 14) were validated: total RNA pooled from five donors was treated with
RNase R or mock-treated, followed by RT-qPCR with divergent primers across the BSJ (n = 3 technical replicate wells),
divergent-primer RT-PCR, and Sanger sequencing of the product across the junction.
All reactions came from one RNA pool, so the values show technical reproducibility and were not tested
statistically. RNase R reduced the linear transcripts GAPDH and SMARCA5 to 0.09 and 0.08 of their mock levels. Seven of the eight
circRNAs remained at 78 to 144% of their mock level and circSMARCA5 at 52%; after treatment every circRNA was 5.7 to
16.0 times enriched relative to GAPDH. Sanger reads matched the predicted junction at all 30 positions for seven
circRNAs. For circSMARCA5 the main RT-PCR product (about 370 bp) was larger than the predicted 105 bp, consistent
with an additional pass around the 269-nt circle during reverse transcription, and its read was short (28
high-quality nt, 27 of 30 junction positions).

## How to cite

Please cite the paper (Koch et al., 2026, "Spatial mapping reveals neuron-enriched circular RNAs in the human dorsal root ganglia"; bioRxiv; the DOI is on https://delapenalab.com/circrna-atlas/#/paper).
