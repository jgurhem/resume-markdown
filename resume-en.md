# Jérôme Gurhem

92800 Puteaux, France

<jgurhem@aneo.fr>

[LinkedIn](https://www.linkedin.com/in/j%C3%A9r%C3%B4me-gurhem-2485a7ba/)

[GitHub](https://github.com/jgurhem)

## About me

Tech & Research Lead in distributed systems and AI infrastructure, with a Ph.D. in Computer Science and a strong background in scientific computing, parallel programming, and large-scale distributed systems.

Tech & Research Lead for [ArmoniK](https://github.com/aneoconsulting/ArmoniK) at ANEO — an open-source multi-cloud compute orchestrator running tens of millions of tasks per month in production at tier-1 banks, built in the open with 40+ contributors. I drive it end to end: architecture, multi-year roadmap, budget and FTE allocation, and a ~10-person team. Also leading the SaaS architecture and agentic AI orchestration for a GPU-native CFD simulation platform.

Proven track record spanning the full product lifecycle: architecture, development, R&D, strategic planning, pre-sales, training, customer support, and people management. Passionate about performance challenges, the industrialization of HPC solutions, and the integration of AI into complex engineering workflows.

## Work Experience

### ANEO, Boulogne-Billancourt, France
`August 2021 - Present` — Product, Engineering & Research Lead, HPC/Cloud

#### ArmoniK — Open-Source HTC Orchestrator `August 2021 - Present`
- **Engineering**
  - Led the full lifecycle of ArmoniK, an open-source task-based high-throughput computing (HTC) framework for orchestrating large-scale, fault-tolerant workloads across distributed and elastic infrastructures, processing tens of millions of tasks per month in production for major financial institutions; project developed fully in the open with 40+ contributors
  - Architected and implemented its core on Kubernetes and Terraform, driving its evolution from initial design to production-grade deployments scaling to 12,000+ concurrent workers on a single instance within a single cloud region in hybrid multi-cloud environments
  - Migrated tier-1 bank grid workloads off proprietary grid middleware (TIBCO DataSynapse, IBM Spectrum Symphony) onto ArmoniK in production, removing per-core licensing costs and vendor lock-in while enabling cloud elasticity across hybrid multi-cloud
  - Designed and shipped a production load balancer for ArmoniK in Rust, distributing gRPC (HTTP/2) traffic across workers at 9k req/s/core with linear multi-core scaling, sustaining 20k+ concurrent connections and 100k+ multiplexed streams with a 500 µs overhead; presented at Rust Paris 2026 ("Notre Load Balancer Rust en production")
  - Delivered a PostgreSQL storage adapter for ArmoniK's control plane alongside MongoDB, with batched bulk inserts for task and result metadata
  - Developed a task queue for ArmoniK with task/data affinity, scheduling tasks on the nodes that already hold their input data
- **Product**
  - Owns ArmoniK's multi-year strategic product roadmap and oversees a portfolio of ArmoniK projects representing €700K–€1.2M in annual revenue, defining technical direction, feature prioritization, and delivering major releases on a 6-month cadence in alignment with client needs and market trends
  - Manages ArmoniK's budget and FTE resource allocation, making investment decisions across R&D, engineering, and support — spanning headcount planning, contractor engagement, and cost optimization
- **Research & R&D**
  - Led R&D for ArmoniK, contributing to scientific publications, leading Aneo's involvement in the FPT4 project (successor to InterFLOP), and writing the technical documentation for the French R&D tax credit (CIR)
  - Benchmarked ArmoniK on the Jean Zay supercomputer against Chameleon for batches of Cholesky factorizations
  - Developed standalone and ArmoniK-based full-waveform inversion (FWI) codes on top of the SEM3D seismic solver, run on Jean Zay with initial OpenACC GPU experiments
  - Co-supervised a PhD thesis on the formal modeling, verification, and optimization of ArmoniK, bridging academic research and industrial application
- **People**
  - Managed and mentored a cross-functional team of ~10 PhD researchers, engineers, and interns, fostering technical growth and delivering high-quality software components
- **Operations**
  - Scaled and structured ArmoniK's customer support operation for Crédit Agricole CIB and established it from the ground up for Natixis — across 30+ deployments (dev, integration, pre-prod, production) for 6 client teams; defined and delivered Level 3 support services, built issue-tracking and client follow-up workflows, and coordinated bug triage and corrective patches
  - Actively participated in pre-sales engagements, contributing to technical proposals, architecture workshops with prospective clients, and commercial positioning of ArmoniK for regulated industries (finance, insurance)
  - Created and launched ArmoniK's training offering, designing the curriculum and delivering 5+ multi-day sessions (presentations, hands-on labs, hackathons) to 5–25 participants per session, both internally and to external clients as a commercial service

#### People & Organization `August 2021 - Present`
- Acted as career manager ("Manager Référent") for several consultants — owning their development roadmaps, feedback cycles, and alignment with Aneo's culture and HR processes — complemented by hands-on technical coaching and long-term mentoring of junior engineers, PhD researchers, and interns
- Actively involved in strategic recruitment: defined job descriptions, conducted ~20 technical interviews per year, and contributed to onboarding and long-term hiring decisions

#### Agentic CFD Simulation Platform `March 2026 – May 2026`
- Co-designed the SaaS platform layer for an Agentic CFD Simulation Platform combining a GPU-native CFD solver (AWS ParallelCluster/PCS, NVIDIA H100 GPUs) and a vector database (PostgreSQL with pgvector); designed the platform architecture including identity and access management, usage tracking, platform governance, web-based user interface, and future Bring-Your-Own-Cloud (BYOC) deployment model with usage-based pricing
- Co-designed the agentic AI orchestration architecture using LLM-based agents (AWS Bedrock with Mistral models) and multi-agent orchestration protocols (MCP, A2A), enabling natural language-driven simulation workflows with human-in-the-loop control across the full simulation lifecycle (configuration, execution, monitoring, analysis); integrated observability via Langfuse and SigNoz
- Coordinated cross-team delivery across a 7-person team spanning the SaaS platform, the GPU/HPC infrastructure team, and the AI agent development team

### CNRS USR3441 Maison de la simulation, Saclay, France
`March 2021 - July 2021` — Postdoctoral researcher
- Contributed to the development and parallelization of a Graph Convolutional Neural Network (GCNN) training and inference library, optimizing for large-scale graph data processing
- Ported a hybrid MPI + OpenMP implementation of Sparse Matrix-Vector Multiplication (SpMV) to the A64FX architecture, leveraging SIMD vectorization for performance gains
- Conducted performance benchmarking and scalability analysis on the Fugaku supercomputer, evaluating efficiency across thousands of cores

### CNRS USR3441 Maison de la simulation, Saclay, France
`March 2018 - March 2021` — Ph.D. Student
- Conducted a comprehensive survey and classification of task-based programming paradigms for high-performance computing applications
- Designed, implemented, and deployed task-parallel scientific applications on large-scale supercomputing platforms
- Performed experimental evaluations of block-based direct solvers for dense linear systems, sparse matrix-vector multiplication (SpMV), and Kirchhoff pre-stack depth migration in seismic imaging workflows
- Partially supported by TOTAL SA

### CNRS USR3441 Maison de la simulation, Saclay, France
`March 2017 - August 2017` — Intern — Parallel Programming
- Developed and tested parallel applications using YML and XMP programming models on high-performance computing platforms
- Conducted performance evaluation and scalability analysis across multiple scientific workloads
- Designed and prototyped a new parallel implementation of Kirchhoff pre-stack depth migration, targeting improved efficiency and scalability on supercomputers

### Norman Info, Arras, France
`May 2016 - July 2016` — Intern — Jira Platform Migration
- Migrated the company's project tracking platform across multiple major Jira versions, designing a 3-stage intermediate migration path to safely bridge a large version gap
- Organized and delivered team training sessions to onboard staff on the migrated platform
- Applied Scrum to plan and coordinate the migration timeline, gathering feedback to refine configuration post-migration

### French Tax Office, Saint-Maur-des-Fossés, France
`August 2015` — Intern — Administrative Operations
- Understanding the sorting system of a big company
- Managing time efficiently to do all the tasks
- Helping others to be faster in their work


## Lecturer

### Université de Versailles Saint Quentin - High Performance Master, Guyancourt, France
`December 2022 - Present`
- Classes: Numerical calculus
- Topics: Iterative methods to solve linear systems, band matrices, Lapack, BLAS
- 12 hours of practical courses.

### Institut des Sciences et Techniques des Yvelines, Vélizy, France
`January 2022 - May 2025`
- Classes: Advanced Operating Systems
- Topics: Elf format, process scheduling, threading, virtual memory
- Student project: implementing a Shell in C
- Lecture on "Changes in application development brought by Cloud Computing"
- 2 hours lecture + 40 hours of practical courses.

### Institut des Sciences et Techniques des Yvelines, Vélizy, France
`March 2018 - June 2018`
- Classes: Operating Systems
- Topics: Unix basic commands, bash scripts, C processes
- 60 hours of practical courses.


## Education

### Ph.D. in Computer Science
`March 2018 - March 2021`
- Thesis title: Distributed and Parallel Programming Paradigms Using Graphs of Tasks for Post-Petascale Supercomputers
- Advisor: Pr. Serge G. Petiton
- University of Lille (Lille, France)

### Polytech'Lille, Computer Science and Statistics
`September 2014 - September 2017`
- Master in Computer Science and Applied Mathematics
- Polytech'Lille — French engineering "Grande École", University of Lille (Lille, France)
- Degree project: Distributed and parallel multi-level programming on supercomputers using YML+XMP, a development and execution environment for parallel and distributed applications based on a graph of PGAS components managed at runtime

### School of Computer Engineering
`September 2016 - February 2017`
- Master in Informatics Engineering - Erasmus
- Technical University of Madrid (Boadilla del Monte, Spain)

### Undergraduate Studies
`September 2012 - July 2014`
- Preparatory Classes in Mathematics and Physics (CPGE — two-year intensive program for the competitive entrance exams to France's national "Grandes Écoles")
- Lycée Clémenceau (Reims, France)

### Scientific Baccalauréat
`September 2009 - July 2012`
- Major: Mathematics
- Lycée Samuel Beckett (La Ferté-sous-Jouarre, France)


## Certifications

`December 2021 (expiration: December 2023)`
__Google Cloud Certified - Professional Cloud Architect__

## Technical Skills

__Programming Languages:__ C#, Python, Rust, Bash

__Cloud Platforms:__ AWS (S3, EC2, SQS, AmazonMQ, DynamoDB, Elasticache, EKS, CloudWatch, Bedrock, ParallelCluster/PCS), GCP (GCS, PubSub, GKE, Cloud Logging)

__Infrastructure & DevOps:__ Kubernetes, Terraform, Docker, GitHub Actions

__HPC & Scientific Computing:__ Slurm, Singularity/Apptainer, OpenACC, StarPU, Chameleon, national supercomputers (Jean Zay)

__Databases & Storage:__ PostgreSQL, MongoDB, Redis, S3-compatible object storage

__Distributed Systems & APIs:__ gRPC, Protocol Buffers, multi‑language SDK generation (C#, Java)

__SaaS Platform Design:__ Identity & access management, usage tracking & metering, platform governance, BYOC architecture, usage-based pricing models

__AI & Agentic Orchestration:__ AWS Bedrock (Mistral), MCP, A2A, multi-agent orchestration, agentic workflow architecture, human-in-the-loop design, AI agent integration with SaaS/HPC backends, conversational simulation workflows

__Observability & Reliability:__ Grafana, Prometheus, Langfuse, SigNoz, autoscaling (HPA signals), fault-tolerant design, checkpointing, logging/monitoring best practices

__Security & Compliance:__ TLS, IAM, least-privilege, image scanning & CVE hygiene

__Product & Strategy:__ Multi-year roadmap ownership, budget & FTE resource allocation, pre-sales engineering, training program design, customer support operations (L3)

## Old Technical Skills

__Programming Languages:__ C, C++, XcalableMP, OpenACC, Java

__Infrastructure & DevOps:__ Azure Pipelines

__Containerization:__ Docker, Singularity

__Programming Models:__ MPI, MPI+OpenMP, PaRSEC, HPX, Legion(Regent), YML+XMP, Pegasus, TensorFlow

__Computational Packages:__ BLAS, LAPACK, ScaLAPACK

__Others:__ CMake, Makefile, Git, SQL

__Python Packages:__ Matplotlib, SQLite3, JSON, numpy, re, subprocess

__Software & Tools:__ MS Office, Latex

## Courses
`25 January - 8 February 2021 (1 d/week)`
__[ONLINE] Modern Scientific C++ @ MdlS/Idris__

`November - December 2020`
__[MOOC] Deep Learning (CNAM)__

`7 July - 9 September 2020 (2 h/week)`
__[ONLINE] Kokkos Lecture Series__

`18 December 2019`
__Introduction to machine learning in Python with Scikit-learn__

`4 - 5 July 2019`
__Introduction to Parallel Programming with HPX__

`12 - 14 June 2019`
__CEA-Riken Summer School - Mastering the Arm HPC ecosystem__

`23 - 24 April 2018`
__Parallel file systems and parallel IO libraries__

## Publications & Talks

### Technical reports

Q. Delamea, __J. Gurhem__, D. Brasseur, D. Diakite, E. Soubiran, F. Dewas, F. Lemaitre, J. Fonseca, M. Elflitty, L. Ziane Khodja, A. Louvion, Y. Kharouni, D. Dubuc, N. Gruel, W. Kirschenmann, "ArmoniK, A Fault-Tolerant General-Purpose Distributed Computing Framework For Massive Task-Based Workloads", Technical report, August, 2023. [link](https://www.amazon.com/ArmoniK-Fault-Tolerant-General-Purpose-Distributed-Task-Based/dp/B0D3BPQCRZ)

### Conference Articles

E. Tchaleu Ngankeu, Q. Delamea, __J. Gurhem__, W. Kirschenmann, F. Lemaitre and B. Lathuilière, "Efficient Parallel Enumeration of Disjoint Minimal Failure-Inducing Subsets", Euro-Par 2026: Parallel Processing, Lecture Notes in Computer Science, pp. 614–628, 2026. [link](https://doi.org/10.1007/978-3-032-35251-4_42)

Q. Delamea, J. Burman, __J. Gurhem__, M. Khairallah, W. Kirschenmann, F. Lemaitre and S. Vialle, "Cloud-Agnostic Serverless Platform for Fault-Tolerant Execution of Dynamic Task Graphs", 2025 IEEE Cloud Summit, Washington, DC, USA, June 26-27, 2025. [link](https://doi.org/10.1109/Cloud-Summit64795.2025.00014)

M. Vandromme, N. Hochart, S. G. Petiton, __J. Gurhem__, M. Tsuji and M. Sato, "Sequences of Distributed Matrix-Vector Product for Very Large and Very Sparse Irregular Matrices", SC24-W: Workshops of the International Conference for High Performance Computing, Networking, Storage and Analysis, Atlanta, GA, USA, 2024. [link](https://doi.org/10.1109/SCW63240.2024.00217)

M. Vandromme, __J. Gurhem__, M. Tsuji, S. G. Petiton, and M. Sato, "Scaling the PageRank Algorithm for Very Large Graphs on the Fugaku Supercomputer", Computational Science - ICCS 2022 - 22nd International Conference, London, UK, June 21-23, 2022. [link](https://doi.org/10.1007/978-3-031-08751-6_28)

__J. Gurhem__, H. Calandra and S. G. Petiton, "Parallel and Distributed Task-Based Kirchhoff Seismic Pre-Stack Depth Migration Application", in 20th International Symposium on Parallel and Distributed Computing (ISPDC 2021), Cluj-Napoca, Romania. [link](https://doi.org/10.1109/ispdc52870.2021.9521599)

__J. Gurhem__, M. Vandromme, M. Tsuji, S. G. Petiton, and M. Sato, "Sequences of Sparse Matrix-Vector Multiplication on Fugaku’s A64FX processors", EAHPC-2021 - Embracing Arm for High Performance Computing Workshop. [link](https://doi.org/10.1109/Cluster48925.2021.00111)

__J. Gurhem__ and S. G. Petiton, “A current task-based programming paradigms analysis”, in Computational Science – ICCS 2020, V. V. Krzhizhanovskaya, G. Závodszky, M. H. Lees, J. J. Dongarra, P. M. A. Sloot, S. Brissos, and J. Teixeira, Eds., Cham: Springer International Publishing, 2020, pp. 203–216, ISBN: 978-3-030-50426-7. [link](https://doi.org/10.1007/978-3-030-50426-7_16)

__J. Gurhem__, M. Tsuji, S. G. Petiton, and M. Sato, "Distributed and Parallel Programming Paradigms on the K computer and a Cluster", in Proceedings of the International Conference on High Performance Computing in Asia-Pacific Region, ser. HPC Asia 2019, Guangzhou, China: ACM, 2019, pp. 9–17, ISBN: 978-1-4503-6632-8. [link](https://dl.acm.org/citation.cfm?id=3293330)

### Extended Abstracts

__J. Gurhem__, H. Calandra and S. G. Petiton, "Task-Based Sparse Matrix Vector Product and Kirchhoff Migration", 2021 Oil & Gas HPC Conference

### Magazine Articles

__J. Gurhem__, F. Lemaitre, "Notre Load Balancer Rust en production : le Bon, la Brute, et l’Async", Programmez!, n°277, September 2026. [link](https://www.programmez.com/magazine/article/notre-load-balancer-rust-en-production-le-bon-la-brute-et-lasync)

### Talks

__J. Gurhem__, F. Lemaitre, "Notre Load Balancer Rust en production : le Bon, la Brute, et l’Async", Rust Paris 2026, June 9, 2026, Paris, France.

__J. Gurhem__, W.Kirschenmann, "ArmoniK : une solution open source pour l’orchestration et la distribution de calculs", COMPAS 2025 Conférence francophone d’informatique en Parallélisme, Architecture et Système, June 24-27, 2025, Bordeaux, France.

__J. Gurhem__, "ArmoniK: Simplifying Access to Performance at Scale", DP2E-AI 2025 - 1st International Workshop on Distributed and Parallel Programming for Extreme-scale AI, June 16-17, 2025, Paris, France.

__J. Gurhem__, "ArmoniK: un orchestrateur de calculs open source", Workshop CSMA Juniors 2025, May 14-16, 2025, Toulouse, France.

S. G. Petiton, __J. Gurhem__, H. Calandra, "A Taxonomy of Distributed and Parallel Languages for High Performance Tasks-Based Multilevel Computing", SIAM Conference on Parallel Processing for Scientific Computing, February 2020, Seattle, U.S.

__J. Gurhem__, "Distributed and Parallel Programming using Graphs of Tasks with a Scheduler Optimizing Data Migrations", PhD Day 2019 at Maison de la Simulation, June 2019, Saclay, France.

__J. Gurhem__, "Programming Paradigm and Language Candidates for Extreme Scale Distributed and Parallel Computing", MATHIAS 2018 Computational Science Engineering & Data Science by
TOTAL, Oct 2018, Serris, Paris, France.

__J. Gurhem__, "Distributed and Parallel Dense Block Linear Algebra using YML and XMP", First French-Japanese-German on Programming and Computing for Exascale and Beyond, Embassy of France in Tokyo, April 2017, Tokyo, Japan.

## Languages

__French:__ Native language

__English:__ Fluent (C1)

## Extra-Curricular

Active technology watch across software engineering, distributed systems, and AI — with a current focus on agentic AI frameworks and AI-assisted development tools, exploring their application to accelerate product development and expand platform capabilities

Speaker at technical meetups and conferences (Rust Paris, COMPAS, IEEE Cloud Summit, CSMA)

Reading (Fantasy, Science-Fiction)

