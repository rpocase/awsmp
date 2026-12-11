# Tasks

## 1. Add configuration and payload support

- [ ] 1.1 Add validation for the offer-level duration and the per-instance opt-in.
  - Enforce the rules in `Offer` (`awsmp/models.py`). Define a free offer as one where every hourly price is 0.
  - Reject an opt-in on an instance type that is not in `offer.instance_types`.
  - Add model tests for a valid subset, for the inclusive duration boundaries, for invalid field combinations, and for unsupported base pricing.
  - Document the YAML example, including `free_trial_days: ~` for an unmanaged trial. Validate it with the offer model.
- [ ] 1.2 Extend the public pricing builder to carry a trial term together with the normal paid terms.
  - Verify the exact selected grants and the retained hourly and annual rate cards for both supported models.
  - Verify that private-offer payloads do not change when no trial is supplied.
  - Verify that a trial term does not change `Offer.get_offer_type_from_offer_terms`.

## 2. Preserve live trials (safety path)

- [ ] 2.1 Widen the live-term reads so a live trial is not dropped.
  - Add `FreeTrialPricingTerm` to the term allow-list in `get_full_response` (`_driver.py`).
  - Add a typed trial term to the `EntityModel.Terms` union (`models.py`) in the same change. Widening only the filter makes `EntityModel` fail validation.
- [ ] 2.2 Preserve unmanaged live terms in `_get_instance_type_changeset_and_pricing_diff`.
  - Pass the raw live trial term from `get_entity_details(self.offer_id)["Terms"]` into the replacement pricing terms. Do not round-trip it through the typed model.
  - Reject conflicts with newly restricted dimensions before submission.
  - Test an unrelated pricing update. The trial and the historical rate cards must stay.
  - Test a restriction that must fail before submission.
  - Test a type that stays restricted from an earlier update and that an unmanaged grant still names.
- [ ] 2.3 Test that private-offer creation ignores trial terms.
  - `build_pricing_rows_from_offer` skips unknown term types. Private offers intentionally do not inherit the trial.

## 3. Manage trial updates

- [ ] 3.1 Detect changes to the duration and the grant set independently of paid rates.
  - Add a trial-changed flag to `instance_configuration_changed` in `_get_pricing_diff`. Reuse `--allow-price-change`.
  - Include the trial details in `AmiPriceChangeError` messages.
  - Extend the "nothing to update" check so a trial-only change does not return `None`.
  - Reject an opt-in on a type that local config removes.
- [ ] 3.2 Add mocked tests.
  - Cover trial-only updates, reordered unchanged grants, misconfigured updates, and dry-run output with no submission.
  - Run each case through both `AmiProduct.update` and `AmiProduct.update_instance_types`.
  - Document the unmanaged behavior, the existing flag, and the absence of trial removal.

## 4. Support inspection and round-trip

- [ ] 4.1 Add trial support to the configuration download and to the live-versus-local diff.
  - Export the duration and the opt-ins in `_convert_terms_to_dict`.
  - Verify the round-trip.
  - Verify that the diff shows changed eligibility or duration.
  - Verify that an omitted trial does not cause a false removal.
  - Verify safe handling of terms outside the supported YAML shape.
  - Document that the trial covers software charges and not EC2 infrastructure.

## 5. Verify integration

- [ ] 5.1 Run the focused model, changeset, driver, and CLI tests. Then run `tox -e lint`, `tox -e test`, and the full `tox` matrix. The pricing and payload changes are shared.
  - Do not submit live changesets.
