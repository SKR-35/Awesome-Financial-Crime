![Awesome](https://img.shields.io/badge/Awesome-List-6F42C1?logo=awesomelists&logoColor=white)
[![CI - Link Check](https://img.shields.io/github/actions/workflow/status/SKR-35/Awesome-Financial-Crime/link-check.yml?branch=master&label=CI%20-%20Link%20Check&logo=githubactions&logoColor=white)](https://github.com/SKR-35/Awesome-Financial-Crime/actions/workflows/link-check.yml)

# Awesome Financial Crime

A curated list of Financial Crime Compliance (FCC) resources: transaction monitoring, trade surveillance, e-comms surveillance, fraud detection, case management, sanctions screening, KYC/KYB, graph analytics, datasets, regulations and more.

Financial crime spans AML/CFT, sanctions, AB&C, market abuse, fraud and investigative tooling. This list aims to be practical, vendor-neutral and signal-rich.

## Table of Contents

- [Vendor / Commercial Platforms](#vendor--commercial-platforms)
- [Transaction Monitoring (AML)](#transaction-monitoring-aml)
- [Trade Surveillance (Market Abuse)](#trade-surveillance-market-abuse)
- [E-Comms / Conduct Surveillance](#e-comms--conduct-surveillance)
- [Fraud Detection](#fraud-detection)
- [Sanctions & Screening](#sanctions--screening)
- [KYC / KYB / Customer Risk](#kyc--kyb--customer-risk)
- [Beneficial Ownership (UBO) & Corporate Transparency](#beneficial-ownership-ubo--corporate-transparency)
- [Adverse Media & Negative News Screening](#adverse-media--negative-news-screening)
- [Case Management & Investigation](#case-management--investigation)
- [Graph & Link Analysis](#graph--link-analysis)
- [Graph Machine Learning](#graph-machine-learning)
- [Entity Resolution & Master Data](#entity-resolution--master-data)
- [Data Ingestion, ETL & Quality](#data-ingestion-etl--quality)
- [Synthetic Data & Simulators](#synthetic-data--simulators)
- [MLOps, Monitoring & Drift Detection](#mlops-monitoring--drift-detection)
- [Feature Engineering & Feature Store](#feature-engineering--feature-store)
- [Explainability & Model Risk](#explainability--model-risk)
- [Benchmarks & Datasets](#benchmarks--datasets)
- [Certifications](#certifications)
- [Courses & Training](#courses--training)
- [Interview Preparation](#interview-preparation)
- [Books](#books)
- [Podcasts](#podcasts)
- [Documentaries, Movies & TV Series](#documentaries-movies--tv-series)
- [Typologies](#typologies)
- [Regulations, Standards & Guidance](#regulations-standards--guidance)

## Vendor / Commercial Platforms

Commercial tools are useful for discovery:

- Oracle Financial Crime and Compliance Management (FCCM) Solutions - Enterprise AML transaction monitoring/Mantas & case mgmt. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.oracle.com/financial-services/aml-financial-crime-compliance/)

- NICE Actimize - Cross-domain FCC suite (AML, fraud, trade/e-comms). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.niceactimize.com/)

- SAS AML / Fraud - Analytics-driven FCC platform. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.sas.com/en_us/home.html) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/sassoftware)

- SymphonyAI NetReveal - AML, fraud and KYC risk. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.symphonyai.com/financial-services/netreveal-transaction-monitoring/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/symphonyai-accelerate)

- Quantexa - Entity resolution & network analytics.	[![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.quantexa.com/)

- Featurespace - Adaptive behavioral fraud analytics. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.featurespace.com/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/Featurespace)

- Behavox / Shield / Smarsh - E-comms surveillance stacks. [![Website](https://img.shields.io/badge/Website-Behavox-2F80ED)](https://www.behavox.com/) [![Website](https://img.shields.io/badge/Website-Shield-2F80ED)](https://www.shieldfc.com/) [![Website](https://img.shields.io/badge/Website-Smarsh-2F80ED)](https://www.smarsh.com/) [![Code](https://img.shields.io/badge/Code-Smarsh-2DA44E)](https://github.com/smarsh)

- Solidus / ACA / QuestDB - Trade surveillance. [![Website](https://img.shields.io/badge/Website-Solidus-2F80ED)](https://www.soliduslabs.com/solutions/trade-surveillance) [![Website](https://img.shields.io/badge/Website-ACA-2F80ED)](https://www.acaglobal.com/technology/surveillance-monitoring/market-abuse-surveillance/) [![Website](https://img.shields.io/badge/Website-QuestDB-2F80ED)](https://questdb.com/glossary/real-time-trade-surveillance/) [![Code](https://img.shields.io/badge/Code-QuestDB-2DA44E)](https://github.com/questdb)
	
- Elliptic - Wallet & transaction screening for AML compliance. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.elliptic.co/solutions/screening)
	
- AI DECISIONS - Multi-chain wallet screening API (Ethereum, Bitcoin, Tron, Base, Arbitrum, Gnosis): sanctions, mixer exposure, risk tier; free tier and a free public checker. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://aidecisions.ai)

- FreezeRadar - Wallet risk checker for freezeable assets (USDT/USDC/PAXG issuer blacklist, sanctions exposure, live freeze/release activity). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://freezeradar.com)

- SanctionsKit - Sanctions screening API and review dashboard for checking people and companies, with source-linked results. Free synthetic sandbox; paid production screening. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.sanctionskit.com/product/api) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/SanctionsKit)

- CPT Engineering Company Due Diligence Check - Pay-per-check US company screen: state registry match and status (CO, CT, NY, OR, PA, TX), active UCC and government liens (CO, CT, OR), OFAC SDN/consolidated and SAM.gov exclusion screens; no personal data returned. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/cpt_engineering/company-due-diligence-check)

- HullCipher - Sanctioned ships on a live map: what each list calls a ship beside what it broadcasts on AIS, with dated name, MMSI and flag changes, silences, restricted port calls and meetings at sea. Free to browse; paid plans from $50/month. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://hullcipher.com)

- Gangway AIS - Vessel data API for checking what a vessel has done: recorded track, port calls and whether her IMO number is on official sanctions lists. Information, not a compliance determination. Documentation is open to read; API access is agreed with each client. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://gangwayais.com/docs/)

- Nasdaq SMARTS - Trade and market surveillance platform for detecting market manipulation, suspicious trading patterns and cross-market misconduct across multiple asset classes. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.nasdaq.com/products/fintech/surveillance/trade-surveillance)

- Screen100 - Sanctions screening for people and companies against the OFAC and UN Security Council lists, with a 0 to 100 match score and a cited source entry for each hit; free plan with 50 screens a month and API access. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.screen100.com/)

- Whatoblock - IP threat intelligence from a honeypot network. A lookup shows whether an address was observed as a residential or datacenter proxy exit, a Tor exit or a scanner, a network-level signal used in fraud and account-takeover checks; free plan with 5 lookups a day. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://whatoblock.com/)

- secuveri - Swiss identity verification and AML screening API (SECO, EU, UN, OFAC, UK sanctions lists and PEP), with signed results. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://secuveri.com)

- Iris - Crypto tracing for investigators: from a wallet or a transaction, follows the funds through swaps, bridges and mixers to the wallet or service holding them today, and says whether they can still be frozen; covers Bitcoin, Ethereum and EVM chains, Solana and Tron, with case reports and a drafted freeze request. Free plan with 10 analyses and 2 traces; paid plans from $49/month. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://iriscan.app)
- [Hadj Studio Sentinel Quant Compliance OS](https://hadjsaidaissa8-ctrl.github.io/hadj-studio-automation-kit/) - Self-hosted SEC 17a-4, MiFID II RTS 6, and EU DORA compliance and trade-surveillance OS with PostgreSQL 16 WORM audit chains, FORCE RLS ethical walls, and FastAPI wash-trade verification (Commercial).

## Transaction Monitoring (AML)

- Apache Flink - Streaming engine for real-time TM pipelines. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/apache/flink)
	
- Drools - Business rules engine suitable for deterministic AML transaction-monitoring scenarios and rule-based alerting. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/kiegroup/drools)

- Apache Kafka - Event streaming platform for high-volume transaction ingestion and near-real-time monitoring pipelines. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/apache/kafka)

- Apache Spark - Distributed processing framework for large-scale transaction monitoring, feature engineering and batch detection. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/apache/spark)

## Trade Surveillance (Market Abuse)

- TimescaleDB - Time-series SQL for order book analytics. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/timescale/timescaledb)
	
- QuestDB - High-performance time-series database suitable for market data, order-book and surveillance analytics. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/questdb/questdb)

- Apache Kafka - Streaming infrastructure for market-data and order-event ingestion. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/apache/kafka)

- Polars - High-performance dataframe library useful for large-scale order and trade surveillance analytics. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/pola-rs/polars)

## E-Comms / Conduct Surveillance

- spaCy / Hugging Face - NLP pipelines for policy violations, collusion cues. [![Code](https://img.shields.io/badge/Code-spaCy-2DA44E)](https://github.com/explosion/spaCy) [![Code](https://img.shields.io/badge/Code-HuggingFace-2DA44E)](https://github.com/huggingface)

- Sentence Transformers - Text embedding and semantic similarity models useful for contextual communication analysis, suspicious message retrieval and conduct surveillance. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/UKPLab/sentence-transformers)

- Microsoft Presidio - Sensitive information detection and anonymization toolkit useful for identifying potential information leakage and protecting personal data in communication surveillance workflows. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/microsoft/presidio)

## Fraud Detection

- PyOD - Outlier detection toolbox for fraud features. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/yzhao062/pyod)

- River - Online ML for streaming fraud detection. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://riverml.xyz/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/online-ml/river)

- XGBoost / LightGBM - Gradient boosting baselines for tabular fraud. [![Code](https://img.shields.io/badge/Code-XGBoost-2DA44E)](https://github.com/dmlc/xgboost) [![Code](https://img.shields.io/badge/Code-LightGBM-2DA44E)](https://github.com/microsoft/LightGBM)

- Darts - Time-series forecasting and anomaly detection toolkit useful for identifying unusual transaction patterns and behavioral changes. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/unit8co/darts)

- BinAPI24 - BIN lookup API: a card's issuing bank, country, brand, type and prepaid flag from its first 6 to 8 digits. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://binapi24.com/)

- PCI DSS Script Inventory MCP - Open-source Node.js stdio and Streamable HTTP MCP server auditing e-commerce checkout pages for unauthorized third-party skimming scripts/trackers, missing SRI hashes, weak Content-Security-Policy headers, and EOL packages under PCI DSS v4.0.1 Req 6.4.3, 11.6.1, and 12.3.4; runs offline with a free browser sandbox. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://tryouraitools.com/tools/pci-dss-script-auditor/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/xiaomo945/pci-dss-script-inventory-mcp)

- [Supplier Payment Gate](https://github.com/scaleituk-star/supplier-payment-gate) - Local open-source check for supplier bank-detail change fraud before payment, with PAY, HOLD and DO-NOT-PAY verdicts, callback and Confirmation of Payee evidence binding, and a pasted-message check that never returns PAY.

- fraud-eval - Toolkit for evaluating fraud detectors under selective and delayed labels, with counterfactual estimators and attack packs for LLM-based detectors. Pure Python, MIT. ![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/RishabhPande/fraud-eval)

- tirreno - Open-source, self-hosted framework that scores accounts from event data with a rule engine, for detecting online fraud, abuse, account takeover, and fake accounts. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.tirreno.com/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/tirrenotechnologies/tirreno)

## Sanctions & Screening

- OpenSanctions - Sanctions & PEPs knowledge graph + entity data pipelines. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.opensanctions.org/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/opensanctions/opensanctions)

- FuzzyWuzzy / RapidFuzz - Name-matching baseline. [![Code](https://img.shields.io/badge/Code-FuzzyWuzzy-2DA44E)](https://github.com/seatgeek/fuzzywuzzy) [![Code](https://img.shields.io/badge/Code-RapidFuzz-2DA44E)](https://github.com/rapidfuzz/RapidFuzz)

- OFAC SDN & Consolidated Lists - Official lists + update cadence, formats. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://sanctionslist.ofac.treas.gov/Home/ConsolidatedList)

- EU Sanctions Screen - Name, alias and ID screening against the EU Consolidated Financial Sanctions List (DG FISMA), with exact and fuzzy "possible match" results and the list publication date on each record; Apify Actor, pay-per-event (Apify free credits apply), MIT-licensed code. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/itulo/eu-sanctions-screen) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/tools/eu-sanctions-screen)

- Moov Watchman - Open-source sanctions and watchlist screening (OFAC SDN, US CSL, EU, UK and more) with fuzzy name matching, offered as an HTTP API, Go library and Docker image. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://moov-io.github.io/watchman/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/moov-io/watchman)

- OfacMatch - Open-source OFAC SDN name screening with an explanation for every potential match; browser CSV screening with an audit file, self-hosted REST API, Python and .NET clients. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://krunalsolanki.github.io/ofac-match/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/krunalsolanki/ofac-match)

- watchlist-diff - Dated log of OFAC SDN/Non-SDN list changes converted into regression fixtures (new aliases, transliterations, native-script forms) for name-matching and screening systems. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/RishabhPande/watchlist-diff)

- Firecrawl Alexandria Sanctions & Compliance - Search the OFAC, UN Security Council, UK FCDO and EU sanctions lists through one Firecrawl API key, over MCP, CLI or API, billed per call in Firecrawl credits. [![Website](https://img.shields.io/badge/Website-Sanctions%20%26%20Compliance-2F80ED)](https://alexandria.firecrawl.dev/benchmarks/sanctions-compliance) [![Website](https://img.shields.io/badge/Website-Firecrawl%20Alexandria-2F80ED)](https://alexandria.firecrawl.dev/)

- XMRList AML Check - Free crypto address screening against the OFAC SDN list and the USDT/USDC issuer freeze lists, with direct exposure to flagged addresses, for TRC20, ERC20, BSC and Base; no signup. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://xmrlist.com/tools/aml-check)

- Open Blockchain AML - Python toolkit for checking wallet addresses against OFAC, EU and UK sanctions lists and reviewing direct counterparties. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/randomfish-svg/Open-Blockchain-AML)

- Sipiteno OFAC Sanctions Screening - Pay-per-call OFAC name screen that an AI agent can run before it pays a counterparty, $0.005 per call via x402 (USDC on Base), no API key or signup; a free preview returns the same result with charged:false. Also available as a remote MCP tool. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://sipiteno.com/sanctions-screening-api) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/Sipi-bot/sipiteno-mcp)

- Data and APIs Sanctions Screening - REST API for name screening against the OFAC, UN, EU and UK sanctions lists and politically exposed persons (PEPs), with fuzzy matching; API key, free plan and paid plans. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://dataandapis.com/apis/sanctions)

- sanctions-screen-lite - Small dependency-free Node.js library and CLI that downloads the official EU Consolidated Financial Sanctions List, UK Sanctions List and OFAC SDN files (plus a UN Security Council loader) and fuzzy-matches names across Latin, Cyrillic and Azerbaijani spellings, returning possible matches with list dates and source links; MIT-licensed, with a free web demo that does not store queries. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://loadexport.com/sanctions-check) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/ultratechai/sanctions-screen-lite)

- LEIE Search by NPI: What It Misses - Guide to the US HHS OIG exclusion list (LEIE) that counts how many records in the public download carry a provider number (NPI) and explains why a name search is also needed. Federal list only. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.9owls.com/guides/leie-search-by-npi/)
- Determination Data Statutory Risk Linter - Zero-upload screen against 56,037 sealed public-record statutory risk keys (US federal liens, debarment, OSHA/EPA/FDA enforcement, ERISA filings, UK insolvency) for counterparty due diligence; MCP server, CLI and API, hit/no-hit probe with one-time licensed packs. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://determinationdata.com/statutory-desk/?sku=DD-LINTER-149&gate=certificate&src=gh-pr-awesome-financial-crime) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/kolwqaj9-cpu/determinationdata-risk-desk)

## KYC / KYB / Customer Risk

- Great Expectations - Data quality gates for KYC feeds. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/great-expectations/great_expectations)
	
- OpenSanctions - Open-source sanctions, PEP and entity data useful for customer screening and risk assessment. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/opensanctions/opensanctions)

- Splink - Probabilistic entity resolution for customer deduplication and identity matching. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/moj-analytical-services/splink)

- RapidFuzz - Fast fuzzy string matching useful for names, aliases and customer-record comparison. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/rapidfuzz/RapidFuzz)
- china-usci - Offline checks of mainland China's 18-character USCI format, allowed characters and check digit; passing does not verify registration, creditworthiness or payment safety. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/zbl1998-sdjn/china-usci) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://currawongweb.com/verify/china-usci-checker/)

- UK Companies House KYB - Company-level UK lookups from the official Companies House API (user-supplied free key): status, SIC codes, filing deadlines, charges and insolvency, plus GLEIF LEI records and parent chains for any country; no officer or PSC data; Apify Actor, pay-per-event (Apify free credits apply), MIT-licensed code. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/itulo/uk-companies-house-kyb) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/tools/uk-companies-house-kyb)

- PRH Company Events - Daily Finnish Trade Register events (new companies, name changes, liquidations, bankruptcies) and Business ID watchlist diffs from PRH open data, with a Norwegian Brreg mode; Apify Actor, pay-per-event (Apify free credits apply), MIT-licensed code. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/itulo/prh-company-events) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/itulo/eu-nordic-open-data-mcp/tree/main/tools/prh-company-events)

- KYC Flows - Dated, screen-by-screen screenshots of end-user identity-verification (Didit) and embedded-wallet sign-up flows, captured with test accounts and no real IDs, with each vendor's public pricing. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.kycflows.com/kyc)

- SpainCompanyAPI - Spanish company KYB by tax ID (CIF/NIF): registry status derived from the BORME gazette with date and source, current directors, legal name and VIES checks, tax IDs revoked by the Tax Agency and EU/UN/OFAC sanctions screening; REST API with a free plan, MIT-licensed SDKs and MCP server. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://spaincompanyapi.com) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/abasmartinc/apiempresas-mcp)

- Company Enrichment by Domain (Apify) - Starts from a company's website: finds the company or VAT numbers it publishes in its legal notice, then checks them against EU VIES, GLEIF and the national registers of France, Norway, Finland, the Czech Republic, Switzerland and Poland, with the source of each fact. A site that publishes no number is not verified. Apify Actor, pay-per-event (Apify free credits apply). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/plainprobe/company-enrichment-by-domain)

- Kausate - Real-time KYB API connected to official company registers with global coverage, including reports, shareholders/UBO, financials, original filings with a timestamp and hash and monitoring webhooks. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://kausate.com)

- ProofAge - Identity (KYC) and age verification that checks an ID document from 190+ countries and a live selfie, with liveness detection and face matching, and sends the decision by signed webhook. Integrates through a hosted MCP server, in AI app builders such as Lovable and Bolt, or with server SDKs. SSO, audit logs and white labeling are included, along with a face blocklist, a device blocklist and duplicate detection. Pay as you go: $0.30 per identity verification, no monthly minimum, 500 free verifications. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://proofage.net) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/ProofAge)

- Crunchbase Company Scraper (Apify) - Unofficial scraper that returns Crunchbase organization profiles by URL (funding rounds, investors, industries, HQ location, employee range, operating status and rank) as structured JSON, for counterparty and KYB background checks. Apify Actor, pay-per-event (Apify free credits apply). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/johnvc/crunchbase-company-api)

- LinkedIn Company Scraper (Apify) - Unofficial scraper that returns public LinkedIn company pages by URL or company name (industry, company size, headquarters, locations, specialties and followers) as structured JSON, for KYB checks that a counterparty's stated profile matches its public footprint. Apify Actor, pay-per-event (Apify free credits apply). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/johnvc/linkedin-company-api)

- 86HC - Hong Kong corporate KYB lookup across 3.94M+ Companies Registry entities (Cap. 622) and 6M+ Business Registration records (Cap. 310): 8-digit BRN/UBI verification (IRS W-8BEN-E Foreign TIN), authentic ICRIS filing indexes (Form NAR1, NNC1, ND2A), 7-tier Hong Kong Judiciary litigation and compulsory winding-up records, and 32 statutory regulatory licence registers; free web search and zero-key trial, REST/OpenAPI 3.1.0, and MIT-licensed MCP server. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.86hc.com/en/due-diligence) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/86hc-compliance/hongkong-company-mcp)

- KontragentPro - Russian company and sole-trader KYB by tax ID (INN) or company name: registry status, financial statements, insolvency, enforcement proceedings and state contracts from official registers, plus sanctions-list matches from OpenSanctions, with the source named for each block; REST API with a free key and an MIT-licensed MCP server. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://kontragentpro.ru) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/kontragentpro/kontragentpro-mcp)

## Beneficial Ownership (UBO) & Corporate Transparency

Tools, datasets and standards for beneficial ownership identification, corporate structure analysis, ownership transparency and enhanced due diligence.

- Open Ownership - Beneficial ownership datasets and analytical resources supporting ownership transparency, corporate investigations and customer due diligence. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.openownership.org/) [![Website](https://img.shields.io/badge/Website-Datasets-2F80ED)](https://bods-data.openownership.org/)

- Beneficial Ownership Data Standard (BODS) - Open standard for collecting, structuring and exchanging machine-readable beneficial ownership and control information. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://standard.openownership.org/)

- OpenCorporates - Global company information platform supporting corporate identity verification, company registry research and corporate transparency investigations. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://opencorporates.com/)

- GLEIF (Global Legal Entity Identifier Foundation) - Open legal entity reference data and direct and ultimate accounting parent relationships useful for corporate structure analysis; does not directly identify natural-person beneficial owners. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.gleif.org/)

- Chief Index - Open US SEC corporate governance and executive provenance dataset covering 45,722 active and historical CIK/LEI issuers and 37,784 CEO tenures linked directly to Form 8-K, DEF 14A, and Form 4 filings, with an embeddable CEO scorecard tool. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://chiefindex.com/tools/ceo-scorecard) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/amosWeiskopf/chiefindex-ceo-benchmarks)

## Adverse Media & Negative News Screening

Tools and data sources for identifying financial crime risks through news monitoring, adverse media intelligence and customer due diligence.

- Dow Jones Factiva - Global news research platform providing access to licensed news sources, company information and historical media coverage for adverse media investigations and enhanced due diligence. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.dowjones.com/professional/factiva/)

- Dow Jones Risk & Compliance - Financial crime risk intelligence and screening solutions supporting adverse media checks, sanctions screening and customer due diligence. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.dowjones.com/professional/risk/)

- LSEG World-Check - Risk intelligence and adverse media screening for customer due diligence, financial crime investigations and ongoing monitoring. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.lseg.com/en/risk-intelligence/financial-crime-risk-management/adverse-media-screening)

