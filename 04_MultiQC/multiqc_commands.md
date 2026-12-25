# FastQC and MultiQC Commands Reference

This guide summarizes the commands used to automate FastQC analysis across multiple sequencing files and combine the results using MultiQC.

## 1. Activate the Conda Environment

```bash
conda activate ngs_env
```

## 2. Create the Project Directory

Create a directory for the original FASTQ files and move into it:

```bash
mkdir -p ~/NGS_practical/fastq_files && cd ~/NGS_practical/fastq_files
```

## 3. Download the Sequencing Data

```bash
wget https://de.cyverse.org/dl/d/3CE425D7-ECDE-46B8-AB7F-FAF07048AD42/samples.tar.gz
```

## 4. Extract the Downloaded Archive

```bash
tar xvzf samples.tar.gz
```

Inspect the extracted files:

```bash
ls
```

**Note:** Check the FASTQ filename extensions before running the FastQC loop. The command below assumes `.fq.gz` files. 

Check that FastQC is available:

```bash
fastqc --version
```

## 5. Install MultiQC

```bash
conda install -c conda-forge -c bioconda multiqc
```

Verify the installation:

```bash
multiqc --version
```

## 6. Create the Results Directory

Create a separate directory for FastQC and MultiQC reports:

```bash
mkdir -p ~/NGS_practical/fastqc_results
```

The project structure will be:

```text
NGS_practical/
├── fastq_files/
│   └── sequencing data
└── fastqc_results/
    └── FastQC and MultiQC reports
```

## 7. Run FastQC on Multiple FASTQ Files

Use a Linux loop to process all matching FASTQ files:

```bash
for f in ~/NGS_practical/fastq_files/*.fq.gz; do fastqc -t 1 -o ~/NGS_practical/fastqc_results "$f"; done
```

- `for f`: Starts a loop that processes one file at a time.
- `*.fq.gz`: Selects files ending in `.fq.gz`.
- `fastqc`: Runs the FastQC tool.
- `-t 1`: Uses one processing thread.
- `-o`: Specifies the output directory.
- `"$f"`: Passes the current FASTQ filename to FastQC.
- `done`: Ends the loop.

**Note:** If your files end in `.fastq.gz`, replace `*.fq.gz` with `*.fastq.gz`.

FastQC generates an HTML report and a ZIP archive for each input file.

## 8. Combine FastQC Reports Using MultiQC

```bash
multiqc -z -o ~/NGS_practical/fastqc_results ~/NGS_practical/fastqc_results
```

- `multiqc`: Runs MultiQC.
- `-z`: Searches inside ZIP archives for supported reports.
- `-o`: Specifies where to save the combined report.
- The final directory path: Specifies where MultiQC searches for FastQC reports.

## 9. Expected Output

MultiQC generates the combined HTML report:

```text
multiqc_report.html
```

Open this file in a web browser to compare quality-control metrics across the sequencing files.

## Important Notes

- Keep original FASTQ files separate from analysis results.
- FastQC generates individual quality-control reports.
- MultiQC combines the individual reports into one summary report.
- Activate `ngs_env` before using the tools installed in that environment.
