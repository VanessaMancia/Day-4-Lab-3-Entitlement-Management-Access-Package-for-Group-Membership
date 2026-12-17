# Day 4 · Lab 3 — Entitlement Management: Access Package for Group Membership

> **Status:** In progress · **Date:** <YYYY-MM-DD> · **Course:** CyberAndChill SC-300 Hands-On Bootcamp

## Objective

Delegate catalog creation to one P2-licensed user, have that user build an internal catalog and an
access package for membership in a lab security group, request the package through My Access, verify
delivery (group membership appears), remove the assignment (membership disappears), and restore the
original baseline.

## Why this matters

Access packages automate joiner/mover/leaver access: users request a bundle of resources, policy
decides who can request, whether approval is needed, and when access expires. This replaces ad-hoc
group adds with governed, auditable, time-bound access.

## Environment (sanitized)

- **Tenant:** Nonproduction lab tenant (tenant ID redacted)
- **Licensing:** Microsoft Entra ID P2 (trial), one seat assigned, to the participant only
- **Delegating account:** <Personal Global Administrator / SC300-Lab-Admin with temporary Identity Governance Administrator>
- **Participant:** SC300-Lab-Helpdesk (catalog creator, catalog owner, package configurer, requester)
- **Resource:** SC300-Lab-Access (security group; participant is owner and original sole direct member)
- **Not used (Governance-only):** on-behalf-of requests, Verified IDs, custom extensions, auto-assignment policies

## Walkthrough

### Step 0 — Baseline and dependency check

Recorded SC300-Lab-Access members and owners before changes and confirmed no other lab object
depends on the participant's direct membership.

**Dependency check (read-only):**
- **SC300-Lab-SAML-Toolkit** (enterprise app): assigned to the participant **user** directly, not the group.
- **SC300-Lab-CA-MFA** (Conditional Access, Report-only): includes 1 user; excludes 1 user, 0 groups,
  1 role. It does not reference SC300-Lab-Access.
- **Result:** Temporarily removing the participant's direct membership in Step 6 affects no other lab object.

<p align="center">
  <img width="740" height="284" alt="image" src="https://github.com/user-attachments/assets/031914b8-ab6b-4bd4-9642-5091492a2e8f" />
  <br><em>Figure 3.0a — Baseline: one direct member (participant).</em>
</p>

<p align="center">
  <img width="749" height="269" alt="image" src="https://github.com/user-attachments/assets/959307fa-9f07-47b4-b8aa-6d19e79ec647" />
  <br><em>Figure 3.0b — Baseline: participant is the group owner.</em>
</p>

### Step 1 — Delegate catalog creation

**ID Governance → Entitlement management → Roles and administrators → Catalog creator → Add** (participant only).

<p align="center">
  <img width="749" height="224" alt="image" src="https://github.com/user-attachments/assets/34d79c9c-8080-4354-863e-e38d450188e7" />
  <br><em>Figure 3.1 — Participant delegated as Catalog creator (not a tenant-wide admin role).</em>
</p>

### Step 2 — Create the internal catalog and add the group

As the participant (Helpdesk): **Catalogs → New catalog**: SC300-Lab-Catalog, enabled for users = Yes, external users = No.
**Resources → Add resources → Groups and Teams** → SC300-Lab-Access only.

<p align="center">
  <img width="722" height="332" alt="image" src="https://github.com/user-attachments/assets/45144ae4-9d9c-4c93-ad0f-08f4a19f1959" />
  <br><em>Figure 3.2 — Internal-only catalog: users can request, external users cannot.</em>
</p>

<p align="center">
  <img width="664" height="199" alt="image" src="https://github.com/user-attachments/assets/50b4b146-0ed8-4773-a5ba-b582bc0a42c8" />
  <br><em>Figure 3.3 — One security group resource in the catalog.</em>
</p>

### Step 3 — Define the access package and resource role

**Access packages → New access package**: SC300-Lab-Access-Package; resource role = **Member** (not Owner).

<p align="center">
 <img width="1009" height="420" alt="image" src="https://github.com/user-attachments/assets/3569dd7b-b4f6-40af-b222-529ae8eafdb7" />
  <br><em>Figure 3.4 — Access package basics.</em>
</p>

<p align="center">
  <img width="712" height="178" alt="image" src="https://github.com/user-attachments/assets/bb834722-577b-4fe2-a278-2e387e60a56d" />
  <br><em>Figure 3.5 — Group resource with Member role.</em>
</p>

### Step 4 — Limit requests

Specific users and groups → participant only; Self enabled; justification required; **no approval**;
assignment emails disabled.

<p align="center">
  <img width="563" height="500" alt="image" src="https://github.com/user-attachments/assets/77305e3a-aff7-437c-8392-8de7fdd2169c" />
  <br><em>Figure 3.6 — One internal requester.</em>
