# Practical: Automating FastQC Analysis and Combining Reports Using MultiQC

## Objective

In this practical, you will learn how to run FastQC on multiple sequencing files using a Linux loop and combine the resulting quality-control reports using MultiQC.

Instead of analyzing FASTQ files one at a time, you will automate the process and generate a single summary report for all samples.

## 1. Create the Project Directory

Create a directory for the practical and navigate into it:

```bash
mkdir -p ~/NGS_practical/fastq_files && cd ~/NGS_practical/fastq_files
```

This directory will contain the sequencing data.

## 2. Download the Sequencing Dataset

Download the example dataset:

```bash
wget https://de.cyverse.org/dl/d/3CE425D7-ECDE-46B8-AB7F-FAF07048AD42/samples.tar.gz
```

The dataset contains whole-genome sequencing data from dog samples.

## 3. Extract the FASTQ Files

Extract the downloaded archive:

```bash
tar xvzf samples.tar.gz
```

List the files to inspect the extracted data:

```bash
ls
```

**Important:** Check the file extensions before proceeding. The FastQC loop below assumes that the files end in `.fq.gz`. If your files use `.fastq.gz`, adjust the filename pattern in the loop accordingly.

## 4. Activate the Conda Environment

Activate the NGS environment created earlier in the course:

```bash
conda activate ngs_env
```

Check that FastQC is available:

```bash
fastqc --version
```

FastQC was installed earlier using the Ubuntu package manager, so it does not need to be installed again.

## 5. Install MultiQC

Install MultiQC through Conda:

```bash
conda install -c bioconda multiqc
```

This installs MultiQC into the active Conda environment.

## 6. Create a Directory for FastQC Results

Create a separate directory to store the quality-control reports:

```bash
mkdir -p ~/NGS_practical/fastqc_results
```

Your project directory will now contain:

```text
NGS_practical/
├── fastq_files/
│   ├── sample1.fq.gz
│   ├── sample2.fq.gz
│   └── ...
└── fastqc_results/
```

The filenames above illustrate the expected organization; your downloaded dataset may contain different sample names.

## 7. Run FastQC on Multiple Files Automatically

Instead of running FastQC separately for every sample, use a Linux `for` loop:

```bash
for f in ~/NGS_practical/fastq_files/*.fq.gz; do fastqc -t 1 -o ~/NGS_practical/fastqc_results "$f"; done
```

### Understanding the command

- `for f in`: Starts a loop that processes files one at a time.
- `*.fq.gz`: Selects all compressed FASTQ files matching this pattern.
- `do`: Starts the commands executed for each file.
- `fastqc`: Runs the FastQC quality-control program.
- `-t 1`: Uses one processing thread.
- `-o`: Specifies the output directory.
- `"$f"`: Passes the current FASTQ filename to FastQC.
- `done`: Ends the loop.

FastQC generates an HTML report and a ZIP archive for each input FASTQ file. All results are saved in the `fastqc_results` directory.

## 8. Combine FastQC Reports Using MultiQC

After FastQC has finished processing all samples, run:

```bash
multiqc -z -o ~/NGS_practical/fastqc_results ~/NGS_practical/fastqc_results
```

### Understanding the command

- `multiqc`: Runs MultiQC.
- `-z`: Allows MultiQC to search ZIP archives.
- `-o`: Specifies where the combined report should be saved.
- The final directory path tells MultiQC where to search for FastQC results.

MultiQC collects the individual FastQC results and generates one combined HTML report.

## 9. Examine the MultiQC Report

The combined report is saved as:

```text
multiqc_report.html
```

Open this HTML file in a web browser to explore the results across all samples.

Pay particular attention to these quality-control metrics:

- **Per Base Sequence Quality:** Shows the quality scores across sequencing positions.
- **Per Sequence Quality Scores:** Shows the distribution of average sequence quality scores.
- **Per Base Sequence Content:** Shows the distribution of nucleotide bases across positions.
- **GC Content:** Examines the GC content distribution.
- **Sequence Length Distribution:** Shows the distribution of read lengths.
- **Sequence Duplication Levels:** Provides information about duplicated sequences.
- **Adapter Content:** Shows evidence of adapter contamination.

Remember that a warning or failure flag does not automatically mean that a sequencing dataset is unusable. Quality-control results should always be interpreted in the context of the biological sample and sequencing experiment.

## Summary

In this practical, you learned how to:

1. Download and extract a sequencing dataset.
2. Organize FASTQ files and analysis results into separate directories.
3. Activate a Conda environment and check FastQC availability.
4. Install MultiQC using Conda.
5. Automate FastQC analysis across multiple FASTQ files using a Linux loop.
6. Combine individual FastQC results into one MultiQC report.
7. Examine and interpret the combined quality-control results.

**Key takeaway:** FastQC evaluates individual sequencing files, while MultiQC brings the results together into a single report that makes it easier to compare multiple samples.