- ComplyAdvantage - AI-assisted adverse media screening and negative news monitoring for AML compliance and customer risk assessment. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://complyadvantage.com/fincrime-risk-intelligence/negative-news-screening-tool/)

- GDELT Project - Open global news and event datasets suitable for investigative research, entity monitoring and NLP-based adverse media analysis. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.gdeltproject.org/)

- Google News Scraper (Apify) - Returns Google News results by query, date range and language (title, link, source, snippet and publication date) as structured JSON. Apify Actor, pay-per-event (Apify free credits apply). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://apify.com/johnvc/GoogleNewsAPI)

## Case Management & Investigation

- Kibana/Elasticsearch - Query, pivot and visualize alert context. [![Code](https://img.shields.io/badge/Code-Kibana-2DA44E)](https://github.com/elastic/kibana) [![Code](https://img.shields.io/badge/Code-Elasticsearch-2DA44E)](https://github.com/elastic/elasticsearch)

- OpenSearch - Elastic alternative for investigations. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/opensearch-project/OpenSearch)
	
- Apache Superset - Investigation dashboards. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/apache/superset)

- Casework - Apache-2.0 case-management developer preview for synthetic fraud and AML investigations, with evidence review, decision history and JSON exports. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://casework-live.sunshinevendetta.chatgpt.site) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/anshuman-pandey/casework)

