# Azure Group Members Management from SharePoint List

This repository contains a sanitized portfolio version of a Power Platform automation project I built to keep SharePoint approval lists synchronized with Microsoft 365 group membership for AI licensing and access management.

The solution reconciles approved users from SharePoint with live group membership, validates accounts through Microsoft Graph, updates audit fields back in SharePoint, and sends operational summary emails after each run.

## Project Summary

Organizations often track access approvals in SharePoint, while the actual entitlement is controlled through Microsoft 365 groups. That creates a common operations gap:

- approved users are not added quickly enough
- stale users remain in licensed groups
- invalid or disabled accounts can slip into manual provisioning
- support teams have limited visibility into what happened during each sync

I addressed that gap by designing a repeatable Power Automate pattern that compares the approved SharePoint list against current group membership, performs add and remove actions, validates users before provisioning, and records the outcome for traceability.

## Business Value

This project demonstrates how I approach business automation with a focus on reliability, governance, and maintainability.

- Reduced manual effort required to manage group-based access
- Improved consistency between request records and actual group membership
- Added validation checks before provisioning access
- Created a reusable pattern for multiple AI license groups
- Improved auditability with run status, timestamps, and error reporting

## What The Solution Does

The automation supports multiple AI access scenarios, including:

- Copilot
- ChatGPT
- Copilot overflow
- test flows for a separate SharePoint site and group

For each scenario, the workflow:

1. Reads approved users from a SharePoint list.
2. Reads current members from a Microsoft 365 group.
3. Compares both datasets to identify users to add and users to remove.
4. Validates users through Microsoft Graph before updating the group.
5. Adds valid users and removes stale users.
6. Writes success, failure, timestamps, and error details back to SharePoint.
7. Sends a summary email so administrators can review the results.

## Architecture

```mermaid
flowchart LR
    A[SharePoint Approval List] --> B[Power Automate Flow]
    B --> C[List Current Group Members]
    B --> D[Validate Users with Microsoft Graph]
    C --> E[Compare Approved vs Actual Membership]
    D --> E
    E --> F[Add Missing Members]
    E --> G[Remove Stale Members]
    F --> H[Update SharePoint Status]
    G --> H
    H --> I[Send Summary Email]
```

## Technical Highlights

- Built cloud flows that reconcile list-based approvals with real-time Microsoft 365 group membership
- Used Microsoft Graph to verify account state before adding users to licensed groups
- Wrote sync status and error details back to SharePoint for operational visibility
- Structured the automation so the same pattern could be reused across multiple license groups
- Used connection references and environment variables to support managed configuration
- Included failure handling so administrators could quickly identify exceptions

## Tech Stack

- Microsoft Power Platform
- Power Automate
- SharePoint Online
- Microsoft 365 Groups connector
- Office 365 Outlook connector
- Microsoft Graph API
- Environment variables
- Connection references

## Engineering Decisions

A few design choices were especially important in this project:

- Validation before provisioning: user accounts were checked before group updates to reduce bad assignments
- Reconciliation instead of one-way sync: the flow handled both additions and removals, which helped prevent access drift
- Status feedback to the source system: SharePoint remained the operational source of truth because each record was updated with sync outcomes
- Reusable workflow pattern: similar logic was applied across different license pools instead of maintaining unrelated flows

## Repository Contents

This is a portfolio case study, not a production deployment repository.

- `README.md`: project overview, architecture, and technical summary
- `public-safe-checklist.md`: notes on how sensitive values were removed for public sharing
- `docs/`: place for screenshots, diagrams, and supporting notes

## Confidentiality Note

The original enterprise export contained organization-specific identifiers, environment values, and other confidential configuration. To keep this repository safe for public sharing, I published a sanitized version focused on architecture, automation logic, and implementation approach rather than the raw production package.

## Why This Project Matters In My Portfolio

This project highlights the kind of work I want to keep doing professionally:

- translating business processes into reliable automation
- integrating Microsoft 365 services into maintainable workflows
- designing with operational support and governance in mind
- building solutions that are practical, scalable, and clear to hand off

## Next Improvements

Planned additions to this portfolio repo:

- redacted screenshots of the flow and SharePoint list
- a one-page architecture diagram
- a short walkthrough of key failure-handling branches
- quantified results when sharable
