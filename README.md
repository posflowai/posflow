# PosFlow — Cloud GNSS Data Processing Platform

**[PosFlow](https://posflow.ai)** is a cloud geodetic and GNSS data processing platform built for surveyors, UAV photogrammetry teams, CORS operators, and geodesy researchers by **POSFLOW Geospatial Inc.**

**Website:** [posflow.ai](https://posflow.ai) · **API Docs:** [posflow.ai/docs/api](https://posflow.ai/docs/api) · **Published IGS Accuracy Study:** [posflow.ai/accuracy](https://posflow.ai/accuracy) · **Free RINEX Checker:** [posflow.ai/rinex-quality-checker](https://posflow.ai/rinex-quality-checker) · **Technical Guides (12 Languages):** [posflow.ai/news](https://posflow.ai/news)

## Core Modules

- **Flux (Format Conversion)** — Convert raw receiver logs (u-blox `.ubx`, Septentrio `.sbf`, Trimble `.t00/.t01/.t02/.t04/.dat/.rt17/.rt27`, Leica, Topcon `.tps`, Javad `.jps`, NovAtel OEM, BINEX, RTCM3, Hatanaka `.crx`) to standard RINEX 2, 3, or 4 (2.00–4.02) on PosFlow cloud servers after signing in ([Flux workspace](https://posflow.ai/flux)). The public converter panel ([GNSS to RINEX Converter](https://posflow.ai/gnss-rinex-converter)) converts between RINEX versions and compresses/decompresses Hatanaka files without an account.
- **Crux (Quality Control — Modern TEQC Alternative)** — Score RINEX 2, 3, and 4 observation files (0–100) across GPS, GLONASS, Galileo, BeiDou, and QZSS with completeness, multipath (MP1/MP2/MP5), cycle-slip, and SNR diagnostics (Fast, Flash, Full, and TEQC-compatible modes; Flash and Full modes convert RINEX 4 to RINEX 3 before analysing). Includes a free anonymous Quick Check. ([TEQC Alternative](https://posflow.ai/teqc-alternative) · [RINEX Quality Checker](https://posflow.ai/rinex-quality-checker))
- **Apex (Precise Positioning)** — Cloud static PPP, rover-base kinematic PPK, multi-station static network adjustment (`Apex Network I` & `Apex Network II`), and **Apex Duo** (solved and compared by two independent processing engines). Kinematic PPP, static PPK, and static-start PPK are published but cannot be started yet. Opens with Pro-level access (Pro, Business, or Enterprise plan, or any credit pack); each run consumes credits. ([Online PPP Service](https://posflow.ai/online-ppp-service) · [Published IGS Study](https://posflow.ai/accuracy))
- **Axis (Coordinate Transformation)** — Traceable single-point and batch transformations across WGS84, CGCS2000, ITRF2008/2014/2020, ETRS89, NAD83, UTM, Gauss-Krüger, EGM96/EGM2008 geoid models, and EPSG codes with epoch and optional velocity propagation. ([Coordinate Converter](https://posflow.ai/coordinate-converter))

## Developer Ecosystem

- **REST API & Webhooks:** [posflow.ai/docs/api](https://posflow.ai/docs/api)
- **TypeScript / JavaScript SDK:** `@posflow/sdk`
- **Python SDK:** `posflow`
- **Model Context Protocol Server:** `@posflow/mcp-server` (10 geodetic tools, 3 MCP resources, 3 domain prompts, `stdio` & streamable HTTP transports)
- **Machine-Readable Specs for AI Agents:** [llms.txt](https://posflow.ai/llms.txt) · [pricing.md](https://posflow.ai/pricing.md)

---

[Website](https://posflow.ai) · [Products](https://posflow.ai/products) · [Pricing](https://posflow.ai/pricing) · [Documentation](https://posflow.ai/docs) · [Accuracy Benchmark](https://posflow.ai/accuracy) · [About](https://posflow.ai/about) · [X (@posflowai)](https://x.com/posflowai)