## Graph & Link Analysis

- NetworkX - Graph feature engineering (centrality, motifs). [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/networkx/networkx)

- Neo4j - Labeled-property graph DB for rings & money-mules. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/neo4j/neo4j)

- Memgraph - Real-time graph with Cypher for streaming rings. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/memgraph/memgraph)

- Graphistry - GPU visual analytics on alert clusters. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/graphistry)
	
## Graph Machine Learning

- PyTorch Geometric - Graph neural networks for AML/fraud rings. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/pyg-team/pytorch_geometric)

- DGL (Deep Graph Library) - Scalable graph learning. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/dmlc/dgl)
  
- openheads - Training code for a GNN financial-crime detector over a multi-chain transaction graph (warm-start recipe, threshold calibration). [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/ai-decisions/openheads)

- GNN Fraud Ring Detection - MIT educational graph-fraud lab with synthetic ring patterns, graph-model examples and regression tests. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/RishabhPande/GNN-fraud-ring-detection)

## Entity Resolution & Master Data

- Splink - Probabilistic entity resolution at scale. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/moj-analytical-services/splink)
	
- Dedupe - Python entity resolution library. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/dedupeio/dedupe)

- FollowTheMoney - Entity data model and processing toolkit for financial crime investigations and investigative data. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://followthemoney.tech/) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/opensanctions/followthemoney)