</p>

<p align="center">
  <img width="676" height="147" alt="image" src="https://github.com/user-attachments/assets/d086ca6d-115b-44f5-908c-e9c19460d2bc" />
  <br><em>Figure 3.7 — Justification required; no approval stage.</em>
</p>

### Step 5 — Finite lifecycle and create

Lifecycle: **1 day**, no custom timeline, no extensions, no access reviews. Review + create.

<p align="center">
  <img width="415" height="292" alt="image" src="https://github.com/user-attachments/assets/333054d3-086b-4cb0-adee-d3ebce369e8c" />
  <br><em>Figure 3.8 — Assignments expire after one day; no custom timeline, no extensions, no access reviews.</em>
</p>

<p align="center">
  <img width="582" height="625" alt="image" src="https://github.com/user-attachments/assets/975b872b-8016-415c-b1a8-5bc71ee053fd" />
  <br><em>Figure 3.9 — Final review before Create.</em>
</p>

### Step 6 — Make provisioning observable

Removed only the participant's **direct membership** (kept ownership). Group showed 0 members.

<p align="center">
  <img width="725" height="202" alt="image" src="https://github.com/user-attachments/assets/81f56861-9115-4c0e-a32c-fda8c081c37d" />
  <br><em>Figure 3.10 — Group empty before the request.</em>
</p>

### Step 7 — Request and verify delivery

**My Access → Access packages → SC300-Lab-Access-Package → Request** with justification.
Request history reached **Delivered**; the participant reappeared as a group member.

<p align="center">
  <img width="711" height="394" alt="image" src="https://github.com/user-attachments/assets/7ae3f17e-2943-4653-a9f3-856de5551518" />
  <br><em>Figure 3.11 — Request with business justification.</em>
</p>

<p align="center">
  <img width="846" height="191" alt="image" src="https://github.com/user-attachments/assets/bacdea18-b6ab-4ca8-b720-347f7056dccf" />
  <br><em>Figure 3.12 — Request history: Delivered.</em>
</p>

<p align="center">
  <img width="721" height="198" alt="image" src="https://github.com/user-attachments/assets/7cdaf8af-4b95-441d-941d-cd004ee43e45" />
  <br><em>Figure 3.13 — Group membership provisioned by the access package.</em>
</p>

### Step 8 — Remove the assignment and restore the baseline

Removed the Delivered assignment → group empty again. Re-added the participant as the direct member.
Removed the temporary Catalog creator delegation. 

<p align="center">
  <img width="697" height="222" alt="image" src="https://github.com/user-attachments/assets/38914904-7ed3-4212-a96f-03a0aff4695d" />
  <br><em>Figure 3.14 — No active package assignment.</em>
</p>

<p align="center">
  <img width="710" height="215" alt="image" src="https://github.com/user-attachments/assets/9c85ce03-6657-45a7-82a9-00fe6bc87d02" />
  <br><em>Figure 3.15 — Membership removed by deprovisioning.</em>
</p>

<p align="center">
  <img width="718" height="205" alt="image" src="https://github.com/user-attachments/assets/1c88798a-a92c-466b-8604-50ae6d7598a5" />
  <br><em>Figure 3.16 — Original direct membership restored; ownership retained.</em>
</p>

<p align="center">
  <img width="749" height="254" alt="image" src="https://github.com/user-attachments/assets/ca96c9bc-ffc7-46ca-add5-8dece0503d09" />
  <br><em>Figure 3.17 — Temporary Catalog creator delegation removed.</em>
</p>

## Verification

- [ ] One licensed person configured and requested the basic internal package
- [ ] Saved policy has one requester, no approval, and one-day expiry
- [ ] Request reached Delivered and group membership appeared
- [ ] Assignment removal removed that membership
- [ ] Original direct membership and ownership restored; unrelated resources preserved
- [ ] Temporary delegation (and any added admin role) removed
- [ ] One-day automatic expiry: not waited out (NOT TESTED)

## Cleanup

- **Catalog / package / policy:** Kept for inspection; no active assignments
- **Group:** Baseline restored on <YYYY-MM-DD>
- **Delegation:** Catalog creator removed on <YYYY-MM-DD>

## Lessons learned
- Privileged Role Administrator manages directory roles and PIM, but not Entitlement Management;
  delegating Catalog creator required Global Administrator (or Identity Governance Administrator).
- Group ownership and catalog ownership are separate. Group ownership was needed to add the group
  to the catalog; provisioning afterward is handled by the Entitlement Management service.
- "Submitted" is not proof; Delivered plus an actual group membership change is.
- Removing an access package assignment removes the access it provisioned.
  
## Privacy note

Tenant IDs, object IDs, request/correlation IDs, IP addresses, and full UPNs are blurred in all
screenshots. No credentials, MFA codes, or tokens appear in this repository.
