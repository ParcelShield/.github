# Accessing Azure Resources with Managed Identities — ParcelShield Standard

**Use this instead of personal/"local" accounts for any production integration.**

> Why this exists: on 2026-06-16 a routine security password reset broke every Power BI dashboard refresh, because the Logic Apps read their Key Vault secrets through connections authorized under an **individual's personal login**. When the token died, every run failed — silently (the connection still showed "Connected"). Fix + write-up: PAR-3255; remaining migration program: PAR-3265.

## The rule

- **Production connections MUST authenticate as a managed identity** — never a personal/user account.
- If a target genuinely can't use a managed identity, use a **service principal** with its credential **stored in Key Vault** (and read via a managed identity). Still never a personal account.
- Grant **least privilege** (e.g. secrets `Get`/`List`, not `Set`/`Delete`/`Purge`).

A personal-account connection is a silent single point of failure: it breaks on password reset, MFA re-enrollment, consent revocation, or offboarding — and the platform keeps reporting it "Connected."

## Managed identity types — which to use

| Type | Lifecycle | Use when |
|---|---|---|
| **System-assigned** | Created with the resource, deleted with it (1:1) | A single app needs access to something |
| **User-assigned (UAMI)** | Standalone resource, assignable to many | A **fleet** of apps share a target — grant the target access **once**, assign the UAMI to all of them |

Naming convention: `id-{env}-{service}-{region}-{instance}` — e.g. `id-prod-powerbi-logicapps-cus-01` (the shared UAMI used by all the PBI refresh Logic Apps).

---

## Pattern A — Logic App reads a Key Vault secret (the common case)

### Step 1 — give the Logic App a managed identity

**User-assigned (recommended for a fleet):**
```bash
az identity create -g <rg> -n id-<env>-<service>-cus-01 -l centralus --subscription <sub>
# capture: principalId (for the grant) and id/resourceId (to assign + reference)
```
Assign it to the Logic App (top-level `identity` block):
```jsonc
"identity": { "type": "UserAssigned", "userAssignedIdentities": { "<uami-resourceId>": {} } }
```

**System-assigned (single app):** Portal → the Logic App → *Identity* → *System assigned* → On. (CLI: `az resource update --ids <workflow-id> --set identity.type=SystemAssigned`.)

### Step 2 — grant the identity least-privilege on the vault

`prod-ps-keyvault-v2` uses the **access-policy model** (not RBAC), so use `set-policy` with the identity's **principalId**:
```bash
az keyvault set-policy -n prod-ps-keyvault-v2 --subscription <kv-sub> \
  --object-id <MI-principalId> --secret-permissions get list
```
> For an **RBAC-model** vault instead, assign the role `Key Vault Secrets User`:
> `az role assignment create --assignee <MI-principalId> --role "Key Vault Secrets User" --scope <vault-id>`

### Step 3 — use the identity in the workflow

**Preferred — HTTP action against the Key Vault REST API** (no connector, nothing to authorize):
```jsonc
"Get_Secret_MySecret": {
  "type": "Http",
  "inputs": {
    "method": "GET",
    "uri": "https://prod-ps-keyvault-v2.vault.azure.net/secrets/MySecret?api-version=7.4",
    "authentication": {
      "type": "ManagedServiceIdentity",
      "identity": "<uami-resourceId>",        // omit this line for system-assigned
      "audience": "https://vault.azure.net"
    }
  }
}
```
The REST API returns a body with a `value` field, so downstream `body('Get_Secret_MySecret')?['value']` works exactly like the old Key Vault connector — it's a drop-in replacement.

**Alternative — the Key Vault connector with MI:** when creating the connection, choose **"Connect with managed identity"** instead of signing in. (The HTTP approach is preferred — it removes the connector dependency entirely.)

### Step 4 — verify
Trigger a run and confirm the secret action returns **200** at the **run/action level**. Do **not** trust the connection's "Connected" status — only a real run proves it.

---

## Pattern B — other Azure resources

Same three steps; only the **grant** changes (use the resource's RBAC role against the MI's principalId):

| Target | Role to grant the MI |
|---|---|
| Storage (blob/queue) | `Storage Blob Data Reader` / `…Contributor`, `Storage Queue Data …` |
| Service Bus | `Azure Service Bus Data Receiver` / `…Sender` |
| Key Vault (RBAC model) | `Key Vault Secrets User` |
| Azure SQL / SQL MI | add the MI as a contained DB user: `CREATE USER [<mi-name>] FROM EXTERNAL PROVIDER;` then grant DB roles |

```bash
az role assignment create --assignee <MI-principalId> --role "<role>" --scope <resource-id>
```
In the Logic App, reference the MI the same way (connector "managed identity" auth, or HTTP action with `ManagedServiceIdentity`).

## When a managed identity isn't supported

Some connectors (e.g. **SharePoint, SFTP**, certain SaaS) can't use a managed identity. In that case use a **service principal (app registration)** whose secret/cert is **stored in Key Vault** and read by a managed identity — **never** a personal account. Set a credential-expiry reminder and rotate.

---

## Gotchas / pre-flight checklist

- [ ] Used a **managed identity**, not a personal account.
- [ ] **Least privilege** (Get/List, not Set/Delete/Purge).
- [ ] Allowed **2–5 min for the new identity to propagate** before the first run (a first-run 401 right after granting access is usually just propagation — re-trigger).
- [ ] Validated success at the **run/action level**, not by connection status ("Connected" ≠ working).
- [ ] No leftover personal-account connection still referenced — delete it once nothing uses it.
- [ ] For a shared **UAMI**, granted the target access **once** and assigned the UAMI to every app.

## Reference
- Worked example end-to-end: the PBI refresh Logic Apps migration (`id-prod-powerbi-logicapps-cus-01` → `prod-ps-keyvault-v2`), PAR-3255.
- Remaining migration of all other personal-account connections: PAR-3265.