## Data Ingestion, ETL & Quality

- Airflow - Batch orchestration for financial crime pipelines. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/apache/airflow)
	
- Soda - Data quality testing and monitoring. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/sodadata/soda-core)

- Pandera - Data validation for pandas pipelines. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/unionai-oss/pandera)

## Synthetic Data & Simulators

- SDV (Synthetic Data Vault) - Tabular synthetic data generation for model dev. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/sdv-dev/SDV)

- Gretel / YData - Tools to generate privacy-preserving financial crime datasets. [![Code](https://img.shields.io/badge/Code-Gretel-2DA44E)](https://github.com/gretelai/gretel-synthetics) [![Code](https://img.shields.io/badge/Code-YData-2DA44E)](https://github.com/ydataai)
	
- Financial-Crime-Synthetic-Data - Reproducible synthetic financial crime data generator for transaction monitoring - customers, accounts, transactions and alerts, ready for analytics and model testing. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/SKR-35/Financial-Crime-Synthetic-Data)
	
- Faker - Synthetic customer/KYC generation. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/joke2k/faker)

- Mimesis - Synthetic profile generation. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/lk-geimfari/mimesis)
  
- openabm - Agent-based simulator of money-laundering networks with a pluggable detector for adversarial evaluation. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/ai-decisions/openabm)

