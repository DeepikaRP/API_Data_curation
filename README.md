### Methodology: Retrieving Gene Transcript and Domain Genomic Features via Ensembl REST API

This document outlines the programmatic approach used to map standard gene symbols to genomic coordinate metadata, transcript characteristics, and protein domain footprints (Pfam and InterPro annotations) using the official Ensembl REST API suite.

---

### Workflow Overview
The data collection pipeline operates sequentially through the following logical steps:

```
[Gene Name (e.g., BRCA1)] 
       │
       ▼ (Ensembl xrefs Endpoint)
[Ensembl Gene ID (ENSG...)]
       │
       ▼ (Ensembl Lookup Endpoint)
[Gene Metadata & Canonical Transcript Verification]
       │
       ▼ (Ensembl Overlap Endpoint via Translation ID)
[Protein Domain Footprints (Pfam / InterPro)]
       │
       ▼ (Ensembl Map Endpoint)
[Domain Genomic Coordinates Mapping]
       │
       ▼
[Unified CSV Export (set1.csv)]
```

---

### Technical Deep Dive by Phase

* **Phase 1: Finding Ensembl IDs**
  We take the list of standard gene names and find their corresponding stable Ensembl gene identifiers.

* **Phase 2: Identifying the Main Transcript**
  We look up each gene's information to find its representative canonical transcript, overall length, and structural details.

* **Phase 3: Finding Protein Domains**
  Using the main protein sequence translation, we retrieve all associated functional domains like Pfam and InterPro families.

* **Phase 4: Mapping Domains to Genome Coordinates**
  We translate the relative protein domain boundaries back into real genomic start and end coordinates on the chromosomes.

* **Phase 5: Saving the Results**
  Finally, we gather all these structural, transcript, and domain properties together and save them into a neat CSV file.
