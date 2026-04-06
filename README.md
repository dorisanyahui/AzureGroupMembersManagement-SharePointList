# AI Members Sync

This project is a Power Platform solution for synchronizing a SharePoint-managed membership list with Microsoft 365 groups used for AI license assignment and access management.

## Portfolio summary

Use this project to show your ability to build business automation that connects SharePoint, Microsoft 365 groups, Microsoft Graph, and Power Automate into a controlled provisioning workflow.

Suggested one-line GitHub description:

> Power Platform automation that syncs SharePoint membership lists with Microsoft 365 groups for AI license management, validation, and audit tracking.

## Problem

Many teams manage access requests in SharePoint, but the real entitlement lives inside Microsoft 365 groups. That creates manual work, slow updates, and a risk of assigning access to the wrong users or leaving stale members in a licensed group.

## Solution

This solution uses Power Automate cloud flows to reconcile a SharePoint list with target Microsoft 365 groups. It compares the approved list to the current group membership, adds missing users, removes stale users, validates accounts through Microsoft Graph, writes status back to SharePoint, and sends a summary email after each run.

The package shows multiple variants of the same pattern for different AI access pools, including:

- Copilot
- ChatGPT
- Copilot overflow
- Test flows for a separate SharePoint site and group

## Architecture at a glance

High-level flow:

1. Read approved users from a SharePoint list.
2. Read current members from a Microsoft 365 group.
3. Compare both datasets to find users to add and users to remove.
4. Validate user accounts with Microsoft Graph before group updates.
5. Add or remove members from the group.
6. Write success or failure status back to SharePoint.
7. Send a run summary email with outcomes and exceptions.

## Skills this project demonstrates

- Power Platform solution design
- Power Automate cloud flow orchestration
- SharePoint Online integration
- Microsoft 365 Groups automation
- Microsoft Graph-based account validation
- Error handling and retry-aware workflow design
- Operational reporting and audit trail updates
- Reusable automation patterns across multiple license groups

## Tech stack

- Power Automate
- Microsoft Power Platform solutions
- SharePoint Online
- Microsoft 365 Groups connector
- Office 365 Outlook connector
- Microsoft Graph API
- Environment variables and connection references

## Good portfolio talking points

- Designed an automation pattern that keeps list-based approvals and actual group membership in sync.
- Reduced manual group administration by reconciling add and remove actions automatically.
- Added account validation before provisioning so disabled or invalid accounts do not get licensed accidentally.
- Updated the source SharePoint list with timestamps, sync results, and error messages for traceability.
- Reused the same automation pattern across multiple AI licensing scenarios instead of building each workflow from scratch.

## What to customize before publishing

Update these sections with your own details:

- Your role: builder, maintainer, analyst, or owner
- The business context: course project, internship, work sample, or personal automation
- Impact metrics: time saved, users managed, error reduction, or request volume
- Screenshots: SharePoint list, flow overview, result email, and architecture diagram

## Suggested repo structure

If you make this its own GitHub repo, a clean public layout would be:

```text
ai-members-sync/
  README.md
  docs/
    screenshots/
    architecture-diagram.png
    notes.md
```

## Public release warning

The source package contains organization-specific values, including site URLs, group IDs, email addresses, tenant identifiers, and what appears to be a real client secret. Do not publish the original export unchanged.

Review this checklist before pushing anything:

- [Public-safe checklist](./public-safe-checklist.md)