- IBM AMLSim - Multi-agent simulator generating synthetic banking transactions with known money-laundering patterns for testing AML detection models and graph algorithms. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/IBM/AMLSim)

## MLOps, Monitoring & Drift Detection

- MLflow - Model tracking, registry, experiment mgmt for financial crime models. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/mlflow/mlflow)

- Evidently AI - Data drift, concept drift, monitoring. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/evidentlyai/evidently)

- WhyLabs / whylogs - Data quality & model monitoring. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/whylabs/whylogs)
	
## Feature Engineering & Feature Store

- Featuretools - Automated feature engineering. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/alteryx/featuretools)
	
- Feast - Feature store for reusable financial crime features. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/feast-dev/feast)

## Explainability & Model Risk

- SHAP - Local/global explanations for financial crime models. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/shap/shap)
	
- LIME - Local explainability for suspicious activity scoring. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/marcotcr/lime)

- Fairlearn - Bias/fairness monitoring. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/fairlearn/fairlearn)

- DoWhy - Causal inference, counterfactual analysis and root-cause attribution for interpretable ML workflows. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/py-why/dowhy)

- explainX - Explainability toolkit for inspecting predictions, bias and counterfactual changes in black-box ML models. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/explainX/explainx)

- AI Fairness 360 (AIF360) - Open-source toolkit for measuring and mitigating bias in machine learning datasets and models, supporting model risk and fairness assessments. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/Trusted-AI/AIF360)

- regf-guard - Deterministic pre-send compliance checks for AI agents in consumer finance (Reg F/FDCPA collections; TILA, Military Lending Act, state APR caps and ECOA/Reg B for lending), each block citing the rule, with reproducible model benchmarks. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/bradyuan/regf-guard)

## Benchmarks & Datasets

- IEEE-CIS Fraud - Financial transactions fraud dataset (imbalanced). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.kaggle.com/competitions/ieee-fraud-detection)

- Elliptic Bitcoin AML - Crypto AML labels for addresses/tx. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.elliptic.co/media-center/elliptic-releases-bitcoin-transactions-data) [![Website](https://img.shields.io/badge/Website-Kaggle-2F80ED)](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set)
	
- PaySim - Mobile money fraud simulation dataset. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/EdgarLopezPhD/PaySim)

- IBM AML Simulated Transactions Dataset. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml) [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/IBM/AML-Data)
	
- Kaggle Credit Card Fraud Detection. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

- Fraud Decision Lab - Open, reproducible benchmark that compares LLMs and AI decision APIs with XGBoost and a rules checklist for payment-fraud triage, on synthetic transactions and the Kaggle credit card data; MIT code, report with DOI. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/SmartMobileHouse/fraud-decision-lab) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://smartmobilehouse.com/research/fraud-decision-lab/)

