# Attack Scenario Write-up: OAuth Consent Abuse to Cloud Privilege Escalation

## Overview

This lab simulates a real-world attack chain observed frequently in Microsoft 365 / Entra ID environments: an attacker abuses OAuth application consent to gain a low-privilege foothold, then pivots to full Azure subscription/resource group control by locating and stealing a service principal credential stored insecurely in a SharePoint document.

The scenario was built and executed end-to-end against two live, separate Microsoft 365 / Entra ID tenants, generating authentic Sentinel telemetry rather than fabricated log samples.

## Environment

- **Tenant A ("hostile tenant")**: hosts the attacker-controlled infrastructure. A single artifact lives here: a multi-tenant Entra ID app registration named **"SharePoint Sync Assistant"**, configured with:
  - Sign-in audience: `AzureADMultipleOrgs` (multi-tenant), so it can request consent from any Entra ID tenant, including Tenant B
  - Publisher status: **unverified**
  - Delegated Microsoft Graph permissions: `Sites.Read.All`, `Files.Read.All`, `offline_access`
- **Tenant B ("Contoso Corp", victim tenant)**: the target organization. Hosts a Sales Engineer's user account, a SharePoint site ("Finance-MA-Confidential") containing mock sensitive documents, an IT Helpdesk Associate account with Cloud Application Administrator rights, and a legitimate internal automation identity, an app registration named **"Finance-Reporting-Connector"**, holding an **Owner** role at resource group scope.

**Implementation note**: In a live phishing campaign, "SharePoint Sync Assistant" would have a real front-end (a landing page presenting itself as a productivity tool). For this lab, the OAuth authorization code and client credentials flows were executed directly via PowerShell (`Invoke-RestMethod`) against the Microsoft identity platform token endpoints, rather than building a throwaway web front-end. This produces identical, authentic tokens and identical log telemetry to what a real malicious app would generate; the only difference is the missing UI wrapper around the same underlying protocol calls.

## Attack Narrative

**Stage 1: Initial Access and Persistence (Consent Grant)**

The Sales Engineer is approached (in the scenario, via a LinkedIn contact) recommending "SharePoint Sync Assistant" as a productivity tool. Attempting to sign in, the Sales Engineer is blocked from self-approving the app: Microsoft's 2025-2026 tenant consent hardening (Secure Future Initiative) prevents non-admin users from granting consent to unverified publishers by default. Instead, the flow falls back to the tenant's **Admin Consent Workflow**. The Sales Engineer submits a request with an urgency-themed justification ("need this to sync a client project file, deliverable due tomorrow").

The request is reviewed by the **IT Helpdesk Associate**, who, working without a documented review framework for consent requests and under the same manufactured urgency, approves it without scrutinizing the "unverified publisher" flag or the breadth of the requested permissions.

With consent granted, the attacker's app receives an OAuth access token and refresh token (`offline_access`) scoped to the Sales Engineer's own SharePoint access, persistent, and independent of the user's password.

**Stage 2: Discovery and Credential Access**

Using the delegated token, the attacker enumerates and downloads files from the SharePoint site the Sales Engineer has access to. The Sales Engineer had recently been involved in a project provisioning workload identities and had a document, `Connector_Credentials_DO_NOT_SHARE.xlsx`, stored in that same site, containing the client ID and client secret for the **Finance-Reporting-Connector** service principal.

**Stage 3: Privilege Escalation**

The attacker authenticates directly as the Finance-Reporting-Connector service principal using the stolen client ID and secret, via an OAuth client credentials grant against Azure Resource Manager. Because this service principal was misconfigured with an **Owner** role (rather than a narrowly scoped role such as Contributor) at the resource group level, the attacker now has full administrative control, sufficient to create, modify, or delete any resource in that group, entirely independent of the originally compromised user identity.

## MITRE ATT&CK Mapping

| Stage | Technique |
|---|---|
| Initial Access | T1566.003 – Phishing: Spearphishing via Service |
| Persistence | T1098.001 – Additional Cloud Credentials (Illicit Consent Grant) |
| Discovery | T1213.002 – Data from Information Repositories: SharePoint |
| Credential Access | T1552.001 – Unsecured Credentials: Credentials In Files |
| Privilege Escalation | T1078.004 – Valid Accounts: Cloud Accounts |

## Investigation Summary (see room for full walkthrough)

The room guides learners through reconstructing this chain in reverse, starting from the highest-signal anomaly (an unexpected service principal sign-in) and working backward to root cause, across three Sentinel data sources:

- `AADServicePrincipalSignInLogs` – reveals the anomalous SP authentication to Azure Resource Manager
- `AuditLogs` – reveals both the credential (secret) creation event and, further back, the original consent grant and its approver
- `OfficeActivity` – reveals the credentials file being accessed and downloaded via the stolen delegated token

A final correlation query unions all three sources into a single timeline, and a discussion of how this pattern could be encoded as a scheduled Sentinel Analytics Rule is included.

## Key Mitigations

1. Restrict app consent to verified publishers only; remove any legacy unrestricted consent policy.
2. Require documented review criteria (and arguably dual approval) for Admin Consent Workflow requests involving broad permissions such as `Sites.Read.All` or `Files.Read.All`.
3. Enforce least privilege for service principals; this identity should have held a scoped Contributor role, not Owner.
4. Never store credentials (client secrets) in documents; use Azure Key Vault, and prefer certificate-based credentials over client secrets where feasible.
5. Deploy detection coverage (see room Task 6/7) for the specific pattern of "unverified app consent followed by high-privilege service principal activity within a short window."