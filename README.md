# Alen Trgovcevic

I run a lab’s operations, manage its data and build the software it runs on. Laboratory & research data manager at Aarhus University: lab operations, research data and the software they run on — four apps in production, lab systems, ML/CV pipelines and HPC bioinformatics, designed, built and operated end to end.

**~70**-person section, run day to day · **50M DKK** consortium coordinated · **4** in-house lab systems · **4** apps in production

Portfolio: [alentrgovcevic.github.io](https://alentrgovcevic.github.io/) · [LinkedIn](https://www.linkedin.com/in/alen-trgovcevic/) · [ORCID 0000-0001-7709-6803](https://orcid.org/0000-0001-7709-6803)

Most project links go to a public architecture overview (stack, design and engineering decisions)

---

### Products & mobile apps
Four in production. TankBilligt, Bliv Klar and LabCompanion on both stores, Lynkort on iOS.

| Project | What it is | Stack | Status |
|---|---|---|---|
| [TankBilligt](https://github.com/alentrgovcevic/TankBilligt-overview) · [App Store](https://apps.apple.com/dk/app/tankbilligt-benzinpriser/id6757086573) · [Google Play](https://play.google.com/store/apps/details?id=dk.tankbilligt.android) | Denmark's cheapest-fuel app — 2,000+ users. iOS + Android + a Node/TS backend with server-side IAP validation and cron price-scraping. | SwiftUI · Compose · Express/TS · PostgreSQL | Production |
| [Bliv Klar](https://github.com/alentrgovcevic/BlivKlar) · [App Store](https://apps.apple.com/dk/app/bliv-klar-indf%C3%B8dsretspr%C3%B8ven/id6758513536) · [Google Play](https://play.google.com/store/apps/details?id=dk.atproductions.blivklar) | Danish citizenship exam prep on iOS, Android and web — the web flow takes real money through Stripe, with the receipt, right-of-withdrawal and terms pages Danish consumer law requires. | SwiftUI · Compose · Play Billing · Stripe/PHP | Production |
| [Lynkort](https://github.com/alentrgovcevic/Lynkort) · [App Store](https://apps.apple.com/dk/app/lynkort-flashcards/id6760855261) | Danish flashcards with a Leitner spaced-repetition engine, lock-screen widget, and zero external dependencies. Live on iOS; the Android build is unreleased. | SwiftUI · SwiftData · CloudKit | App Store |
| [LabCompanion](https://github.com/alentrgovcevic/LabCompanion-overview) · [App Store](https://apps.apple.com/dk/app/labcompanion-lab-calculator/id6770509131) · [Google Play](https://play.google.com/store/apps/details?id=dk.ATproductions.labcompanion) | Lab calculators and protocol timers for bench scientists, on iOS and Android — Lock Screen Live Activities and iCloud sync on iOS. | SwiftUI · ActivityKit · CloudKit · Compose · Play Billing | Production |

### Lab systems & infrastructure
What a plant molecular biology section runs on, and what is being built next: its software, made in-house, and its growth facilities.

| Project | What it is | Stack | Status |
|---|---|---|---|
| Lab server · [code (MIT template)](https://github.com/alentrgovcevic/lab_server_template) · [OpenCloning fix (merged)](https://github.com/OpenCloning/OpenCloning_backend/pull/537) | The section’s shared website for lab work, built with the people who use it. One place to find any of the section’s 5,900+ plasmids and plan the next experiment: check a clone against its sequencing result, design primers, plan an assembly, search with BLAST, browse a genome. It also hosts the RNA-seq results pages, with access set per dataset, and when someone leaves, their work passes to their supervisor instead of disappearing. Eight releases so far, many of them shaped by colleagues’ wish lists. Along the way, a fix I wrote for the open-source cloning tool OpenCloning was merged upstream. The lab’s instance is internal; the code is public as a reusable template. | FastAPI · SQLite · Docker · Caddy · Biopython | In service |
| Sequencing databases | The group’s own sequencing experiments, together with partners’ studies and public data, gathered into one place per organism, so a new question can be checked against earlier studies instead of starting from scratch. Barley and Lotus RNA-seq, each with a register of where the studies came from and a results page researchers can explore themselves. Plus a pipeline for bacterial genomes, checked against earlier results before it is trusted. | gwf · SLURM · STAR · DESeq2 · CheckM | In progress |
| [FileMaker LIMS + BREEDOME extension](https://github.com/alentrgovcevic/BREEDOME_LIMS) · [BREEDOME project](https://projects.au.dk/breedome) | The section’s lab records system: ordering, primers, constructs and strains, plants and seeds. Four separate FileMaker databases that have run for years, being merged into one with shared people, projects and permissions; reports are planned on top. On the same system, the BREEDOME extension is being built for three partner institutes in a shared genome-editing facility, to follow each customer order from submission to delivery, with each institute’s records kept separate. Next: a web portal where customers place their orders. | FileMaker · RBAC · WebDirect | In build |
| Greenhouse & growth facilities | Operational responsibility for plant growth facilities: a university research greenhouse with ten climate-controlled rooms under production-grade LED lighting the research plants depend on, plus growth rooms and six growth chambers in two other buildings. When the lighting vendor went bankrupt and stopped answering, I mapped its software, found a way to make the system fully serve us without the vendor, and am now working on making it fully ours. And because the lighting system cannot tell anyone when a room goes dark, a machine of our own now watches it and sends a notification when something is wrong. | Python · LoRaWAN · Climate control · Monitoring | In service |

### AI & automation
On-prem LLMs, local-first pipelines, autonomous agents — and the tooling around them.

| Project | What it is | Stack | Status |
|---|---|---|---|
| [labRAG](https://github.com/alentrgovcevic/labRAG-overview) · [code](https://github.com/alentrgovcevic/labrag-portable) | A fully offline RAG assistant over lab protocols and safety documents — no cloud LLM ever sees the data. It cites a source on every answer, and says a protocol is not in the indexed set rather than inventing one. | Ollama · Python · local embeddings | Production |
| [Photo Pipeline](https://github.com/alentrgovcevic/PhotoPipeline) | A photographer's cull-to-stock automation: RAW culling, a three-axis local-AI scorer, and multi-agency submission. | OpenCV · Ollama · NIMA | Production |
| [cmdlog](https://github.com/alentrgovcevic/claude-code-cmdlog) | Reads Claude Code’s own session transcripts and builds one local page of every command the agent ran — by day and repository, with its output and a search over it. No hook, no daemon, no dependencies. | Python · SQLite FTS5 · stdlib-only · MIT | Open source |
| [Marketing Agent](https://github.com/alentrgovcevic/MarketingAgent) | Autonomous social-content pipeline designed to give retired hardware new life — data → generation → media → posting. | Docker · Gemini · Playwright · moviepy | Concept |

### Bioinformatics & scientific computing
HPC pipelines and rigorous, reproducible analysis.

| Project | What it is | Stack | Status |
|---|---|---|---|
| [genome-decoded](https://github.com/alentrgovcevic/genome-decoded) · [demo report](https://alentrgovcevic.github.io/genome-decoded/) | Turns a consumer DNA download into a readable, honest report — ancestry, drug response, HLA type, polygenic scores and ClinVar variants — without the genome leaving your machine. On NA12878: HLA 10 of 10 alleles; drug-gene calls exactly match the CDC GeT-RM consensus for 10 of 12 genes, the other two in part. | Snakemake · Beagle · PharmCAT · SLURM · MIT | Open source |
| [PhenoVision](https://github.com/alentrgovcevic/PhenoVision-overview) | A CV pipeline turning messy lab photos into publication-grade plant phenotype data with YOLOv8/11 + geometry. | YOLOv8/11 · OpenCV · skan | Production |
| [WA Pipelines](https://github.com/alentrgovcevic/WA_pipelines-overview) | HPC shotgun metagenomics of the wheat rhizoplane microbiome — gwf/SLURM, dual host-reference removal, Kraken2 + HUMAnN3. | gwf · SLURM · Kraken2 · R | Production |
| [Barley Root RNA-seq](https://github.com/alentrgovcevic/barley_root_rnaseq) | RNA-seq differential expression testing whether transgenes alter the barley root response to AMF — STAR + DESeq2 interaction model. | STAR · DESeq2 · R | Production |

### Independent research
Done on my own time: questions I wanted answered, and the data to answer them.

| Project | What it is | Stack | Status |
|---|---|---|---|
| parcel-pipeline | Denmark publishes the outline of every farm field and the crop declared on it each year, free and with no conditions on use. Paired with free Sentinel satellite imagery, that is a nationwide labelled dataset few countries have. The goal: a satellite time series for every field, as a base for learning crop classification and for sharing data and results with researchers. The field data is loaded; the satellite side is being built one tile at a time. | Python · PostGIS · Sentinel-1/2 · STAC | In progress |
| dmi-capture | The Danish Meteorological Institute publishes storm-surge forecasts but keeps only a day or two of them, so nobody can look back and ask how good they were. The idea: capture every forecast as it is issued, build the history nobody else keeps, and score the forecasts against what the tide gauges actually measured, with DMI’s scientists answering questions about the data along the way. | Python · scheduling · forecast verification | Ongoing |
| aurora-watch | Can a model tell aurora from cloud in an all-sky camera’s night images? The goal is a classifier trained on frames from an external camera network. The first step is the unglamorous one: checking whether two people even agree on the labels, because a model can only be as good as what it learns from. | Python · computer vision · inter-rater statistics | Research |

### Systems & security

| Project | What it is | Stack | Status |
|---|---|---|---|
| [Cybersecurity Toolkit](https://github.com/alentrgovcevic/CybersecurityToolkit) | Password entropy analyzer with privacy-preserving HIBP k-anonymity breach checks, plus a class-based port scanner. | Python · SHA-256 · HIBP | Toolkit |

### Publications
- **Signatures of Antagonistic Pleiotropy in a Bacterial Flagellin Epitope** — Cell Host & Microbe, 2021 — [10.1016/j.chom.2021.02.006](https://doi.org/10.1016/j.chom.2021.02.006)
- **A Conserved Juxtamembrane Motif in Plant NFR5 Receptors** — PNAS, 2021 — [10.1073/pnas.2101526118](https://doi.org/10.1073/pnas.2101526118)

---

Native mobile · production backends · payments and consumer-law compliance · ML/CV · offline LLM/RAG · lab infrastructure · HPC bioinformatics · laboratory data architecture.

[alen.trgovcevic@gmail.com](mailto:alen.trgovcevic@gmail.com) · AT Productions (CVR 46159640)
