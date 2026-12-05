# Quant Data

## Overview

Quant Data is a Python-based financial data infrastructure designed to provide reliable, standardized, and provider-independent financial data for quantitative research and financial calculation engines.

It is part of a broader quantitative finance platform combining Python for data engineering and quantitative research with C++ for financial modeling and numerical computation.

## Objectives

- Acquire financial data from external providers.
- Preserve raw data and acquisition metadata.
- Abstract provider-specific interfaces and formats.
- Normalize financial data into consistent internal representations.
- Ensure data quality through explicit validation rules.
- Maintain a reusable local financial data cache.
- Provide reliable data to downstream financial engines and research applications.

## Scope

Quant Data is exclusively responsible for the acquisition, processing, validation, and storage of external financial data.

Financial modeling, portfolio construction, index composition, pricing, and performance analysis are outside the scope of this repository.

## Platform Architecture

Quant Data is one of four repositories forming the quantitative finance platform.

| Repository | Language | Responsibility |
|---|---|---|
| `quant-data` | Python | Financial data infrastructure |
| `quant-engine` | C++ | Financial libraries and calculation engines |
| `quant-research` | Python | Quantitative research and analytics |
| `quant-platform` | Python / YAML | Configuration, integration, and orchestration |

Data is exchanged through shared data contracts and an external storage infrastructure, independently of the source code repositories.

## Data Lifecycle

```text
External Data Providers
          |
          v
   Data Acquisition
          |
          v
      Raw Storage
          |
          v
   Data Normalization
          |
          v
    Data Validation
          |
          v
      Data Cache
          |
          v
  Downstream Consumers
```

## Development Roadmap

The repository is developed incrementally through two projects.

### P01 — Market Data Acquisition

**Status:** Planned

Build a provider-independent infrastructure for acquiring financial market data from external sources.

Main objectives:

- Connect to external financial data providers.
- Define consistent acquisition interfaces.
- Retrieve historical market data.
- Handle provider-specific errors and limitations.
- Preserve raw data and acquisition metadata.

[Project documentation](docs/projects/P01-market-data-acquisition.md)

### P02 — Data Normalization & Cache

**Status:** Planned

Transform raw financial data into standardized, validated, and reusable datasets.

Main objectives:

- Define internal financial data representations.
- Normalize provider-specific data formats.
- Implement data quality and consistency checks.
- Maintain a local financial data cache.
- Provide a catalog of available datasets.
- Support incremental data updates.

[Project documentation](docs/projects/P02-data-normalization-cache.md)

## Repository Structure

```text
quant-data/
├── README.md
├── .gitignore
├── pyproject.toml
├── docs/
│   ├── projects/
│   └── architecture/
├── src/
│   └── quant_data/
└── tests/
```

## Design Principles

- **Separation of concerns:** each component has a clearly defined responsibility.
- **Provider independence:** downstream components must not depend on external provider implementations.
- **Data integrity:** financial data must be validated before being made available to consumers.
- **Traceability:** data provenance and acquisition metadata must be preserved.
- **Reproducibility:** data processing must be reproducible from preserved inputs and documented rules.
- **Testability:** components must be independently testable.
- **Incremental development:** architectural complexity is introduced only when justified by functional requirements.

## Storage

Financial datasets are stored outside the Git repository in a shared local storage infrastructure.

The repository contains source code, documentation, configuration, and small test fixtures only.

API credentials and downloaded financial datasets must not be committed to version control.

## Project Status

Early development.

The architecture and implementation will evolve progressively as the development roadmap is completed.