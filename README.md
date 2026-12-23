# AMS Digital Worker Catalog

## Status and scope

The catalog contains 30 AMS Digital Worker definitions, loaded from `app/workers/definitions/catalog.json` by `app/workers/catalog.py`.

Every entry has:

- A unique worker ID and business domain
- A concise business purpose and description
- Version `1.0.0`
- Input and output schema references
- A maximum action risk classification
- An explicit tool allowlist (empty until tools are approved)
- Knowledge scopes, approval policy, and evaluation metrics
- `status: registered`
- `implementation_status: registered`

These are metadata-only registrations. No business implementation is implied. `incident_triage` remains registered metadata and is not implemented by this catalog.

## Catalog

| Worker ID | Name | Domain | Risk |
|---|---|---|---:|
| `incident_triage` | Incident Triage DW | `incident_management` | 1 |
| `incident_diagnosis` | Incident Diagnosis DW | `incident_management` | 1 |
| `incident_resolution` | Incident Resolution DW | `incident_management` | 3 |
| `incident_prioritization` | Incident Prioritization DW | `incident_management` | 1 |
| `incident_communication` | Incident Communication DW | `incident_management` | 2 |
| `problem_detection` | Problem Detection DW | `problem_management` | 1 |
| `root_cause_analysis` | Root Cause Analysis DW | `problem_management` | 1 |
| `known_error` | Known Error DW | `problem_management` | 2 |
| `problem_recommendation` | Problem Recommendation DW | `problem_management` | 1 |
| `change_assessment` | Change Assessment DW | `change_management` | 1 |
| `change_risk_analysis` | Change Risk Analysis DW | `change_management` | 1 |
| `change_impact_analysis` | Change Impact Analysis DW | `change_management` | 1 |
| `change_planning` | Change Planning DW | `change_management` | 2 |
| `change_validation` | Change Validation DW | `change_management` | 1 |
| `service_request` | Service Request DW | `service_request_management` | 1 |
| `request_classification` | Request Classification DW | `service_request_management` | 1 |
| `request_fulfillment` | Request Fulfillment DW | `service_request_management` | 2 |
| `event_correlation` | Event Correlation DW | `monitoring_event_management` | 1 |
| `alert_analysis` | Alert Analysis DW | `monitoring_event_management` | 1 |
| `anomaly_detection` | Anomaly Detection DW | `monitoring_event_management` | 1 |
| `performance_monitoring` | Performance Monitoring DW | `monitoring_event_management` | 1 |
| `cmdb_analysis` | CMDB Analysis DW | `configuration_knowledge_management` | 1 |
| `configuration_impact` | Configuration Impact DW | `configuration_knowledge_management` | 1 |
| `knowledge_management` | Knowledge Management DW | `configuration_knowledge_management` | 2 |
| `knowledge_recommendation` | Knowledge Recommendation DW | `configuration_knowledge_management` | 1 |
| `sla_monitoring` | SLA Monitoring DW | `service_management_optimization` | 1 |
| `service_reporting` | Service Reporting DW | `service_management_optimization` | 1 |
| `capacity_management` | Capacity Management DW | `service_management_optimization` | 1 |
| `release_management` | Release Management DW | `service_management_optimization` | 2 |
| `ams_optimization` | AMS Optimization DW | `service_management_optimization` | 1 |

Risk numbers map to `WorkerRiskLevel`: 0 read-only, 1 analysis/recommendations, 2 low-risk update, 3 production change/remediation, and 4 destructive/high-impact.

## Schema references

`input_schema_ref` and `output_schema_ref` are stable logical identifiers for the future worker-specific input/output models, for example `schemas/incident_triage_input`. These references do not claim that those model classes or implementations already exist. Until they are implemented and registered, the workers remain metadata-only.

## Registry discovery

Use the catalog loader to populate a registry without constructing any workers:

```python
from app.workers.catalog import create_worker_registry

registry = create_worker_registry()
metadata = registry.list_all_definitions()
triage_metadata = registry.get_metadata("incident_triage")
```

`list_all()` returns executable `BaseDigitalWorker` instances only. Metadata-only entries are discoverable through `list_all_definitions()`, `list_metadata()`, `get_metadata()`, `exists()`, and domain metadata filters. Calling `get()` for a metadata-only entry raises `WorkerNotImplementedError` so catalog presence cannot be mistaken for executable functionality.

To load into an application-owned registry, call `load_worker_catalog(registry)`. Duplicate IDs are rejected; the loader also validates catalog size, IDs, Pydantic metadata, and registered implementation status.
