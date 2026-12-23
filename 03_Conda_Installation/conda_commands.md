# Miniforge and Conda Installation Reference

This guide summarizes the commands used to install Miniforge and configure Conda for NGS bioinformatics.

## 1. Download Miniforge

Download the Miniforge installer for Linux:

```bash
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
```

## 2. Run the Installer

```bash
bash Miniforge3-Linux-x86_64.sh
```

Follow the installation prompts:
- Press Enter to read the license agreement.
- Type `yes` to accept the license.
- Accept the default installation location.
- Choose `yes` when asked whether to initialize Conda.

After installation, close and reopen the terminal.

## 3. Verify the Installation

Check the Conda version:

```bash
conda --version
```

List available Conda environments:

```bash
conda info --envs
```

List packages in the currently active environment:

```bash
conda list
```

## 4. Configure Conda Channels

Add the Bioconda channel:

```bash
conda config --add channels bioconda
```

Add the Conda-forge channel:

```bash
conda config --add channels conda-forge
```

Set strict channel priority:

```bash
conda config --set channel_priority strict
```

These settings configure the channels Conda uses to find software packages.

## 5. Create the NGS Environment

Create an environment named `ngs_env`:

```bash
conda create -n ngs_env python=3.11
```

Type `y` and press Enter when prompted.

## 6. Activate the Environment

```bash
conda activate ngs_env
```

The terminal prompt should now display `(ngs_env)`.

## 7. Deactivate the Environment

```bash
conda deactivate
```

This returns you to the previous Conda environment.

---
**Important:** The `ngs_env` environment will be used throughout the course to manage the bioinformatics software required for subsequent practicals.
