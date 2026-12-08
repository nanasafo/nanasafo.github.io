---
layout: default
title: Resume
permalink: /resume/
---

[Back to home](/)

# Nana Yaw A. Osafo

**Data Scientist | Research Computing Leader | Ph.D. Candidate**

[nanayaw.osafo@bison.howard.edu](mailto:nanayaw.osafo@bison.howard.edu) · [LinkedIn](https://www.linkedin.com/in/nana-yaw-osafo-548bb5432) · [GitHub](https://github.com/nanasafo) · Washington, DC

**[Download PDF version](/Osafo_Resume.pdf)**

---

## Summary

Data scientist and research computing leader who applies machine learning, survey statistics and trustworthy-AI methods to health data, backed by more than 18 years of building and running research infrastructure. Seeking applied data science and AI research roles that make health systems and AI more reliable and equitable.

---

## Education

**Ph.D. in Systems and Computer Science (Candidate)**, Howard University · Expected May 2027  
Dissertation: *Selective Post-Hoc Intervention in AI Systems: Safety-Gated Editing, Reliability Diagnostics, and Abstention as a First-Class Output*

**M.S. in Systems and Computer Science**, Howard University · December 2010  
Certificate in Computer Security, Howard University · December 2010

**B.Sc.**, Kwame Nkrumah University of Science and Technology (KNUST), Ghana · June 2002

---

## Technical Skills

| Area | Skills |
|---|---|
| **Languages** | Python, R, SQL, Bash, JavaScript, PHP |
| **Data science and ML** | Pandas, NumPy, SciPy, scikit-learn, XGBoost, SHAP, PyTorch, TensorFlow, Hugging Face |
| **Statistics** | Survey-weighted analysis (BRFSS, NHANES), logistic regression, age standardization, calibration, AUROC, spatial statistics (Moran's I, LISA) |
| **Visualization** | Matplotlib, Seaborn, Tableau, Power BI, Flourish, ArcGIS StoryMaps |
| **Data and databases** | MySQL, PostgreSQL, SQL Server, Oracle, REDCap, GeoPandas |
| **Cloud, HPC and DevOps** | AWS, Azure, Linux, Slurm HPC, Docker, Terraform, Git and GitHub, MLflow |
| **Security and governance** | HIPAA safeguards, NIST CSF, access control, data integrity |

---

## Projects

### Medicaid Expansion, Access to Care and Heart Disease
Survey-weighted analysis of **425,106 U.S. adults** (CDC BRFSS 2023) asking whether Medicaid expansion is linked to better access to care and lower cardiovascular disease. Found that adults in non-expansion states are nearly twice as likely to be uninsured (12.4% vs 6.9%), with a gap **five times wider** for the lowest-income adults, while heart disease follows a regional pattern rather than expansion status. Methods: design-based logistic regression, random forest, XGBoost and SHAP, Moran's I and LISA, verified against an independent survey package.
[Code](https://github.com/nanayawosafo/medicaid-cvd-brfss2023) · [Interactive story](https://arcg.is/1Sz18O4)

### Knowing When Not to Intervene: Bias Intervention in Clinical Risk Models
Diagnostics that forecast whether debiasing a clinical risk model will help or harm, tested on diabetes models across three NHANES cycles (**7,487 observations**, survey-weighted). The impact-weighted score tracked accuracy loss with a correlation of **0.96** (vs 0.28 for an angle-only measure) and classified **20 of 20** held-out decisions correctly. Presenting at the Pacific Symposium on Biocomputing, January 2027.
[Code](https://github.com/nanasafo/gbp-clinical)

### Safety-Gated Model Editing and Abstention
Doctoral research on when to edit a trained model and when to leave it alone. Evaluated safety-gated projection editing on **seven** frozen tabular classifiers (three passed the intervention criteria; four were routed to abstention) and activation-space interventions in two language models, including a zero-edit decision when editing was unsafe. Published at IEEE IRI 2026 and IEEE CogMI 2025.

---

## Professional Experience

### Senior Director, Research Information Systems
**Howard University, Center for Computational Biology and Bioinformatics (RCMI)** · Oct 2014 to Present

- Lead research computing for RCMI research cores, translating investigator needs into data platforms and analysis infrastructure.
- Built and manage a Slurm-based Linux HPC cluster (head node and 10 compute nodes) that gives Howard researchers and students free access to large-scale computation.
- Administer REDCap and research databases for clinical data capture; verify backups and plan storage to protect data integrity.
- Deploy and secure AWS, Azure and VMware infrastructure for research applications, with HIPAA-aligned safeguards.
- Lead technology projects from requirements through deployment; train researchers and students on data tools and HPC.

### Adjunct Faculty
**University of Maryland Global Campus (UMGC)** · Part-time

- Teach networking and cloud security, including Fundamentals of Networking and CMIT 436: Security in the Cloud.

### Network & Database Manager
**Howard University, Clinical Research Unit** · Jul 2012 to Sep 2014

- Managed Microsoft SQL Server for WebCAMP patient data capture and optimized query performance.
- Administered REDCap and supported i2b2 clinical research workflows; trained investigators and coordinators.

### IT Analyst
**Howard University, Transportation Research & Safety Center** · Jan 2011 to Jun 2012

- Designed and implemented the data center network for a Department of Transportation-funded traffic and pedestrian count study; led field data capture teams.

### Graduate Assistant
**Howard University, Department of Computer Science** · Aug 2008 to Dec 2010

- Redesigned the department network, administered Solaris and Linux systems, and configured Oracle databases and LDAP/RADIUS authentication.

---

## Publications

- **N. Y. A. Osafo**, R. Doku, D. B. Rawat. "When Not to Edit: Reliability Diagnostics for Activation-Space Interventions in Language Models." *IEEE IRI*, 2026, pp. 80-85. [DOI](https://doi.org/10.1109/IRI69576.2026.00026)
- R. Doku, **N. Y. A. Osafo**, D. B. Rawat. "GBP-Audit: AI Bias Intervention with Built-In Safety-First Guardrails." *IEEE CogMI*, 2025, pp. 399-408. [DOI](https://doi.org/10.1109/CogMI67134.2025.00052)
- J. Otado, J. Kwagyan, D. Edwards, A. Ukaegbu, F. Rockcliffe, **N. Osafo**. "Culturally Competent Strategies for Recruitment and Retention of African American Populations into Clinical Trials." *Clinical and Translational Science*, 8(5):460-466, 2015.

**Upcoming poster:** "Knowing When Not to Intervene: Pre-Intervention Harm Forecasting for Debiasing Clinical Risk Models." Pacific Symposium on Biocomputing, January 2027.

---

## Honors

- Winner, Intel Design Challenge Team Competition (2010)
- Howard University Transportation Research Center Scholarship (2008)