- openlabels / openeval - Primary-source crypto address label tooling (OFAC SDN, 9 VASP registers, TagPack export) and an evaluation harness with lead-time replay against public designations. [![Code](https://img.shields.io/badge/Code-openlabels-2DA44E)](https://github.com/ai-decisions/openlabels) [![Code](https://img.shields.io/badge/Code-openeval-2DA44E)](https://github.com/ai-decisions/openeval)

- VASP Tracker data - Open dataset of VASP/CASP licensing regimes and deadlines in 74 jurisdictions (FATF R.15 implementation, MiCA transitional periods), with the source law or regulator notice on every row; CSV/JSON, CC BY 4.0. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/vasptracker/vasptracker-data) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://vasptracker.com/)

- Memecoin Crash Dataset - Daily CSV of the largest 24-hour falls of Solana memecoins (price change, volume, pool liquidity, age), logged since December 2026 from public DexScreener lists; it is the worst of each day, not a full count, and a fall is not proof of fraud. [![Code](https://img.shields.io/badge/Code-GitHub-2DA44E)](https://github.com/lasiimov-app/memecoin-crash-dataset) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://lasiimov.com/rugs/stats)

## Certifications

### AML / Financial Crime

- ACAMS CAMS - Certified Anti-Money Laundering Specialist [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.acams.org)

- ICA Advanced Certificate in Anti Money Laundering	[![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.int-comp.org)

- ICA Diploma in Financial Crime Prevention	[![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.int-comp.org)

### Fraud

- Certified Fraud Examiner (CFE) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.acfe.com)

### Sanctions

- Association of Certified Sanctions Specialists (ACSS) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://sanctionsassociation.org/)
	
- Certified Global Sanctions Specialist (CGSS) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.acams.org/en/certifications/certified-global-sanctions-specialist-cgss)

### Audit & Risk

- Certified Internal Auditor (CIA) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.theiia.org)

- Certified Information Systems Auditor (CISA) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.isaca.org)

- Financial Risk Manager (FRM) [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.garp.org)

## Courses & Training

Selected practical and professional learning resources covering AML, financial investigations, sanctions, compliance and financial crime prevention.

- Basel LEARN - Free self-paced courses covering financial investigations, money laundering, asset tracing, OSINT, financial analysis and terrorist financing. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://baselgovernance.org/learning/basel-learn/)

- ACAMS AML Foundations - Foundation-level training covering AML principles, risk-based approaches, due diligence and suspicious activity reporting. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.acams.org/en/training/certificates/aml-foundations)

- ACAMS AML Regulatory Framework Courses - Self-paced jurisdiction-specific training covering AML regulatory frameworks across the EU, US, UK and other jurisdictions. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.acams.org/en/training/certificates/aml-regulatory-framework-courses)

- ACAMS Training Webinars - Expert-led training covering financial crime trends, typologies, fraud, sanctions, regulation and practical AFC controls. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.acams.org/en/training/about-webinars)

- CryptoStrapon Scam Investigations - Free library of 53 documented crypto scam case studies (pig butchering, wallet drainers, rug pulls, fake exchanges) with on-chain evidence and red flags, in English and Spanish. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://cryptostrapon.com/dark-bits)

- Compare Two AML Threshold Methods (Free Sample) - Free 4-page worksheet comparing mean + 2 standard deviations with the 97th percentile for setting transaction monitoring alert thresholds, using synthetic data. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://yywong.gumroad.com/l/wpqwje)

## Interview Preparation

- Fraud, Risk & AML Interview Question Bank - 909 de-duplicated interview questions reported by candidates for fraud, risk and AML roles (analyst to head-of), classified by seniority tier and domain, with model answers. Free, no signup. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://fraud-interview-bank.pages.dev)

## Books

### Financial Crime & AML

- **The Laundrymen: Inside Money Laundering, the World's Third Largest Business**
  - Jeffrey Robinson

- **Money Laundering: A Guide for Criminal Investigators**
  - John Madinger

- **Dirty Entanglements: Corruption, Crime and Terrorism**
  - Louise I. Shelley

- **The World's Banker**
  - Sebastian Mallaby

### Fraud

- **Fraud Analytics Using Descriptive, Predictive and Social Network Techniques**
  - Bart Baesens

- **Financial Shenanigans**
  - Howard Schilit, Jeremy Perler, Yoni Engelhart

### Anti-Bribery & Corruption

- **The Foreign Corrupt Practices Act in a New Era**
  - Mike Koehler

### Sanctions & Compliance

- **Economic Sanctions: Theory and Practice**
  - Michael P. Malloy

### Investigations & Financial Intelligence

- **Financial Investigation and Forensic Accounting**
  - George A. Manning

- **Forensic Analytics: Methods and Techniques for Forensic Accounting Investigations**
  - Mark J. Nigrini

### Network & Criminal Organizations

- **Dark Commerce: How a New Illicit Economy Is Threatening Our Future**
  - Louise I. Shelley
  
## Podcasts

Selected podcasts covering financial crime, AML, fraud, sanctions, corruption, investigations and regulatory developments.

- Financial Crime Matters - ACAMS podcast featuring practitioners, regulators and investigators discussing AML, financial crime enforcement and emerging risks. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://podcasts.apple.com/us/podcast/financial-crime-matters/id1456666158)

- The Dark Money Files - Financial crime podcast exploring money laundering, banking, regulation and the criminal abuse of the financial system. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.thedarkmoneyfiles.com/podcast)

- Bribe, Swindle or Steal - TRACE podcast covering corruption, fraud, money laundering, sanctions and white-collar crime through expert interviews. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.traceinternational.org/podcast)

- The Laundry - Podcast connecting AML, compliance, sanctions and financial crime with current events, regulation and industry practice. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://shows.acast.com/thelaundry)
  
## Documentaries, Movies & TV Series

Selected films, documentaries and series illustrating financial crime, fraud, corruption, market abuse, money laundering and investigative themes.

### Documentaries

