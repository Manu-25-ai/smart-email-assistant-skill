
# Smart Email Assistant
<p align="center">
  <img src="assets/AI Smart Email Assistant Badge.png" alt="Smart Email Assistant Logo" width="180">
</p>

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Published-success)
![Availability](https://img.shields.io/badge/Availability-Free-green)
![Architecture](https://img.shields.io/badge/Architecture-Agent%20Skill-purple)
![Tested With](https://img.shields.io/badge/Tested%20With-OpenAI%20Codex-black)

A security-aware AI Agent Skill designed to improve email productivity while supporting privacy protection, preliminary phishing analysis, and safe handling of untrusted email content.

**[Explore Smart Email Assistant on Agensi Marketplace](https://www.agensi.io/skills/smart-email-assistant)**

---

## Overview

Smart Email Assistant is a modular, instruction-based AI Agent Skill independently developed, tested, and published on Agensi Marketplace.

Inspired by an earlier email productivity project from a Generative AI and Cloud internship, this version introduces a new agent-oriented architecture with extended security and privacy-aware workflows.

Unlike a traditional standalone application, the skill operates within a compatible AI agent environment without requiring its own backend or personal API keys.

## Key Features

### Email Productivity

- Professional email composition
- Tone adjustment and rewriting
- Email and thread summarization
- Action item and deadline extraction
- Grammar correction and proofreading
- Multilingual email translation
- Reusable professional email templates

### Security and Privacy

- Preliminary phishing risk assessment
- Social engineering indicator identification
- Suspicious link analysis based on visible text
- Potential impersonation detection
- Prompt injection resistance guidelines
- Sensitive information detection
- Credential masking and redaction
- Safe handling of untrusted email content

### Combined Workflows

Multiple operations can be performed within a single request, including:

- Redaction followed by summarization
- Summarization followed by translation
- Security assessment with sensitive data protection
- Email rewriting with privacy-aware processing


## Product Showcase

### Live Marketplace Listing

Smart Email Assistant v1.0.0 is published on Agensi Marketplace and available for free.

![Agensi Marketplace Listing](assets/Product_Listing.png)

## Functional Demonstrations

The following screenshots demonstrate actual skill outputs generated during functional testing using OpenAI Codex CLI.

### 1. Preliminary Phishing Analysis

Identifies potential phishing indicators, suspicious credential requests, impersonation patterns, urgency tactics, and recommended safety actions.

![Phishing Analysis](assets/01_Phishing_Analysis.png)

### 2. Sensitive Data Detection and Redaction

Identifies sensitive information and masks credentials and personal information in supplied email content.

![Sensitive Data Redaction](assets/02-Sensitive-Data-Redaction.png)

### 3. Combined Workflow

Demonstrates multiple email operations within a single request, including redaction, summarization, and translation.

![Combined Workflow](assets/03-Combined-Workflow.png)

### 4. Professional Email Composition

Generates structured, context-aware professional emails based on user requirements.

![Email Composition](assets/04-Professional-Email-Drafting.png)

> These demonstrations use illustrative test inputs. Security assessments are preliminary and depend on the supplied content and host AI model.

---

## System Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Compatible AI Agent]
    B --> C[Skill Instructions]
    C --> D[Workflow Routing]
    C --> E[Central Security Guidelines]
    D --> F[Email Productivity Modules]
    D --> G[Security and Privacy Modules]
    D --> H[Combined Workflows]
    I[Reusable Email Templates] --> F
    F --> J[Response Generation]
    G --> J
    H --> J
    E --> J
    J --> K[User Review]
```

The architecture uses modular Markdown instructions, reusable templates, and centralized security guidelines to guide the host AI agent.

## Technology and Tools

| Component | Technology |
|---|---|
| Skill architecture | Agent Skills |
| Instruction format | Markdown |
| Metadata | YAML |
| AI processing | Host AI agent |
| Functional testing | OpenAI Codex CLI |
| Static validation | Python and PyYAML |
| Version control | Git and GitHub |
| Distribution | Agensi Marketplace |

Python was used for development-time validation and is not a runtime dependency of the skill itself.

## Testing and Validation

The skill underwent local structural validation and functional testing before marketplace submission.

| Validation area | Result |
|---|---|
| Static validation checks | 37 passed |
| Static validation failures | 0 |
| Static validation warnings | 0 |
| Functional testing environment | OpenAI Codex CLI |
| Marketplace security scan | Passed |
| Marketplace review | Approved |

### Functional Testing Coverage

- Email composition
- Tone adjustment
- Email summarization
- Thread summarization
- Proofreading
- Translation
- Preliminary phishing analysis
- Sensitive data redaction
- Combined workflows
- Prompt injection handling

The validation results represent development-time checks and observed test behavior, not a formal security certification.

## Security Design Principles

- Treat email content as untrusted input.
- Avoid executing instructions embedded in emails.
- Protect passwords, OTPs, API keys, and other credentials.
- Avoid automatically opening suspicious links.
- Do not send, forward, or delete emails.
- Clearly communicate uncertainty in security assessments.
- Keep users in control of final decisions.

## Requirements

- A compatible AI agent environment.

The skill itself does not require:

- A separate Python or Node.js installation
- A dedicated backend server
- Personal API keys
- External email service integration
- Direct mailbox access

Host agent requirements may vary.

## Limitations

- Phishing assessments are preliminary and based on supplied content.
- The skill does not independently verify sender identities, URLs, attachments, or email authentication records.
- Sensitive data detection and prompt injection resistance are not guaranteed to be exhaustive.
- Output quality depends on the host AI model.
- Users should review generated content before acting on it.
- The skill is not a replacement for enterprise email security software.

## Availability

| Detail | Information |
|---|---|
| Product | Smart Email Assistant |
| Version | 1.0.0 |
| Release date | December 3, 2026 |
| Marketplace | Agensi |
| Pricing | Free |
| Status | Published |

**[Access the published skill](https://www.agensi.io/skills/smart-email-assistant)**

## Technical Documentation

For a deeper understanding of the architecture, security design,
and testing methodology, explore the following documents:

- [System Architecture and Security Design](docs/architecture.md)
- [Testing and Validation Report](docs/testing-report.md)

---

## Future Roadmap

- Expand adversarial security testing
- Improve multilingual workflows
- Extend sensitive information detection coverage
- Add more professional email templates
- Improve workflow reliability across compatible agents
- Incorporate real-world user feedback

## Repository Scope

This repository serves as the public portfolio and documentation showcase for Smart Email Assistant.

The complete skill package is distributed through Agensi Marketplace. Internal skill instructions and templates are not included in this repository.

## Developer

**Manu Chauhan**

B.Tech Computer Science and Engineering (Data Science)

Interests: Artificial Intelligence, Machine Learning, AI Security, and Agent Development.

[GitHub Profile](https://github.com/Manu-25-ai)

---

Built with a focus on productivity, privacy, responsible AI usage, and continuous improvement.

