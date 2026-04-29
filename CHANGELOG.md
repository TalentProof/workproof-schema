# Changelog

All notable changes to the WorkProof Schema specification will be
documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-04-29

### Added
- Initial draft specification
- Core schema: skill clusters, evidence model, confidence scores
- Evidence types: `assessment`, `github`, `document`, `jira`, `academic`,
  `bootcamp`, `certification`, `course`, `attestation`, `peer`
- Attestation format based on W3C Verifiable Credentials
- Issuer types: `employer`, `university`, `bootcamp`, `certification-body`
- Consent gate model (L0–L4)
- Professional Agent Card extension for A2A protocol compatibility
- Collaboration graph for C2C peer signals
- Growth velocity calculation
- Three reference examples: senior engineer, recent graduate,
  continuous learner
- JSON Schema validation file (`schema/v0.1.json`)
