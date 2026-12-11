# Design

## Context

`awsmp` builds a complete `UpdatePricingTerms` document when public-offer rates or instance types change. The Catalog API replaces the existing pricing terms. A new YAML field alone could therefore drop a live trial from an existing update. To prevent this, the live trial must pass through every update.

These parts must recognize the trial term:

- The current offer model.
- The pricing change detection.
- The downloadable entity model.

## Goals / Non-Goals

**Goals:**

- Keep trial eligibility separate from paid rates.
- Reconcile managed and unmanaged trials safely.
- Make trial-only changes visible through the existing commands.

**Non-Goals:**

- A separate trial CLI.
- Trial removal.
- A configurable `MaxQuantity`.
- Changes to private-offer CSVs and pricing.

## Decisions

1. **Keep the duration on the offer. Keep eligibility on the instance type.**
   - Validate the integer range and the cross-field rules in the public-offer configuration.
   - An explicit trial selects the complete set of active grants.
   - A missing or null duration with no opt-ins leaves the trial unmanaged.
   - This design needs no second list of instance type names. It does not treat every active type as eligible.
2. **Add the trial to the paid offer. Do not change the pricing model.**
   - Serialize the duration as `P<n>D`.
   - Use the names of the opted-in instance types as `DimensionKey` values.
   - Keep `PricingModel: Usage`, the hourly rate card, and the annual term (if present).
   - Keep trial data out of the base pricing model classification and out of the private-offer path.
   - The generic API documents an optional `MaxQuantity`. Do not assume that a per-grant quantity of `1` implements the AWS rule of one instance per trial.
3. **Reconcile trials before you build replacement pricing terms.**
   - Read the raw live offer terms together with the existing rate cards. `_get_instance_type_changeset_and_pricing_diff` already reads them from `get_entity_details(self.offer_id)["Terms"]`.
   - Use the raw term for preservation. Use typed models only for download and diff.
   - When the trial is unmanaged, pass the live trial term through unchanged. The exception is a grant that conflicts with a dimension restriction in the same update.
   - Do not copy preserved historical rate-card dimensions into new trial grants.
   - When the trial is managed, compare the duration and the grants. Ignore the grant order.
   - Detect trial-only updates and reuse the existing price-change guard.
   - A no-op must stay a no-op. The "nothing to update" check must include the trial, so a trial-only change does not return `None`.
   - Add a trial-changed flag to `instance_configuration_changed` in `_get_pricing_diff`. Include trial details in `AmiPriceChangeError` messages.
   - `update` and `update_instance_types` share this logic. Test both paths.
4. **Use a typed trial term for download and diff.**
   - Add `FreeTrialPricingTerm` to the term allow-list in `get_full_response` and to the `EntityModel.Terms` union in the same change. Either one alone breaks the read path.
   - Include the trial term in the live terms that the configuration view uses.
   - Compare the duration and the grant set as one unit. Do not compare by position in the term array.
   - Export the duration and mark the granted instance types.
   - If a live term cannot be represented without loss in the supported YAML shape, do not flatten it silently.
   - Do not treat an unmanaged trial as a local removal request.

5. **Private offers do not inherit the trial.**
   - `build_pricing_rows_from_offer` skips unknown term types. Keep that behavior and test it.
   - A trial term must not change `Offer.get_offer_type_from_offer_terms`.
6. **Define a free offer as every hourly price equal to 0.**
   - Enforce the rule in `Offer` validation.
   - An opt-in on a type that is not in `offer.instance_types` is a configuration error.

## Delivery order

Ship in two phases. Phase A preserves live trials (tasks 2.x and the read-path part of 4.1). It prevents data loss and needs no new YAML fields. Phase B adds configuration and management (tasks 1.x, 3.x, and the rest of 4.1).

## Risks / Trade-offs

- **Restrictions on published offers:**
  - The [seller guide](https://docs.aws.amazon.com/marketplace/latest/userguide/pricing-ami-products.html#free-trial) documents how to add trials to existing listings.
  - [The blog](https://aws.amazon.com/blogs/awsmarketplace/automate-pricing-aws-marketplace-resources-catalog-api/) shows a trial-only example.
  - Confirm the paid combinations and any restriction on edits to a live trial out of band before you claim support.
  - Show AWS rejections to the user. Do not fall back to a trial-only or trial-free document.
- **Unrelated updates can overwrite the trial state:**
  - When the trial is unmanaged, preserve the raw live term.
  - Fail before submission if the term would grant a newly restricted dimension.
  - Do not change the existing rate-card preservation.
- **Offer selection:**
  - The current resolver takes the first untargeted offer.
  - Confirm that the documented workflow updates the existing paid offer and targets it unambiguously.
  - Do not assume that a separate trial-only offer is interchangeable with the paid offer.

## Migration Plan

Existing YAML needs no migration. Sellers opt in when they add the duration and eligibility fields. Clients that cannot preserve trials must not run pricing updates against trial-enabled offers.
