# Proposal

## Why

AWS Marketplace supports software free trials on paid single-AMI public offers. awsmp cannot configure or preserve these terms through its YAML workflow. Sellers must choose the trial duration and the instance types that qualify. The paid rates must not change.

## What Changes

- Add an offer-level `free_trial_days` field and a per-instance `free_trial` opt-in. They apply to paid hourly and hourly-plus-annual public offers.
- Generate trial grants only for the selected instance types.
- Preserve the live trial terms when an update does not configure a trial.
- Show trial changes in the configuration diff, the download, and the dry-run output.
- Require the existing price-change opt-in to change a trial.
- Do not change private offers, free listings, or monthly subscription pricing.
- Trial removal is out of scope until AWS confirms that it supports removal.

## Capabilities

### New Capabilities

- `single-ami-free-trial-pricing`: Configure, preserve, and inspect free-trial terms on public single-AMI offers.

### Modified Capabilities

None.

## Impact

This change affects these areas:

- Public-offer YAML validation.
- Marketplace Catalog pricing changesets.
- Driver pricing comparison.
- Offer configuration import, export, and documentation.

It needs no new dependencies and no new CLI flags. It adds optional fields to the public-offer YAML schema. AGENTS.md requires approval for schema changes, so record that approval before Phase B.
