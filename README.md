Artificial Intelligence & Technical Portfolio

**Author:** Daniel Jo  
**Live Hospital Registration App:** [Dan Jo Hospital Portal](https://djo98769.github.io/mis3371/homework4/homework4.html)

---

## 1. Dan Jo Hospital – Patient Registration & Triage System
* **Problem Statement:** Manual hospital intake forms often suffer from incomplete patient records, formatting errors (e.g., invalid SSNs, birthdates, or contact details), and security vulnerabilities when shared or unattended terminals time out.
* **Solutions Presented:** Built a multi-page web application (`HTML5`, `CSS3`, `JavaScript`) featuring real-time regex input validation, dynamic completion progress tracking, 48-hour client-side draft persistence (`localStorage`), an automated inactivity session-timeout security modal, HIPAA consumer resource integration, and an interactive Triage Assistant chat widget.
* **Limitations:** Relies strictly on client-side storage (`localStorage`) without an encrypted backend database or server-side authentication, making it unsuitable for storing real Protected Health Information (PHI) in a production clinical environment; the triage chat uses rule-based responses rather than an LLM API.

---

## 2. Accelerating Leukemia Research with Machine Learning
* **Problem Statement:** Identifying therapeutic vulnerabilities and genetic dependencies (such as *ELL* and *MLL-ELL* fusions) in Acute Myeloid Leukemia (AML) requires screening large numbers of molecular glues, CRISPR/Cas9 targets, and cellular phenotypes, which is slow and resource-intensive using purely manual wet-lab iteration.
* **Solutions Presented:** Explored machine learning approaches to prioritize candidate drug compounds, predict protein-degradation and cell-viability outcomes across AML cell lines (such as MOLM-13 and OCI-AML3), and streamline high-throughput screening analysis alongside experimental validation assays.
* **Limitations:** Biological heterogeneity across patient-derived AML subtypes and small sample sizes in specialized wet-lab perturbation datasets can limit model generalizability, requiring downstream *in vitro* and *in vivo* experimental confirmation before clinical translation.

---

## 3. Robots in Biomedical Research
* **Problem Statement:** Repetitive wet-lab workflows—including liquid handling, assay plate preparation, drug dosing, and longitudinal cell culture monitoring—introduce human variability, throughput bottlenecks, and fatigue-related errors.
* **Solutions Presented:** Evaluated how laboratory robotics and AI-driven automation systems standardize high-throughput screening, improve pipetting and dosing precision, and integrate automated imaging with real-time experimental tracking to accelerate reproducibility.
* **Limitations:** High upfront capital costs, rigid protocol reprogramming requirements for non-standard assays, and ongoing maintenance/calibration overhead make full robotic automation less accessible for smaller academic laboratories running rapidly changing exploratory protocols.

---

## 4. AI in Radiology Diagnostics
* **Problem Statement:** Rising medical imaging volumes (X-rays, CT, MRI) place heavy diagnostic workloads on radiologists, increasing turnaround times and the risk of fatigue-induced oversight on subtle early-stage pathologies.
* **Solutions Presented:** Examined deep learning and computer vision architectures (such as Convolutional Neural Networks and Vision Transformers) used for automated image segmentation, anomaly detection, triage prioritization of critical findings, and decision-support overlays.
* **Limitations:** Performance drops when models encounter out-of-distribution scanner hardware or underrepresented patient demographics ("domain shift"), while "black-box" model opacity, strict FDA regulatory hurdles, and patient data privacy constraints slow autonomous clinical deployment.
