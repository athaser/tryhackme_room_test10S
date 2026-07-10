# Answer Key

## Task 1: Background: OAuth Consent Abuse
1. What OAuth scope allows a stolen token to keep working even after a password reset? → **offline_access**
2. Which permission model (delegated or application) requires a signed-in user to be present? → **delegated**
3. In the Azure portal UI, what is the label used for what the OAuth protocol calls a "scope"? → **API permissions**
4. What value in the authorization endpoint URL allows a multi-tenant app to accept sign-ins from any Entra ID tenant? → **common**

## Task 2: The Alert
1. What is the name of the service principal that authenticated? → **Finance-Reporting-Connector**
2. Against which Azure management plane did it authenticate? → **Azure Resource Manager**
3. Which KQL function was used to break the IPAddress string into separate octets for masking? → **split**

## Task 3: Investigating the Service Principal
1. Which Azure "plane" records role assignments like Owner or Contributor? → **control plane**
2. Which KQL operator checks for a whole, case-insensitive term inside a field? → **has**
3. Which KQL function converts a dynamic-typed value into a plain string? → **tostring**

## Task 4: Tracing Back: The Credential Theft
1. Which OfficeActivity RecordType value filters events to SharePoint file operations? → **SharePointFileOperation**
2. Was the credential file accessed using a delegated (user) token or an application-only token? → **delegated**
3. Which KQL operator checks whether a field matches any item in a list? → **in**

## Task 5: Root Cause: The Consent Grant
1. When reconstructing the earliest events in a chain, which sort direction makes the sequence easier to read top to bottom? → **asc**
2. Which OperationName value records the user-facing approval action itself? → **Consent to application**
3. Which OperationName value records the resulting permission grant object? → **Add OAuth2PermissionGrant**

## Task 6: Full Timeline Correlation
1. Which KQL statement assigns a query's result to a named variable for reuse later in the script? → **let**
2. Which operator stacks rows from multiple tables into one result set (vs. join)? → **union**

## Task 7: Mitigation & Wrap-up
1. What Azure practice prevents credentials from ever existing in a spreadsheet? → **store secrets in Key Vault**
2. Instead of Owner, what more appropriately scoped role should Finance-Reporting-Connector have held? → **Contributor**
3. What credential type avoids ever having a private key typed or stored in a document? → **certificate**

---

*Note: several answers depend on live, masked tenant data (usernames, timestamps) and should be verified against the actual room screenshots before final submission, in case any wording was adjusted during final proofreading.*