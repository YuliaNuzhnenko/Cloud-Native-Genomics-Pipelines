<div align="center">

# Cloud-Native Bioinformatics & Genomic Pipeline Architecture

[![Nextflow](https://img.shields.io/badge/Nextflow-0d1117?style=flat-square&logo=nextflow&logoColor=white)](https://nextflow.io)
[![WDL](https://img.shields.io/badge/WDL-Cromwell-00f0ff?style=flat-square)](https://openwdl.org)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![AWS Batch](https://img.shields.io/badge/AWS-Batch-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/batch/)
[![GCP](https://img.shields.io/badge/GCP-Life_Sciences-4285F4?style=flat-square&logo=google-cloud&logoColor=white)](https://cloud.google.com/life-sciences)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Scalable, containerized workflow orchestration for high-performance computing (HPC) and cloud environments. Implements Nextflow DSL2 and WDL/Cromwell pipelines following GATK Best Practices for large-scale genomic data processing.

</div>


> [!NOTE]
> **Product Demonstration**: This repository serves as an architectural overview, feature documentation, and visual demonstration of the platform. Source code and underlying pipelines are maintained in private repositories for proprietary and client confidentiality purposes. Live interactive showcases are available at the [Portfolio Website](https://yulianuzhnenko.github.io/portfolio/).


---

## 🧬 Overview

Processing high-throughput sequencing data (WGS, WES, RNA-Seq) at scale requires fault-tolerant, portable, and reproducible workflow execution. Processing raw FASTQ files on single machines leads to memory bottlenecks and non-reproducible software environments.

**Cloud-Native Genomics Pipelines** provides enterprise-ready workflow templates:
* Automated workflow execution DAG (Directed Acyclic Graph) supporting parallel task dispatch.
* Complete software isolation via Docker / Singularity / Conda containers.
* Native cloud computing integration: AWS Batch, Google Cloud Life Sciences, Azure Batch, and SLURM HPC clusters.
* Implements GATK Best Practices for somatic and germline variant calling.

---

## 📷 Architecture & Cloud Execution Reports

### 1. Nextflow Pipeline Architecture DAG
Visual execution workflow graph showing parallelized tasks: FastQC → Trimmomatic → BWA-MEM alignment → MarkDuplicates → GATK HaplotypeCaller → MultiQC reporting.

![Nextflow DAG Architecture](case9.png)

---

### 2. AWS Batch & Cloud Deployment Config
Resource allocation configuration mapping compute environments, memory requests, Spot Instance utilization, and automated S3 bucket IO handling.

![Cloud Deployment Config](case9_1.png)

---

## 🚀 Key Features

* **Dual DSL Support**: Executable workflow definitions available in both **Nextflow (DSL2)** and **WDL (Workflow Description Language)**.
* **100% Containerized**: Every pipeline step (FastQC, BWA, GATK, SAMtools) is mapped to pinned, lightweight Docker/Singularity containers.
* **Cost-Optimized Cloud Dispatch**: Automatic Spot Instance retry logic and dynamic memory scaling per task.
* **Fault Tolerant**: Automatic process resumption (`-resume`) from cached intermediate steps upon node preemption.
* **Quality Control Integration**: Aggregates metrics from FastQC, Picard, and SAMtools into unified interactive MultiQC reports.

---

## 📥 Pipeline Inputs & Outputs

### Input
* **Raw Reads**: Single-end or Paired-end FASTQ files (`.fastq.gz`).
* **Reference Genome**: Indexed FASTA (`.fasta`, `.fa`) + BWA index + GATK dict.
* **Config File**: Target executor setting (Local, SLURM, AWS Batch, GCP).

### Output
* **Analysis BAMs**: Sorted, duplicate-marked, recalibrated BAM/CRAM files.
* **Variant Calls**: Filtered VCF files (`.vcf.gz`) with index (`.tbi`).
* **QC Report**: Unified HTML MultiQC summary report.

---

## 💻 Tech Stack & Infrastructure

* **Orchestrators**: Nextflow (DSL2), WDL / Cromwell Engine
* **Containers**: Docker, Singularity / Apptainer, BioContainers
* **Cloud & HPC**: AWS Batch, AWS S3, GCP Life Sciences, SLURM, LSF
* **Tools Pinned**: GATK4, BWA-MEM, Samtools, Picard, FastQC, MultiQC

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
