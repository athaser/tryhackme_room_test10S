# Answer Key

## Task 1: Background: OAuth Consent Abuse
1. What OAuth scope allows a stolen token to keep working even after a password reset? → **offline_access**
2. Which permission model (delegated or application) requires a signed-in user to be present? → **delegated**
3. In the Azure portal UI, what is the label used for what the OAuth protocol calls a "scope"? → **API permissions**
4. What value in the authorization endpoint URL allows a multi-tenant app to accept sign-ins from any Entra ID tenant? → **common**
5. A service principal authenticates using the client credentials grant with no signed-in user present. What value must be appended to the resource URI in the scope parameter? → **/.default**

## Task 2: The Alert
1. What is the name of the service principal that authenticated? → **Finance-Reporting-Connector**
2. Against which Azure management plane did it authenticate? → **Azure Resource Manager**
3. Which table contains non-interactive, application-only sign-ins? → **AADServicePrincipalSignInLogs**
4. Which KQL operator adds a new column while keeping all existing columns? → **extend**
5. Which KQL function was used to split the IP address string into an array of octets? → **split**

## Task 3: Investigating the Service Principal
1. Which Azure "plane" records role assignments like Owner or Contributor? → **control plane**
2. Which KQL operator checks for a whole, case-insensitive term inside a field? → **has**
3. What data type is the TargetResources column? → **dynamic**
4. Which KQL function converts a dynamic-typed value into a plain string? → **tostring**
5. Was the credential event a brand new secret being added, or an existing one rotated? → **added**
6. What KeyType value confirms this is a client secret rather than a certificate? → **Password**

## Task 4: Tracing Back: The Credential Theft
1. Which OfficeActivity RecordType value filters events to SharePoint file operations? → **SharePointFileOperation**
2. Which KQL operator checks whether a field matches any item in a list? → **in**
3. What internal account name is SharePoint's own FileAccessed event attributed to? → **app@sharepoint**
4. Which KQL function performs a straightforward find-and-replace on a string? → **replace_string**

## Task 5: Root Cause: The Consent Grant
1. Which OperationName value records the user-facing approval action itself? → **Consent to application**
2. Which OperationName value records the resulting permission grant object? → **Add OAuth2PermissionGrant**
3. When reconstructing the earliest events in a chain, which sort direction makes the sequence easier to read top to bottom? → **asc**
4. Among multiple consent events for this app, which single event (different identity than the rest) represents the actual admin approval? → **the IT Helpdesk Associate's account** (exact masked/real UPN depends on live tenant data)

## Task 6: Full Timeline Correlation
1. Which KQL statement assigns a query's result to a named variable for reuse later in the script? → **let**
2. Which operator stacks rows from multiple tables into one result set (vs. join)? → **union**

## Task 7: Mitigation & Wrap-up
1. What Azure practice prevents credentials from ever existing in a spreadsheet? → **store secrets in Key Vault**
2. Instead of Owner, what more appropriately scoped role should Finance-Reporting-Connector have held? → **Contributor**
3. What credential type avoids ever having a private key typed or stored in a document? → **certificate**

---

*Note: several answers depend on live, masked tenant data (usernames, timestamps) and should be verified against the actual room screenshots before final submission, in case any wording was adjusted during final proofreading.*