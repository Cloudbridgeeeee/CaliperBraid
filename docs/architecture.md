# CaliperBraid — proposed AWS architecture

CaliperBraid is planned on AWS for a defined set of certificate layouts and structured product specifications. Each step keeps the original certificate, the proposed mapping, the confirmed value and the reviewer decision linked together.

## Request flow

1. Certificate
2. Amazon S3
3. Amazon Textract
4. Amazon Bedrock
5. Inspector confirms
6. AWS Lambda
7. DynamoDB
8. Lot sign-off

## Services

### Amazon Textract

**Role:** Capture certificate data

Extracts measurements, part numbers, heat numbers and lot identifiers from supplier certificate PDFs and scans, keeping a link from each value back to its location on the page.

### Amazon Bedrock

**Role:** Map supplier terminology

Proposes mappings between supplier field labels and units and the customer's approved inspection fields, explaining each suggestion so an inspector can confirm or correct it.

### AWS Lambda

**Role:** Run tolerance checks

Converts confirmed readings into specification units and compares them with configured limits, flagging out-of-limit values, missing measurements and revision mismatches.

### Amazon S3

**Role:** Store evidence

Holds certificates, specifications and drawing references encrypted at rest with object versioning, so the evidence behind each lot decision is never overwritten.

### Amazon DynamoDB

**Role:** Track lot reviews

Records lot-level review state, confirmed mappings, flagged exceptions and each accept or reject decision with reviewer and timestamp for audit.

## Principles

- **Confirm, then calculate** — Tolerance rules only run on readings whose mapping an inspector has confirmed.
- **Evidence is versioned** — Certificates and specs are never edited; every decision links to the original.
- **Deterministic limits** — Pass and fail come from configured rules, not from the language model.

## Safeguards

- **Quality staff decide** — CaliperBraid flags exceptions. Quality staff approve or reject every submission.
- **Explained mappings** — Every proposed mapping shows the supplier label, unit and conversion behind it.
- **Rules, not guesses** — Limit checks use configured specifications; the AI never decides pass or fail.
- **Traceable records** — Encrypted storage, versioned evidence and a full audit trail per lot.

## MVP scope

We start with a small set of suppliers and certificate layouts and the structured specifications for their parts. CaliperBraid extracts and maps each certificate, runs tolerance checks on confirmed values, and inspectors sign off every lot.

- Certificate upload for supported layouts
- Extraction of part numbers, lot IDs and readings
- Proposed field mappings with inspector confirmation
- Tolerance and missing-measurement checks
- Lot sign-off with evidence export
