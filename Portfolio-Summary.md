# Quantifying the Privacy Tax: Performance Trade-offs of BFV-Based Searchable Encryption in Cloud Storage

Researched and engineered a cloud search engine executing Disjunctive Normal Form (DNF) boolean queries via Leveled Fully Homomorphic Encryption (LFHE). Quantified the "privacy tax" through extensive performance benchmarking across dataset sizes and query conjunction depths.

- Implemented a three-layer hybrid cryptographic architecture: BFV via TenSEAL for data in-use, AES-128 (Fernet) for data at-rest, and TLS/HTTPS via Nginx reverse proxy for data in-transit.
- Provisioned memory-optimized AWS EC2 infrastructure (`r6i.xlarge`, 32 GiB RAM) using Terraform, featuring automated deployment orchestration via shell scripting and dynamic DNS integration.
- Built an asynchronous FastAPI backend performing homomorphic sparse matrix-vector dot products under zero-trust assumptions, paired with an interactive Streamlit user dashboard.
- Achieved 100% test coverage using Pytest, complete with automated RAM monitoring via `psutil` enforcing safety thresholds.