- **Dirty Money** - Corporate fraud, corruption, financial misconduct and regulatory failures.
- **Enron: The Smartest Guys in the Room** - Accounting fraud, corporate governance failures and financial deception.
- **The Inventor: Out for Blood in Silicon Valley** - Corporate fraud, misrepresentation and governance failures surrounding Theranos.
- **The Tinder Swindler** - Romance fraud, social engineering and movement of victim funds.
- **The Panama Papers** - Offshore structures, shell companies, beneficial ownership and financial secrecy.

### Movies

- **The Wolf of Wall Street** - Securities fraud, market misconduct, financial crime and money laundering.
- **The Big Short** - Financial markets, conflicts of interest, misaligned incentives and systemic risk.
- **Margin Call** - Market risk, governance, conduct and decision-making during a financial crisis.
- **The Laundromat** - Offshore finance, shell companies, beneficial ownership and financial secrecy.
- **Boiler Room** - Securities fraud, high-pressure sales practices and market manipulation.

### TV Series

- **Ozark** - Money laundering, cash businesses, layering and organized crime.
- **Breaking Bad** - Laundering criminal proceeds through legitimate and cash-intensive businesses.
- **Better Call Saul** - Money laundering, front businesses organized crime and professional facilitation.
- **Billions** - Insider trading, market abuse, conflicts of interest and financial investigations.
- **McMafia** - Cross-border organized crime, money laundering, corruption and illicit financial networks.
  
## Typologies

Common financial crime and misconduct typologies relevant to detection, monitoring, investigation and risk assessment.

### Anti-Money Laundering (AML)

* **Structuring / Smurfing** - Breaking large transactions into smaller amounts to avoid reporting or monitoring thresholds.
* **Money Mule Activity** - Using individuals or accounts to receive, transfer or withdraw illicit funds on behalf of criminals.
* **Funnel Accounts** - Multiple geographically dispersed deposits followed by rapid withdrawal or transfer of funds elsewhere.
* **Pass-Through Accounts** - Accounts showing substantial incoming and outgoing activity while maintaining unusually low balances.
* **Round Tripping** - Funds transferred through multiple entities or jurisdictions before returning to their origin, obscuring ownership or source.
* **Shell Company Abuse** - Using entities with little or no genuine business activity to disguise ownership, transactions or movement of funds.
* **Trade-Based Money Laundering (TBML)** - Manipulating trade transactions, invoices, quantities, prices or documentation to transfer value.
* **Cash-Intensive Business Abuse** - Mixing illicit proceeds with apparently legitimate cash revenues.
* **Dormant Account Reactivation** - Previously inactive accounts suddenly exhibiting significant or unusual transaction activity.
* **Rapid Movement of Funds** - Funds entering an account and being transferred onward shortly afterwards with limited economic rationale.
* **Layering Through Multiple Accounts** - Moving funds through chains of accounts, entities, products or jurisdictions to obscure their origin.
* **Money Laundering Through Virtual Assets** - Using cryptoassets, exchanges, mixers, bridges or multiple wallets to obscure transaction trails.

### Fraud

* **Account Takeover (ATO)** - Unauthorized control of an existing account using compromised credentials or social engineering.
* **Authorized Push Payment (APP) Fraud** - Manipulating victims into authorizing payments to accounts controlled by fraudsters.
* **Synthetic Identity Fraud** - Combining real and fabricated identity information to create apparently legitimate customers.
* **First-Party Fraud** - Customers intentionally misrepresenting information or disputing legitimate transactions for financial gain.
* **Identity Theft** - Using another person's identity or credentials to obtain funds, credit, goods or services.
* **Card-Not-Present Fraud** - Fraudulent transactions conducted without physical presentation of the payment card.
* **Invoice / Payment Diversion Fraud** - Manipulating invoices or payment instructions so legitimate payments are redirected.
* **Romance and Investment Scams** - Building trust with victims before inducing payments or fraudulent investments.
* **Merchant Fraud** - Abuse involving fraudulent merchants, transaction laundering, collusion or deceptive commercial activity.
* **Bust-Out Fraud** - Establishing apparently legitimate credit behavior before rapidly maximizing available credit and abandoning repayment obligations.

### Anti-Bribery & Corruption (AB&C)

* **Kickbacks** - Returning part of a payment or contract value to an individual who influenced the underlying decision.
* **Bribery Through Intermediaries** - Using agents, consultants, distributors or other third parties to conceal improper payments.
* **Improper Gifts & Hospitality** - Providing excessive gifts, travel, entertainment or hospitality to improperly influence decisions.
* **Procurement Corruption** - Manipulating tendering, vendor selection, pricing or contracting processes for improper benefit.
* **Conflict of Interest** - Undisclosed personal or financial interests influencing professional or commercial decisions.
* **Fictitious Vendors** - Creating or using false suppliers to divert corporate or public funds.
* **Charitable Donation Abuse** - Using donations or sponsorships as indirect mechanisms for transferring improper benefits.
* **Facilitation Payments** - Payments intended to expedite routine governmental or administrative actions.
* **Political Contribution Abuse** - Using political donations or related payments to obtain improper business or regulatory advantages.

### Trade Surveillance / Market Abuse

* **Insider Dealing** - Trading or encouraging trading while possessing material non-public information.
* **Spoofing** - Placing orders without genuine execution intent to create a misleading impression of supply or demand.
* **Layering** - Placing multiple non-bona-fide orders at different price levels to influence market perception or execution.
* **Wash Trading** - Trading without meaningful change in beneficial ownership to create artificial activity or volume.
* **Pump and Dump** - Artificially promoting or inflating an asset's price before selling accumulated positions.
* **Marking the Close** - Trading near market close to influence closing prices or valuation benchmarks.
* **Front Running** - Trading ahead of known client or institutional orders to benefit from the expected price movement.
* **Cross-Market Manipulation** - Using activity in one instrument, venue or market to manipulate the price of another.
* **Collusive Trading** - Coordinated trading between participants intended to manipulate price, volume, liquidity or market perception.
* **Benchmark Manipulation** - Attempting to influence prices, submissions or transactions used to calculate financial benchmarks.

