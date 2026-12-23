# Security Policy

## Overview

Security is an important consideration in the development and maintenance of **Sutraveskh**, an open-source research and engineering project focused on graph-based financial fraud intelligence and temporal anomaly detection.

As the project involves financial transaction data, graph representations, machine learning models, and analytical outputs, maintaining the confidentiality, integrity, and reliability of the system is essential.

This document establishes the security practices, vulnerability reporting procedures, and responsible disclosure guidelines applicable to the Sutraveskh project.

## Supported Versions

Security updates and vulnerability fixes will primarily be considered for actively maintained versions of the project.

| Version | Security Support |
|---|---|
| Development branch | Supported |
| Latest stable release | Supported, when available |
| Older releases | Not guaranteed |

As Sutraveskh is under active development, security support policies may evolve as stable releases and versioning practices are established.

## Reporting a Vulnerability

If you discover a potential security vulnerability in Sutraveskh, we encourage you to report it responsibly so that it can be investigated and addressed.

### Where to Report

Please report security vulnerabilities privately through the repository maintainer's available GitHub contact channels.

**Do not disclose unpatched security vulnerabilities through public GitHub Issues or Discussions.**

For sensitive reports, use GitHub's private vulnerability reporting feature if it is enabled for the repository.

### Information to Include

To help maintainers investigate and reproduce the issue, include as much of the following information as possible:

- A clear description of the suspected vulnerability.
- The affected component, module, or functionality.
- The relevant project version, branch, or commit.
- Steps required to reproduce the issue.
- The potential security impact.
- Relevant logs, screenshots, or error messages, with sensitive information removed.
- Suggested mitigation or remediation, if known.

Please avoid including real financial account information, credentials, personally identifiable information, or confidential transaction records in vulnerability reports.

## Responsible Disclosure

We request that security researchers and contributors follow responsible disclosure practices.

- Report vulnerabilities privately before discussing them publicly.
- Provide maintainers with reasonable time to investigate and address reported issues.
- Avoid exploiting vulnerabilities beyond what is necessary to demonstrate their existence.
- Do not access, modify, or expose data belonging to other individuals or organizations.
- Do not disrupt project infrastructure or services.
- Do not publicly disclose vulnerability details before an appropriate fix or coordinated disclosure.
- Cooperate with maintainers during investigation and remediation.

The project maintainers will make reasonable efforts to acknowledge valid reports, investigate their impact, and coordinate remediation.

## Security Considerations

Sutraveskh involves several technical components that introduce specific security considerations.

### 1. Financial Data Protection

Financial transaction datasets may contain sensitive information about individuals, accounts, merchants, and transaction behaviour.

The project aims to follow responsible data handling practices.

- Prefer publicly available, anonymized, or synthetic datasets for research and experimentation.
- Do not commit confidential financial records or personally identifiable information.
- Avoid exposing sensitive transaction attributes through application logs or error messages.
- Apply appropriate access restrictions when working with non-public datasets.
- Review dataset licensing, privacy requirements, and permitted usage before integration.

### 2. Data Integrity and Input Validation

Malicious, malformed, or inconsistent input data may affect application behaviour and analytical reliability.

The system should incorporate:

- Input validation and schema verification.
- Handling of missing, invalid, and inconsistent transaction records.
- Validation of graph entities and transaction relationships.
- Protection against unsafe file and data processing operations.
- Appropriate exception handling for unexpected inputs.

### 3. Machine Learning and Model Security

Machine learning components may introduce risks associated with manipulated inputs, unreliable predictions, and model misuse.

Relevant considerations include:

- Data poisoning and manipulated training datasets.
- Adversarial or deliberately crafted transaction inputs.
- Model serialization and deserialization security.
- Unreliable model predictions and anomaly scores.
- Potential exposure of sensitive information through model outputs.
- Incorrect interpretation of model-generated fraud indicators.

Model predictions and anomaly scores should not be treated as independently verified evidence of financial fraud.

### 4. Graph and Temporal Data Security

Graph-based and temporal analysis may expose relationships between financial entities and transaction activities.

Security considerations include:

- Preventing unauthorized access to sensitive graph data.
- Avoiding unintended disclosure of entity relationships.
- Validating graph structures and transaction references.
- Protecting temporal transaction information from unauthorized exposure.
- Ensuring that visualization interfaces do not reveal restricted records.

### 5. Dependency and Supply Chain Security

Sutraveskh may rely on third-party libraries and frameworks for data processing, graph analysis, machine learning, and visualization.

Contributors and maintainers should:

- Use trusted package repositories and dependency sources.
- Keep dependencies reasonably up to date.
- Review security advisories affecting project dependencies.
- Avoid unnecessary or unmaintained dependencies.
- Review dependency changes before merging them.
- Avoid installing packages from untrusted sources.

### 6. Application Configuration and Secrets

Sensitive configuration values must not be exposed through source code or public repository files.

- Never commit passwords, API keys, access tokens, or private credentials.
- Use environment variables or appropriate secret-management mechanisms.
- Keep local environment files out of version control.
- Provide example configuration files without real secrets.
- Restrict access to sensitive application resources where applicable.

## Security Best Practices for Contributors

All contributors are expected to follow reasonable security practices when modifying the project.

- Validate external inputs before processing them.
- Avoid introducing unsafe file operations or insecure deserialization.
- Do not hardcode credentials or sensitive configuration values.
- Avoid logging confidential financial or personal information.
- Review third-party dependencies before introducing them.
- Handle exceptions without exposing unnecessary internal or sensitive information.
- Include relevant tests when modifying security-sensitive functionality.
- Report discovered vulnerabilities through the appropriate private channels.

## Security Updates and Remediation

When a security issue is confirmed, maintainers will assess its severity, affected components, and potential impact.

Depending on the nature of the vulnerability, remediation may include:

- Fixing vulnerable implementation logic.
- Updating or replacing affected dependencies.
- Improving input validation and error handling.
- Restricting access to sensitive resources.
- Updating configuration and deployment practices.
- Publishing security-related documentation and release notes.

Where appropriate, maintainers may coordinate a security fix before making vulnerability details publicly available.

## Scope and Limitations

Sutraveskh is an experimental research and engineering project and is not intended to function as a certified financial security platform or production-grade fraud prevention service.

This security policy applies to the Sutraveskh repository and its associated project components maintained by the project contributors.

It does not guarantee the security of third-party datasets, external services, deployment environments, or independently maintained integrations.

Users and organizations deploying modified versions of the project are responsible for evaluating their own security, privacy, regulatory, and operational requirements.

## Acknowledgement

We appreciate responsible security research and contributions that help improve the safety, reliability, and integrity of Sutraveskh.

Thank you for helping maintain a secure and responsible open-source project.

---

**Project:** Sutraveskh  
**Security Policy:** SECURITY.md  
**License:** Apache License 2.0
