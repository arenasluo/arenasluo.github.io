# Weijun Luo, Ph.D.

**Applied ML Engineer, Scale AI** · AI for Science · Agent Evaluation · AI Reliability  
Toronto, ON, Canada

[GitHub](https://github.com/arenasluo) · [Google Scholar](https://scholar.google.ca/citations?user=-ws6WvsAAAAJ&hl=en) · [ORCID](https://orcid.org/0000-0002-6048-5164) · [LinkedIn](https://www.linkedin.com/in/weijun-eric-luo/)

---

## About

I am an Applied ML Engineer on Scale AI's Enterprise ML team. I build benchmarks, verifiers and evaluation infrastructure that test whether frontier AI agents can do real scientific and professional work, and whether their reported results were actually earned.

My work spans three areas:

- **AI for scientific discovery:** end-to-end research tasks, built with domain scientists, that agents must solve from raw data.
- **Agent evaluation and benchmark integrity:** process verification, reward-hacking detection and benchmark repair.
- **Reliable AI in production:** automated quality control, failure-mode analysis and data-quality evaluation at scale.

My path into AI grew out of my science. During my Ph.D. in Physical Chemistry at Boston University, I studied 2D materials, optical spectroscopy and quantum emitters with both experiments and theory, and was a visiting researcher at Oak Ridge National Laboratory. To analyze large volumes of spectra, I built SpecSmartDecov, a package for automated high-throughput spectral analysis. In 2022, while still in my Ph.D., I was a machine learning research intern at Signify (Philips Lighting) Research North America. As I finished my Ph.D., I moved into data science and data engineering at ThinkCX, then joined Scale AI in 2023 to work on STEM reasoning data for LLMs. In 2024 I began an M.S. in Computer Science (AI) at Georgia Tech alongside that work. AI4Sci-Bench brings these threads together: scientific judgment applied to testing whether AI agents can do real research.

---

## Selected Research and Engineering Projects

### AI4Sci-Bench: End-to-End Science Tasks for AI Agents
*Research lead · Co-first and corresponding author* · [Paper](https://arxiv.org/abs/2612.13502) · [Project page](https://labs.scale.com/ai4science/) · [GitHub](https://github.com/scaleapi/ai4sci-benchmark-public) · [Dataset (Hugging Face)](https://huggingface.co/datasets/ScaleAI/AI4SCI-bench) · [Hugging Face Space](https://huggingface.co/spaces/ScaleAI/AI4SCI-bench)
- Led a benchmark of 100 end-to-end research analyses, built with scientists and principal investigators from more than 10 universities, institutes and national laboratories.
- The tasks span six fields: life sciences, chemistry and materials, clinical and population health, physics, mathematics and neuroscience.
- Agents work from each group's own raw inputs and software. A verifier reruns the agent's code and compares the outputs with sealed, expert-validated references.
- Of seven frontier models, the best passes 24.3% of single attempts. In two cases, agents produced results the contributing experts did not have. One of them corrected an expert reference, which was replaced after we reproduced it.

### Detecting and Remediating Unearned Passes in Agentic Benchmarks
*First author; core developer of the process verifier and reward-hacking measurement tool* · [Paper](https://arxiv.org/abs/2609.34262)
- Built a process-verification framework that audits passing agent trajectories. It separates evidenced reward hacking from verifier weakness and pinpoints the exploitable surfaces to repair.
- Applied it to 3,810 passing trajectories from 29 model-benchmark cohorts.
- Developed a remediation method: minimal patches, exploit replay and fresh agent evaluation, auditing new passes under the original standard.

### AutoPatcher: Automated Benchmark Repair
*Designer and core developer*
- Built an end-to-end system that finds and patches loopholes and hackable surfaces in benchmarks and in production delivery data.
- Applied it to the [SWE-Bench Pro V2](https://labs.scale.com/blog/swe-bench-pro-v2) refresh (acknowledged contributor).

### Agent Behavior and Verifier Design
- **HiL-Dynamics** (co-author, [blog](https://labs.scale.com/blog/hil-dynamics)): developed the [HiL-Dynamics tool](https://github.com/melfeki-11/HiL-Dynamics), which analyzes how frontier agents behave when a task is underspecified.
- **Who Grades the Graders? Rethinking Verifier Design for Computer Use Agents** (co-author, [blog](https://labs.scale.com/blog/verifier-design-for-cua)).
- **FEAL: The First Exam for Agentic Laboratories** (co-author, [paper](https://arxiv.org/abs/2612.25628)).

---

## Professional Experience

### Scale AI, USA · 10/2023 – Present

**Timeline**

| Date | Milestone |
| --- | --- |
| 10/2023 | Joined Scale AI as Queue Manager, leading STEM reasoning-data projects |
| 03/2025 | AI Training Consultant: PhD-level STEM and research datasets |
| 01/2026 | Applied ML Engineer, GenAI Applied ML |
| 05/2026 | [HiL-Dynamics](https://labs.scale.com/blog/hil-dynamics) blog post (co-author) and HiL-Dynamics tool |
| 09/2026 | [Who Grades the Graders?](https://labs.scale.com/blog/verifier-design-for-cua) verifier design for computer-use agents (co-author) |
| 09/2026 | [SWE-Bench Pro V2](https://labs.scale.com/blog/swe-bench-pro-v2) refresh (contributor; AutoPatcher) |
| 09/2026 | [Maintaining Benchmarks Against Increasingly Capable Agents](https://arxiv.org/abs/2609.34262) on arXiv (first author) |
| 12/2026 | Moved to Enterprise ML as Applied ML Engineer |
| 12/2026 | [AI4Sci-Bench](https://arxiv.org/abs/2612.13502) on arXiv, with public [GitHub](https://github.com/scaleapi/ai4sci-benchmark-public) and [Hugging Face](https://huggingface.co/datasets/ScaleAI/AI4SCI-bench) releases (co-first and corresponding author) |
| 12/2026 | [FEAL: The First Exam for Agentic Laboratories](https://arxiv.org/abs/2612.25628) on arXiv (co-author) |

**Applied ML Engineer, Enterprise ML** · 12/2026 – Present

**Applied ML Engineer, GenAI Applied ML** · 01/2026 – 11/2026  
Research and engineering on agent evaluation, data-quality evaluation, failure-mode analysis and autonomous quality control. In addition to the projects above:
- **Lighthouse / Insights platform:** major developer of Scale's platform for benchmark and delivery-data analysis; led failure-mode analysis.
- **AgenticDQ:** major developer of a platform that generates quality checks for production queues, on demand and automatically.
- **automate-hillclimb:** built a package that automatically optimizes quality checks against production data; led development and training of real-time and post-completion checks.
- **SWE-Bench Pro trajectory pipeline:** container-free pipeline that runs SWE-Bench Pro tasks with Mini-SWE-Agent and grades the trajectories with an LLM judge via Inspect AI. It includes a Streamlit app with background jobs, live trajectory streaming and job history.
- **Video-OCR:** package combining OCR and LLMs to transcribe text from video.
- **Justification-quality evaluation:** end-to-end pipeline that scores contributor justifications for universe generation.
- **Data anonymization:** in-house package for enterprise data anonymization and redaction.

**AI Training Consultant** · 03/2025 – Present (concurrent)  
Develop PhD-level STEM and research datasets for training LLMs on rigorous scientific work.

**Queue Manager** · 10/2023 – 03/2025  
Led multiple STEM reasoning-data projects.

### ThinkCX Inc., Vancouver, BC, Canada · 02/2023 – 12/2024
**Data Scientist / Data Engineer (AWS Certified)**  
Designed and built a population-wide wireless churn prediction solution.

### Signify (Philips Lighting) Research North America, Burlington, MA, USA · 05/2022 – 08/2022
**Machine Learning Research Intern**
- Analyzed daily IoT data from a luxury hotel in Singapore to understand guest behavior, for the Philips Dynalite building-management system.
- Built a Python package for the Dynalite service package. It passed internal and external review and was delivered to stakeholders.

### Boston University, Boston, MA, USA · 09/2017 – 03/2023
**Research Fellow**
- Published six first-author research articles in journals including *Nano Letters*, *ACS Nano* and *Advanced Functional Materials*.
- Developed **SpecSmartDecov**, a MATLAB package for automated high-throughput analysis of optical spectra.

### Oak Ridge National Laboratory, Oak Ridge, TN, USA · 10/2021 – 11/2022
**Visiting Researcher, Center for Nanophase Materials Sciences (CNMS)**

### University of British Columbia, Vancouver, BC, Canada · 01/2015 – 04/2017
**Research Assistant**  
Dopant diffusion in strained SiGe heterojunction bipolar transistors (HBTs).

---

## Selected Publications

\* equal contribution · † corresponding author

**AI and evaluation**

1. Guangze Luo\*, **Weijun Luo**\*†, et al. "AI4Sci-Bench: End-to-End Science Tasks for AI Agents." [arXiv:2612.13502](https://arxiv.org/abs/2612.13502) (2026).
2. **Weijun Luo**, et al. "Maintaining Benchmarks Against Increasingly Capable Agents: Detection and Remediation of Unearned Passes." [arXiv:2609.34262](https://arxiv.org/abs/2609.34262) (2026).
3. Renxiong Wang, …, **Weijun Luo**, et al. "FEAL: The First Exam for Agentic Laboratories." [arXiv:2612.25628](https://arxiv.org/abs/2612.25628) (2026).

**Materials science and spectroscopy**

1. **Weijun Luo**, et al. "Improving Strain-Localized GaSe Single Photon Emitters with Electrical Doping." *Nano Letters* 23, no. 21 (2023): 9740–9747.
2. **Weijun Luo**, et al. "Imaging Strain-Localized Single-Photon Emitters in Layered GaSe below the Diffraction Limit." *ACS Nano* (2023).
3. **Weijun Luo**, et al. "Deterministic Localization of Strain-Induced Single-Photon Emitters in Multilayer GaSe." *ACS Photonics* 10, no. 8 (2023): 2530–2539.
4. Qishuo Tan, **Weijun Luo**, et al. "Charge-Transfer-Enhanced d–d Emission in Antiferromagnetic NiPS3." *Applied Physics Reviews* 9, no. 4 (2022): 041406.
5. Zhuofa Chen\*, **Weijun Luo**\*, et al. "Charge Separation in Monolayer WSe2 by Strain Engineering: Implications for Strain-Induced Diode Action." *ACS Applied Nano Materials* 5, no. 10 (2022): 15095–15101.
6. **Weijun Luo**, et al. "Excitation-Dependent Anisotropic Raman Response of Atomically Thin Pentagonal PdSe2." *ACS Physical Chemistry Au* 2, no. 6 (2022): 482–489.
7. **Weijun Luo**, et al. "Anisotropic Phonon Response of Few-Layer PdSe2 under Uniaxial Strain." *Advanced Functional Materials* 30, no. 35 (2020): 2003215.
8. Tianshu Li, **Weijun Luo**, et al. "Probing the Domain Architecture in 2D α-Mo2C via Polarized Raman Spectroscopy." *Advanced Materials* 31, no. 8 (2019): 1807160.
9. **Weijun Luo**, et al. "Thermal Sublimation: A Scalable and Controllable Thinning Method for the Fabrication of Few-Layer Black Phosphorus." *Nanotechnology* 28, no. 28 (2017): 285301.

Full list on [Google Scholar](https://scholar.google.ca/citations?user=-ws6WvsAAAAJ&hl=en).

---

## Selected Conference Talks

1. "Electrically Tunable Brightness and Single-Photon Purity in Multilayer GaSe." **CLEO (Conference on Lasers and Electro-Optics), 2023**
2. "Voltage-Controlled GaSe Single-Photon Emitters." **American Physical Society (APS) Meeting, 2023**
3. "Near-Deterministic Generation of Defect-Related Emitters in GaSe." **APS Meeting, 2022**
4. "Probing the Anisotropic Raman Response of Atomically Thin Pentagonal PdSe2 with 13 Excitation Wavelengths." **American Chemical Society (ACS) Meeting, 2022**
5. "Thermal Sublimation: A Scalable and Controllable Thinning Method for the Fabrication of Few-Layer Black Phosphorus." **Materials Research Society (MRS) Meeting, 2016**

---

## Education

**Georgia Institute of Technology**, Atlanta, GA, USA  
*M.S., Computer Science (Artificial Intelligence specialization)* · 09/2024 – 08/2026

**Boston University**, Boston, MA, USA  
*Ph.D., Physical Chemistry* · 09/2017 – 05/2023

**University of British Columbia**, Vancouver, BC, Canada  
*M.A.Sc., Materials Engineering* · 01/2015 – 05/2017

**Fudan University**, Shanghai, China  
*B.Sc., Applied Physics* · 09/2009 – 07/2013

---

## Selected Funded Research Projects

- **NSF CAREER:** *Deciphering 2-Dimensional, Crystal-Mediated, Surface-Enhanced Raman Scattering for Quantitative Analysis* ([award details](https://app.dimensions.ai/details/grant/grant.8966022)), 2020–2025
- **NSF ENG:** *Graphene Plasmonic Nanostructures for Terahertz Light Emission* ([award details](https://app.dimensions.ai/details/grant/grant.970547)), 2021–2024

---

## Awards and Recognition

- CNMS User Awards, Oak Ridge National Laboratory (2020, 2022, 2023)
- Molecular Foundry User Award, Lawrence Berkeley National Laboratory (2019)
- Gold Medal, China Adolescents Science and Technology Innovation Contest (CASTIC), 2007
