# Patient 360 MCP Server

A **Model Context Protocol (MCP) server** built with MuleSoft that provides AI assistants (like Claude) with structured access to patient healthcare data. The server exposes five healthcare tools for retrieving and managing patient records, glucose readings, medications, and clinical alerts.

## Overview

This server acts as a bridge between AI/LLM applications and healthcare EHR systems. It currently runs in **demo mode** with a sample patient (Maria Elena Gonzalez) and can be extended to integrate with real EHR systems such as Epic or Cerner.

```
MCP Client (Claude, etc.)
        │  MCP Protocol over HTTP
        ▼
Patient 360 MCP Server (Mule 4 / port 8081)
        ├── get_patient_record
        ├── update_patient_record
        ├── get_glucose_readings
        ├── get_medication_list
        └── flag_clinical_alert
```

## Tech Stack

| Component | Version |
|-----------|---------|
| Mule Runtime | 4.11.2 |
| Java | 17 |
| mule-mcp-connector | 1.4.0 |
| mule-http-connector | 1.9.0 |
| Build Tool | Maven |

## Project Structure

```
patient-360-mcp-server/
├── pom.xml                                  # Maven build & dependencies
├── mule-artifact.json                       # Mule artifact metadata
├── src/
│   └── main/
│       ├── mule/
│       │   ├── global.xml                   # HTTP listener & MCP server config
│       │   └── patient-360-mcp-server.xml   # MCP tool flows (5 tools)
│       └── resources/
│           ├── config.properties            # MCP server settings
│           ├── mule-app.properties          # Application properties
│           └── log4j2.xml                   # Logging configuration
└── .vscode/
    ├── settings.json
    └── launch.json                          # Debug configurations
```

## Configuration

The server is configured via `src/main/resources/config.properties`:

```properties
mcp.server.name=Patient-360-MCP-Server
mcp.server.version=1.0.0
http.listener.host=0.0.0.0
http.listener.port=8081
http.listener.path=/*
```

Additional settings in `mule-app.properties`:

```properties
demo.mode=true
demo.patient.ids=P001,P002,P003

# Glucose thresholds (mg/dL)
glucose.normal.range.min=80
glucose.normal.range.max=140
glucose.high.threshold=180
glucose.critical.threshold=250

# Alert settings
alert.notification.timeout=30000
alert.retention.days=30
```

## Running the Server

**Build:**
```bash
mvn clean package
```

**Run with Mule Runtime:**
```bash
mule -M-Dmule.app.deployment.descriptor=/path/to/mule-artifact.json
```

**Run via VSCode:**
Open the project in VSCode (with the MuleSoft extension) and use the `Run Mule Application` launch configuration from `.vscode/launch.json`.

The server starts on `http://0.0.0.0:8081`.

## MCP Tools

### `get_patient_record`

Retrieve a comprehensive patient record including demographics, conditions, medications, allergies, vital signs, care team, and insurance.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `patient_id` | string | yes | Unique patient identifier (MRN or system ID) |

**Example response includes:**
- Demographics (name, DOB, MRN, address, contact)
- Active conditions with ICD-10 codes
- Current medications with prescriber details
- Allergies with severity levels
- Latest vital signs (BP, HR, temp, weight, BMI)
- Care team members
- Insurance information

---

### `update_patient_record`

Update a specific field on a patient record in the EHR system.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `patient_id` | string | yes | Unique patient identifier |
| `field` | string | yes | Field to update (e.g., `allergies`, `medications`, `conditions`) |
| `value` | string | yes | New value for the field |

**Example response includes:**
- Confirmation status
- Epic transaction ID
- Audit trail entry
- Updated timestamp

---

### `get_glucose_readings`

Retrieve continuous glucose monitor (CGM) readings including trend data, summary statistics, and clinical notes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `patient_id` | string | yes | Unique patient identifier |
| `time_range` | string | no | Time window for readings: `6h`, `12h`, `24h` (default: `24h`) |

**Example response includes:**
- CGM device info (e.g., Dexcom G7)
- Summary: average glucose, time-in-range %, estimated A1C
- Alert counts (high / elevated / low readings)
- Individual readings with timestamp, value (mg/dL), status, trend arrow, and clinical notes

---

### `get_medication_list`

Retrieve the active medication list with dosage, prescriber details, pharmacy info, and adherence metrics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `patient_id` | string | yes | Unique patient identifier |

**Example response includes:**
- Brand name, generic name, strength, dosage, frequency, route
- Prescriber NPI and pharmacy info
- Prescription number, refills remaining
- Indication and known side effects
- Adherence score (overall and per-medication)

---

### `flag_clinical_alert`

Flag a clinical alert for a patient, triggering notifications to the care team with recommended actions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `patient_id` | string | yes | Unique patient identifier |
| `alert_type` | enum | yes | `high_glucose` \| `low_glucose` \| `medication_adherence` \| `vital_signs` |
| `severity` | enum | yes | `low` \| `medium` \| `high` \| `critical` |

**Example response includes:**
- Alert ID and status
- Alert-specific message and recommended actions
- Escalation path (Nursing Staff → Attending Physician → On-call Physician)
- Notifications dispatched (Epic InBasket, Secure Message, Phone Alert)
- Follow-up requirements and timeframes

## Demo Data

In demo mode the server returns mock data for:

| Field | Value |
|-------|-------|
| Patient | Maria Elena Gonzalez |
| MRN | MRN-789456123 |
| Conditions | Type 1 Diabetes, Anxiety Disorder, Diabetic Retinopathy |
| Allergies | Penicillin (severe), Shellfish (life-threatening) |
| Medications | Insulin Lispro, Insulin Glargine, Sertraline, Metoprolol |
| Care Team | Endocrinologist, Psychiatrist, Cardiologist, Diabetes Educator |

To connect the server to a real EHR, replace the hardcoded DataWeave responses in `patient-360-mcp-server.xml` with HTTP calls to your backend system (Epic FHIR API, Cerner, etc.).

## Connecting an MCP Client

Point your MCP client at the running server's HTTP endpoint. Example Claude Desktop config (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "patient-360": {
      "url": "http://localhost:8081"
    }
  }
}
```

Once connected, Claude can invoke any of the five tools above by name.

## Logging

Log output is configured in `src/main/resources/log4j2.xml`. The default log level is `INFO`. To change it, update `log.level` in `mule-app.properties`.
