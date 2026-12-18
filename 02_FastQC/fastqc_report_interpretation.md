# FastQC Report Interpretation Guide

## 1. Introduction

FastQC is a quality control tool used to assess raw high-throughput sequencing data.

It generates graphical reports that help identify potential problems in sequencing reads before downstream bioinformatics analysis.

Quality assessment is an important step because sequencing errors, contamination, and unusual sequence composition may affect subsequent analyses.

## 2. Understanding FastQC Status Indicators

FastQC assigns one of three status indicators to each quality control module:

- **PASS (Green):** The results fall within the expected range for that module.
- **WARN (Orange):** The results show potential concerns that may require further investigation.
- **FAIL (Red):** The results deviate substantially from the expected range.

**Important:** A warning or failure does not automatically mean that the sequencing data are unusable. Results should always be interpreted in the context of the experiment.

## 3. Understanding the FastQC Modules

### 3.1 Per Base Sequence Quality

This module evaluates the quality scores of bases at each position across all sequencing reads.

- The x-axis represents the position along the read.
- The y-axis represents the Phred quality score.
- Higher quality scores indicate greater confidence in the base calls.

**What to look for:**

- Consistently high quality across read positions.
- Declining quality toward the ends of reads.
- Positions with unusually low quality scores.

### 3.2 Per Sequence Quality Scores

This module shows the distribution of average quality scores across individual reads.

**What to look for:**

- A distribution concentrated at higher quality scores.
- A substantial proportion of reads with low average quality.

### 3.3 Per Base Sequence Content

This module displays the proportion of each nucleotide (A, T, G, and C) at every position along the reads.

**What to look for:**

- Unexpected differences in nucleotide proportions.
- Strong variations between nucleotide frequencies across read positions.

Some deviations may be associated with library preparation methods or biological characteristics of the sequencing data.

### 3.4 Per Sequence GC Content

This module examines the distribution of GC content across individual sequencing reads.

**What to look for:**

- A distribution that is broadly consistent with the expected GC content of the sample.
- Unexpected peaks or unusual distribution patterns.

Unusual GC distributions may indicate contamination, mixed populations, or other sequencing-related effects.

### 3.5 Per Base N Content

This module measures the proportion of bases that could not be confidently identified (reported as N) at each position.

**What to look for:**

- Low proportions of undetermined bases.
- Positions showing increased N content.

High N content may indicate difficulties in base calling.

### 3.6 Sequence Length Distribution

This module displays the distribution of sequencing read lengths.

**What to look for:**

- Whether read lengths match the expected sequencing output.
- Unexpected variations in read length.

### 3.7 Sequence Duplication Levels

This module estimates the level of duplicated sequences within the dataset.

High duplication levels may be associated with:

- PCR amplification.
- High sequencing coverage.
- Low library complexity.

Duplication levels should be interpreted according to the sequencing experiment and its biological objectives.

### 3.8 Overrepresented Sequences

This module identifies sequences that occur more frequently than expected.

Potential explanations include:

- Adapter contamination.
- Contamination from other sources.
- Highly abundant biological sequences.

Further investigation may be necessary to determine the origin of these sequences.

### 3.9 Adapter Content

This module evaluates the presence of adapter sequences within sequencing reads.

Adapter contamination may occur when sequencing extends beyond the biological insert into the adapter sequence.

**What to look for:**

- The presence of adapter sequences.
- Increasing adapter content toward the ends of reads.

Adapter contamination may indicate a need for adapter trimming before downstream analysis.

## 4. Understanding Phred Quality Scores

Phred quality scores describe the probability that a base has been incorrectly identified during sequencing.

The relationship is:

Q = -10 log10(P)

Where:

- Q represents the Phred quality score.
- P represents the probability of an incorrect base call.

| Phred score | Error probability | Base-call accuracy |
|---|---:|---:|
| Q10 | 1 in 10 | 90% |
| Q20 | 1 in 100 | 99% |
| Q30 | 1 in 1,000 | 99.9% |
| Q40 | 1 in 10,000 | 99.99% |

Higher Phred scores indicate higher base-call accuracy.

## 5. Common Quality Issues in NGS Data

Some common patterns that may be observed in FastQC reports include:

**Declining sequence quality**

Quality scores may decrease toward the ends of sequencing reads.

**Adapter contamination**

Adapter sequences may remain in reads after sequencing.

**Unusual GC content**

Unexpected GC distributions may indicate contamination or differences in sample composition.

**High sequence duplication**

High duplication levels may reflect PCR amplification or limited library complexity.

**Increased N content**

A high proportion of undetermined bases may indicate problems with base calling.

## 6. Biological Interpretation of FastQC Results

FastQC results should not be interpreted independently of the biological experiment.

For example:

- GC content varies between organisms and genomic regions.
- High duplication levels may be expected in some sequencing experiments.
- Uneven nucleotide composition may reflect biological or technical characteristics.
- Adapter contamination may require additional preprocessing.

Therefore, interpreting FastQC results requires both technical knowledge and an understanding of the biological context.

## 7. Key Take-Home Messages

1. FastQC provides an initial assessment of sequencing data quality.
2. PASS, WARN, and FAIL indicators help identify potential quality concerns.
3. Phred scores describe the confidence of base calls.
4. Each FastQC module evaluates a different aspect of sequencing quality.
5. A warning or failure does not automatically mean that sequencing data must be discarded.
6. FastQC results should be interpreted in the context of the sequencing experiment.
7. Quality assessment helps guide decisions about subsequent data preprocessing and analysis.

---

**Remember:** FastQC helps identify potential quality issues, but biological interpretation is essential when deciding whether further preprocessing is required.
