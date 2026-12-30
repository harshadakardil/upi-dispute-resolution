# Agentic AI UPI Dispute and Fraud Resolution System

A Business Analyst portfolio project by **Harshada Kardile**: analysis and design of a UPI dispute process where four AI agents prepare each case and people make the sensitive decisions.

> The data is simulated. The AI agents are a design, not a built or live system.

## Problem
Manual dispute handling relies on hand-offs between support, bank operations and fraud teams. Missing details are found late, and status and decision reasons are hard to track.

## Proposed solution
| Role | Responsibility |
|---|---|
| Intake Agent | Validates the complaint and asks for missing details |
| Investigation Agent | Retrieves the transaction and summarises evidence |
| Fraud Risk Agent | Gives a risk level with reasons |
| Human reviewer | Approves, rejects or asks for more information |
| Response Agent | Sends updates using verified facts only |

AI never approves a refund or confirms fraud on its own.

## Findings (simulated data, 600 disputes)
- Average resolution time is 38.8 hours. Branch is slowest (71.16 h) and App fastest (30.50 h).
- 46 of 66 closed cases flagged as fraud were not confirmed (69.7%).
- 7 of 28 confirmed fraud cases were never flagged.
- 10% of disputes were repeat complaints.

The solution is designed as an agentic AI workflow in which four agents perform defined tasks under human approval. Generative AI is proposed for understanding complaints, summarising evidence and drafting customer responses. Agent prompts were tested manually in ChatGPT using simulated scenarios; no live agents were built.

## Folders
| Folder | Contents |
|---|---|
| `documents` | Business case, BRD, FRD, user stories, RTM, test cases, AI governance, presentation |
| `diagrams` | SIPOC, AS-IS and TO-BE process maps |
| `data_and_sql` | Raw data and SQL queries |
| `dashboard` | Power BI file and screenshots |

## Tools
MySQL, Power BI, Excel, draw.io

## Limits
No real users or bank systems were involved, no stakeholder sign-off was obtained, and the test cases have not been executed.
