# dns-log-generator

**Language:** **English** | [Português (BR)](README.pt-BR.md)

Deterministic stochastic Python simulator for generating realistic benign DNS traffic in the native **ISC BIND 9** `query logging` format.

Developed as part of the Undergraduate Thesis (DCC/UFRR, Brazil) *"Detection of NXDOMAIN Flood Attacks in DNS Servers Using Isolation Forest"* (*Detecção de Ataques NXDOMAIN Flood em Servidores DNS Utilizando Isolation Forest*) to produce the **48-hour continuous baseline** (`89.17M` raw queries from `25,000` simulated clients). It can also be used independently for DNS anomaly detection research and resolver stress testing.

---

## Experiment Ecosystem

If you only want to **reproduce the thesis experiments and figures without generating ~12 GB of logs from scratch**, the pre-built dataset is already published on Kaggle:

| Component | Location | Recommended Use |
| :--- | :--- | :--- |
| **Complete Dataset (Kaggle)** | [kaioguilherme/dns-nxdomain-flood-benign-48h](https://www.kaggle.com/datasets/kaioguilherme/dns-nxdomain-flood-benign-48h) · DOI [`10.34740/KAGGLE/DSV/22300671`](https://doi.org/10.34740/KAGGLE/DSV/22300671) | Download `benigno_unificado.log` (`11.94 GB`), `ataques_unificados.log`, or `dns_eventos_estruturados_48h.csv.gz` directly. |
| **Detection Pipeline & Figures** | [Kaioguilherme1/nxdomain-flood-iforest-tcc](https://github.com/Kaioguilherme1/nxdomain-flood-iforest-tcc) | Train the *One-Class Isolation Forest*, run the *Nadler et al. (2019)* baseline comparison, and generate all thesis figures/tables. |
| **This Repository (`dns-log-generator`)** | Current source code | Reproduce or customize stochastic benign DNS `query log` generation in BIND 9 format from scratch. |

---

## Key Features

* **Scientific Determinism:** Controlled by a single global seed (`SEED = 129547711` in `config/config.py`), ensuring the exact same sequence of clients, IPs, ports, and queries across runs.
* **Population & Behavioral Profiles:** Emulates `25,000` clients in `10.0.0.0/16` distributed across 5 profiles (`config/profiles.yaml`: `student_user` 25%, `office_employee` 25%, `home_user` 25%, `casual_mobile_user` 20%, `devops_engineer` 5%), reproducing realistic circadian cycles (late night, transition, and business hours).
* **Realistic Domain & Record Distributions:** Uses **Cloudflare Radar** top-100 domain rankings (`datasets/`) with weighted random selection approximating **Zipf's Law**, plus empirical DNS record-type proportions (`A` 64.0%, `AAAA` 21.0%, `MX` 3.1%, `CNAME` 2.7%, `NS` 2.0%, `PTR` 2.0%, `TXT` 1.1%).
* **Configurable Operational Noise:** Emulates benign production imperfections (`2%` timeouts, `1%` resolution loops, `1%` cache denied, and per-profile `nxdomain_probability`).
* **Native ISC BIND 9 Format:** Outputs lines directly compatible with standard `query log` parsers (`DD-Mon-YYYY HH:MM:SS.mmm client @0x... IP#PORT (DOMAIN): query: DOMAIN IN QTYPE +E(0) (192.168.0.10)`).

---

## Repository Structure

```text
dns-log-generator/
├── config/
│   ├── config.py            # Global parameters (TOTAL_USERS, SIMULATION_HOURS, SEED)
│   ├── domain_list.json     # Weighted domain and subdomain list
│   └── profiles.yaml        # Behavioral profiles, active time windows, probabilities
├── core/
│   ├── log_formatter.py     # Exact ISC BIND 9 query log line formatter
│   ├── logger.py            # Log manager and rotation
│   ├── test_user.py         # Quick validation script for user behavior & determinism
│   ├── user.py              # Event state machine for each simulated client
│   ├── user_manager.py      # Deterministic client population instantiation
│   └── utils.py             # Probabilistic utilities (weighted selection)
├── datasets/                # Cloudflare Radar CSV samples + normalization script
├── test/
│   └── test_generator.py    # Automated test suite (pytest)
├── logs/                    # Output directory for generated logs (dns_events.log)
├── main.py                  # Simulation entry point (priority queue / heap)
└── requirements.txt         # Python dependencies (PyYAML, pytest)
```

---

## How to Run

### 1. Clone and install dependencies
```bash
git clone https://github.com/Kaioguilherme1/dns-log-generator.git
cd dns-log-generator

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Validate installation and determinism
```bash
pytest -v
python3 core/test_user.py
```

### 3. Generate DNS logs
* **Quick test (optional):** Before running the full 48h simulation (`~11.94 GB` / `~89M` lines), you can temporarily adjust `TOTAL_USERS` (e.g., `100`) and `SIMULATION_HOURS` (e.g., `1`) in `config/config.py`.
* **Official full execution (`TOTAL_USERS = 25000`, `SIMULATION_HOURS = 48`, `SEED = 129547711`):**
```bash
python3 main.py
```
Generated logs are written to `logs/dns_events.log` (with operational logs in `logs/system.log`).

---

## Integration with the Thesis Pipeline

Once you have downloaded the dataset from [Kaggle (`dns-nxdomain-flood-benign-48h`)](https://www.kaggle.com/datasets/kaioguilherme/dns-nxdomain-flood-benign-48h) (DOI [`10.34740/KAGGLE/DSV/22300671`](https://doi.org/10.34740/KAGGLE/DSV/22300671)) or generated `logs/dns_events.log` using this simulator, use **[nxdomain-flood-iforest-tcc](https://github.com/Kaioguilherme1/nxdomain-flood-iforest-tcc)** for 30s window feature extraction, *Isolation Forest* training, and full reproduction of all thesis figures and tables.

---

## How to Cite the Dataset

```bibtex
@misc{kaio_guilherme_ferraz_de_sousa_silva_2026,
  title     = {DNS NXDOMAIN Flood & Benign Traffic Dataset (48h)},
  url       = {https://www.kaggle.com/dsv/22300671},
  doi       = {10.34740/KAGGLE/DSV/22300671},
  publisher = {Kaggle},
  author    = {Kaio Guilherme Ferraz de Sousa Silva},
  year      = {2026}
}
```
