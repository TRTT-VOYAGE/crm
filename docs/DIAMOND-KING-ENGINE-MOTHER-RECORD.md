# Diamond King Engine — Mother Record

- Repository: `TRTT-VOYAGE/crm`
- Repository role: Owner-controlled fork / CRM platform reference
- Upstream: `frappe/crm`
- Visibility: public; fork provenance verified from GitHub repository metadata
- Default branch: `develop`
- README inspection: PASS
- Licence: GNU Affero General Public License v3.0 (AGPL-3.0)
- Root agent guidance: present; Frappe CRM architecture, API conventions, frontend/backend tests and integration rules apply.

## Verified repository purpose

The README describes Frappe CRM as a sales/customer-relationship management application built on the Frappe ecosystem. The agent guidance identifies Python backend APIs, DocTypes, integrations and a Vue frontend, with separate server, frontend and browser test locations.

## Engine relationship

- Parent: DIAMOND KING ENGINE portfolio index.
- Relationship: `portfolio_metadata_only`.
- Potential future role: CRM capability reference for TRTT-CLIENTFLOW and the CRM/ERP roadmap, subject to a separate architecture and licence review.
- Technical/API/runtime/data/deployment integration: NOT VERIFIED.

## Governance and provenance

This is a fork of `frappe/crm`, not an original TRTT implementation. No source code, customer records, assets, credentials or private data are copied by this Mother record. AGPL-3.0 obligations and upstream notices must be reviewed before any distribution, modification or network-service reuse. Follow the repository's API conventions and testing guidance for future code changes.

## Evidence and limits

- README read: PASS.
- Agent guidance read: PASS.
- Fork parent and public visibility: PASS.
- Existing canonical Mother record: NOT FOUND at inspection.
- Matching Mother PR search: no result returned.
- Tests: NOT RUN (documentation-only).
- CRM runtime, data isolation, migrations, integrations, permissions and deployment: NOT TESTED.

## Next-generation candidates

1. Compare CRM workflows with TRTT-CLIENTFLOW requirements without copying upstream source.
2. Map data ownership, tenancy, privacy and migration boundaries.
3. Define a reproducible integration contract and test plan before any shared runtime.

This record registers the Owner's fork as a CRM reference only; it does not claim a live TRTT CRM integration.