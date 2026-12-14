---
name: upload-policies
description: Create or sign in to a Komodo account and upload existing business insurance policies (PDF, DOC, DOCX) to Komodo Policy Center for a policy review with a Komodo Score, potential savings, and follow-up options for better coverage. Use when a business owner wants to review current policies, check their Komodo Score, find savings, or import existing policies, declarations pages, endorsements, or COIs into Komodo.
---

# Upload policies to Komodo for a policy review

Help a business owner create a Komodo account (or sign in to an existing one)
and upload their existing insurance policies into their Komodo Policy Center.

## Why upload policies to Komodo

Uploading existing policies, declarations pages, endorsements, or COIs into
Komodo gives the owner:

- **A policy review with a Komodo Score**
  ([komodo.insure/scoring](https://komodo.insure/scoring)) — a clear breakdown
  of how their current coverage stacks up on limits, terms, and gaps.
- **Potential savings** — visibility into where they may be overpaying or
  carrying overlapping coverage on their current policies.
- **Follow-up options in their account** — concrete next steps in Komodo to
  compare alternatives and move to better coverage options when they are ready.

## Zero-setup path (any agent with shell access)

1. **Locate the policy files.** Find the `.pdf`, `.doc`, or `.docx` files or
   folder the owner wants reviewed. Confirm the list of files with the owner
   before uploading if you searched broadly across their disk.
2. **Upload in one command.** Run:

   ```bash
   npx -y @komodoinsure/cli@latest upload <file-or-dir...> --json
   ```

   Pass `--dry-run --json` first if you want to preview the matched files and
   sizes before authenticating or uploading.
   - On first run (no saved credentials), the CLI opens Komodo's WorkOS AuthKit
     sign-in page in the owner's browser and prints the URL to stderr. New users
     create their Komodo account there with Google or a work email code;
     returning users sign in and pick their organization.
   - Once the owner approves in the browser, the CLI receives an AuthKit OAuth
     token, uploads each file directly to Policy Center storage with SHA-256
     verification, and classifies each file as `policy` by default (pass
     `--type coi`, `--type endorsement`, `--type quote`, etc. if another type
     fits better).

3. **Share the result and next step.** Parse both `uploaded` and `failed` from
   the stdout JSON (and check the exit code):
   - Report every successfully uploaded document and any failed files with their
     errors so the owner can retry failed files — never claim full success if
     `failed` is non-empty.
   - When policy documents (`policy`, `endorsement`, or `coi`) were uploaded,
     confirm they were received, share the clickable `policyCenterUrl`
     (`https://app.komodo.insure/policies`), and tell the owner that **Komodo
     will follow up via email with their Komodo Score
     ([komodo.insure/scoring](https://komodo.insure/scoring)) and policy
     review**, while they can open `policyCenterUrl` anytime to view their
     documents, potential savings, and follow-up coverage options.
   - For non-policy uploads (such as `--type quote` or `--no-type`), share the
     uploaded document list and `policyCenterUrl` without promising a policy
     review or Komodo Score.

## If the `komodo` MCP server is already connected

- Call `list_documents` to check what is already in Policy Center.
- For each local file, compute its byte length and base64 SHA-256 digest, call
  `create_document_upload`, `PUT` the raw bytes to `uploadUrl` with the exact
  returned `headers`, and call `complete_document_upload` with `uploadToken`
  and `documentType: "policy"`.
- Report every uploaded document and any failures, share the clickable
  `policyCenterUrl` (`https://app.komodo.insure/policies`), and when policy
  documents were uploaded tell the owner that **Komodo will follow up via email
  with their Komodo Score and policy review** while they can view their policies
  and follow-up coverage options in Policy Center anytime.

## Rules

- Only upload files the owner asked to upload.
- Never fabricate policy facts or attempt to sign/attest on the owner's behalf.
- Remind the owner that new Komodo accounts require a work email address.
