# Inventory API – Specify Endpoints

**Swynex Technologies** · Backend Development Internship  
**Curriculum V2 · Task 01 · Project-Based Learning**

---

## Overview

This repository contains the completed submission for the **Specify Endpoints** task of the Swynex Technologies Backend Development Internship.

The assignment is a simulated inventory API project. The goal was to define clear **GET**, **POST**, and **PATCH** routes along with appropriate HTTP response codes, document constraints, and provide validation evidence.

All data used is **synthetic practice data** only.

---

## Deliverables

| File / Folder | Description |
|---------------|-------------|
| [`api/API-CONTRACT.md`](api/API-CONTRACT.md) | Human-readable API contract (routes, status codes, constraints) |
| [`api/openapi.yaml`](api/openapi.yaml) | Machine-readable OpenAPI 3.0.3 specification |
| [`api/sample-responses.json`](api/sample-responses.json) | Concrete request/response examples used as validation evidence |
| [`validation/validation-results.csv`](validation/validation-results.csv) | Filled validation template (3 test cases) |
| [`docs/README.md`](docs/README.md) | Detailed report: tools, steps, assumptions, limitations |
| [`docs/decisions-and-limitations.md`](docs/decisions-and-limitations.md) | Design decisions log |
| [`data/original-practice-data.csv`](data/original-practice-data.csv) | Original 24-record practice dataset (unmodified) |
| [`data/data-dictionary.csv`](data/data-dictionary.csv) | Field meanings |

---

## API Summary

**Base path (sandbox):** `http://localhost:3000/api/v1`

### Endpoints

| Method | Endpoint | Description | Success Code |
|--------|----------|-------------|--------------|
| `GET` | `/items` | List inventory items | `200` |
| `GET` | `/items/{sku}` | Get single item by SKU | `200` |
| `POST` | `/items` | Create new item | `201` |
| `PATCH` | `/items/{sku}` | Partially update an item | `200` |

### Common Response Codes

| Code | Meaning |
|------|---------|
| `200` | OK – successful read / update |
| `201` | Created |
| `400` | Bad Request – malformed or missing input |
| `404` | Not Found |
| `409` | Conflict – duplicate SKU |
| `422` | Unprocessable Entity – constraint violation |
| `500` | Internal Server Error |

### Resource Fields

| Field | Type | Constraints |
|-------|------|-------------|
| `sku` | string | Pattern `SKU-NNN`, unique |
| `name` | string | Non-empty |
| `quantity` | integer | ≥ 0 |
| `reorder_level` | integer | ≥ 0 |
| `role` | string | One of: `owner`, `requester`, `agent` |

---

## Validation Evidence

Three required validation cases were executed and recorded:

| Test ID | Case | Result |
|---------|------|--------|
| **T01** | Normal input (GET list, POST valid item, PATCH update) | PASS |
| **T02** | Missing or empty input | PASS |
| **T03** | Constraint violation (negative quantity, invalid role, duplicate SKU) | PASS |

Full expected vs observed results and evidence links are available in [`validation/validation-results.csv`](validation/validation-results.csv).

---

## How to Review

1. Start with [`api/API-CONTRACT.md`](api/API-CONTRACT.md) for the complete human-readable specification.
2. Open [`api/openapi.yaml`](api/openapi.yaml) for the machine-readable contract.
3. Check [`validation/validation-results.csv`](validation/validation-results.csv) for the three validation cases.
4. See [`docs/README.md`](docs/README.md) for tools used, steps taken, assumptions, and limitations.

---

## Assumptions & Limitations

**Assumptions**
- This is a **specification-only** exercise (no live server is required for acceptance).
- Field names and units are preserved exactly as supplied.
- All records are synthetic / fictional practice data.

**Limitations**
- No authentication or authorization layer.
- No `DELETE` or bulk endpoints (not required by the task brief).
- Simple `limit` query parameter only (full pagination not defined).

---

## Project Structure
