# AI Members Sync Public-Safe Checklist

Use this before putting any version of the project on GitHub.

## Do not publish directly

Do not push the original `AIMembersSync_1_0_0_5.zip` file to a public repository.

The package contains private organization details, including:

- SharePoint site URLs
- Microsoft 365 group IDs
- Personal email addresses
- Tenant and application identifiers
- A value that appears to be a client secret

## Minimum cleanup actions

Before publishing anything derived from this solution:

1. Remove the raw export package from the public repo.
2. Rotate the exposed secret in the real environment if it is still active.
3. Replace real tenant IDs, client IDs, URLs, group IDs, list IDs, and email addresses with placeholders.
4. Blur or crop screenshots so names, emails, and internal URLs are not visible.
5. Describe the architecture and workflow without exposing exact production values.

## Safe replacement examples

Use replacements like these in docs and screenshots:

- `https://tenant.sharepoint.com/sites/AI-License-Management`
- `group-id-placeholder`
- `approvals@company.com`
- `tenant-id-placeholder`
- `client-id-placeholder`

## What is safe to publish

These items are usually good portfolio material:

- A rewritten README
- A simple architecture diagram
- Redacted screenshots
- A short explanation of the automation logic
- Lessons learned and business impact

## Best public framing

Instead of exposing raw configuration, explain the project like this:

> Built a Power Automate solution that reconciles a SharePoint approval list with Microsoft 365 group membership, validates accounts through Microsoft Graph, logs results back to SharePoint, and sends operational summaries.