### E-Comms / Conduct Surveillance

* **Collusion Indicators** - Communications suggesting coordination between employees, traders, counterparties or competitors.
* **Information Leakage** - Unauthorized disclosure of confidential, client, transaction or material non-public information.
* **Off-Channel Communications** - Conducting business through unapproved messaging platforms, personal devices or communication channels.
* **Code Words / Euphemisms** - Using disguised language intended to conceal potentially improper conduct.
* **Pressure or Coercion** - Communications indicating attempts to improperly influence colleagues, clients, counterparties or decision-makers.
* **Intent to Circumvent Controls** - Discussions about avoiding surveillance, approvals, reporting requirements or internal controls.
* **Inappropriate Information Sharing** - Sharing restricted information across information barriers or with unauthorized recipients.
* **Communication-Trading Correlation** - Suspicious communications occurring shortly before or during potentially abusive trading activity.

### Sanctions Evasion

* **Intermediary / Front Company Use** - Routing transactions through third parties or companies to conceal involvement of sanctioned parties.
* **Ownership and Control Obfuscation** - Using complex ownership structures to hide sanctioned beneficial owners or controllers.
* **Payment Routing Through Third Countries** - Routing payments through jurisdictions or institutions intended to obscure sanctioned exposure.
* **Vessel Identity Manipulation** - Changing vessel names, flags, ownership, registration or identification information.
* **AIS Manipulation / Dark Activity** - Disabling or manipulating vessel tracking systems to conceal movements or transfers.
* **Transshipment and Origin Concealment** - Moving goods through intermediary jurisdictions to disguise their true origin or destination.
* **Invoice and Documentation Manipulation** - Altering trade documentation to hide sanctioned goods, entities, jurisdictions or counterparties.
* **Virtual Asset Sanctions Evasion** - Using cryptoassets, multiple wallets, mixers or decentralized services to circumvent restrictions.

### KYC / Customer Risk

* **Beneficial Ownership Concealment** - Using layered legal entities, nominees, trusts or intermediaries to obscure ultimate ownership.
* **Nominee Directors / Shareholders** - Using individuals who formally hold positions or ownership on behalf of undisclosed controllers.
* **False or Synthetic Identity** - Providing fabricated, altered, stolen or combined identity information during onboarding.
* **Address / Contact Reuse** - Multiple apparently unrelated customers sharing addresses, phone numbers, emails, devices or other identifiers.
* **Unexplained High-Risk Jurisdiction Exposure** - Customer relationships or activity involving higher-risk jurisdictions without credible rationale.
* **Business Profile Mismatch** - Customer transactions materially inconsistent with declared occupation, business model, expected activity or source of funds.
* **Rapid Changes in Ownership or Control** - Frequent or unexplained changes to shareholders, directors, beneficial owners or corporate structure.

## Regulations, Standards & Guidance

### Global AML / CFT

- FATF Recommendations - Global standards for combating money laundering, terrorist financing and proliferation financing. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.fatf-gafi.org/en/topics/fatf-recommendations.html)

- FATF Risk-Based Approach Guidance - Guidance and resources for applying risk-based AML/CFT supervision and controls. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.fatf-gafi.org/en/publications/Fatfrecommendations/Guidance-rba-supervision.html)

- Basel Committee - Sound Management of Risks Related to Money Laundering and Financing of Terrorism - Banking-sector guidance on AML/CFT governance and risk management. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.bis.org/bcbs/publ/d505.htm)

- EU Anti-Money Laundering Framework / AMLA - European AML/CFT regulatory framework and the EU Anti-Money Laundering Authority. [![Website](https://img.shields.io/badge/Website-EU-2F80ED)](https://finance.ec.europa.eu/financial-crime/anti-money-laundering-and-countering-financing-terrorism-eu-level_en) [![Website](https://img.shields.io/badge/Website-AMLA-2F80ED)](https://www.amla.europa.eu/index_en)

### Banking & Industry Guidance

- Wolfsberg Group - Industry principles and guidance for financial crime risk management. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://wolfsberg-group.org/)

- Wolfsberg Group Resources - Practical guidance and standards for financial crime risk management professionals. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://wolfsberg-group.org/resources)
	
- BIS papers [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.bis.org/bispapers/index.htm)

### Sanctions

- OFAC Sanctions Programs and Guidance - Official U.S. sanctions information, compliance resources and program guidance. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://ofac.treasury.gov/)

### Market Abuse

- EU Market Abuse Regulation (MAR) - European regulatory framework addressing insider dealing, unlawful disclosure of inside information and market manipulation. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32014R0596)

- FCA Market Abuse Guidance - UK regulatory guidance and resources concerning market abuse. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.fca.org.uk/markets/market-abuse)

### Anti-Bribery & Corruption

- UK Bribery Act 2010 Guidance - Official guidance for commercial organizations on procedures designed to prevent bribery. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.gov.uk/government/publications/bribery-act-2010-guidance)

- DOJ / SEC FCPA Resource Guide - Detailed guidance on the U.S. Foreign Corrupt Practices Act, enforcement principles and corporate compliance expectations. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.justice.gov/criminal/criminal-fraud/fcpa-resource-guide)

- United Nations Convention against Corruption (UNCAC) - International framework covering corruption prevention, criminalization, international cooperation and asset recovery.  [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.unodc.org/unodc/en/corruption/uncac.html)

### Financial Intelligence

- FinCEN Advisories - Official advisories addressing financial crime threats, typologies and suspicious financial activity. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://www.fincen.gov/resources/advisoriesbulletinsfact-sheets/advisories)

- Egmont Group - International cooperation, standards and knowledge resources for Financial Intelligence Units (FIUs). [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://egmontgroup.org/)

- Egmont Group Core Documents - Principles and operational guidance supporting cooperation and information exchange between FIUs. [![Website](https://img.shields.io/badge/Website-Link-2F80ED)](https://egmontgroup.org/resource_type/core-documents/)
