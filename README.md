# ai-security-snapshot-audit
# Enterprise AI Security Snapshot Audit
**AI Customer Support Assistant Security Assessment**
Student: Dustin Mastrota | Course: ITAI 1372 | Date: December 2026

## Executive Summary
This audit reviews an AI Customer Support Assistant that uses a Large Language Model (LLM) to answer customer questions quickly and accurately. The overall risk rating is **Moderate**. Prompt injection is the highest risk. The existing controls are reasonable, but prompt filtering, monitoring and governance documentation need to improve.

## System Overview
- **Purpose:** Fast, accurate customer support while protecting sensitive information and keeping the service reliable.
- **Inputs/Data Sources:** Company FAQ Database, Product Catalog, Customer Questions.
- **Flow:** Customer question → input validation → LLM + retrieval from FAQ/catalog → output monitoring → response to customer.
- **Risk Ratings:** Confidentiality: Medium | Integrity: Medium | Availability: Low

## Threat Matrix
| Threat | Description | Risk | Mitigation |
|---|---|---|---|
| Prompt Injection | Crafted customer input overrides instructions or extracts the system prompt | High | Input filtering, structured prompts, output checks |
| Data Disclosure | Model reveals sensitive or customer data in responses | Medium | Access control, output monitoring, data minimization |
| Data Poisoning | Bad or malicious content enters the FAQ/catalog data the model retrieves | Medium | Content review and approval, change logging |

## Security Controls
- **Input Validation:** Screen and sanitize customer questions.
- **Output Monitoring:** Review responses for sensitive data and policy violations.
- **Access Control:** Least-privilege access to the FAQ database, catalog and model configuration.
- **Audit Logging:** Log interactions and admin changes, excluding sensitive data.

## Audit Conclusion
The system has a solid baseline of controls. The final rating is **Moderate**. Recommendations: improve prompt filtering, expand monitoring coverage, run regular security reviews, and strengthen governance documentation.

## AI Use Disclosure
AI-assisted tools were used to support the development of this project. All outputs were reviewed, validated, and edited by the student prior to submission. The student accepts responsibility for the accuracy and completeness of the final deliverables.
