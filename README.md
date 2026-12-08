# IFADEG

**IFADEG: An Integrated Framework for Automated Deployment and Evaluation of GUI-Based Big Data Applications**

This repository contains the deployment scripts and the research instruments used in the IFADEG study.

## Contents

| Path | Description |
|---|---|
| `experiment1/` | Automated Deployment Script (ADS): `1hadoop.sh`, `2nifi.sh`, `3connector.sh`, `4mysql.sh`, `5myadmin.sh`, plus the Part 1–3 check scripts (Experiment 1: baseline runs) |
| `experiment2/` | Scripts for Experiment 2 (fault injection) |
| `experiment3/` | `e3_run.sh` for Experiment 3 (comparison with FADTESE) |
| `IFADEG_items.md` | The 26 evaluation items (D1–D10, C1–C8, W1–W8) with verification methods and success criteria |
| `IFADEG_Instrument1_blank.docx` | Blank IFADEG Research Instrument (recording form, one per run) |
| `IFADEG_Instrument2_blank.docx` | Blank Instrument 2: fault-injection protocol (injection commands, timings and expected detecting items for F1–F10) |
| `AHP_Expert_Questionnaire_blank.docx` | Blank AHP expert questionnaire (pairwise comparison of the five evaluation criteria) |

## Deployed software

Apache Hadoop 2.10.2 (pseudo-distributed), Apache NiFi 1.28.1, MySQL Connector/J 8.4.0, MySQL 8.0, phpMyAdmin, on Ubuntu 24.04 LTS.

## Running a stage

```bash
curl -O <raw-URL-of-script>
chmod +x 1hadoop.sh
./1hadoop.sh
```

Run the stages in order (S1 → S5) on a freshly restored Ubuntu virtual machine. Each stage ends with a verification gate and retries up to three times after clean-up.

## Scoring

Each item is scored 2 (passed at the first attempt), 1 (passed after a retry), 0 (failed) or NR (not reached). See `IFADEG_items.md`.
