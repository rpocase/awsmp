# Single-AMI Free Trial Pricing

## Purpose

Let sellers configure and inspect a software free trial. The trial applies to selected instance types on a paid public single-AMI offer. The paid rates do not change.

## ADDED Requirements

### Requirement: Configure trial duration and eligible instance types

For paid hourly and hourly-plus-annual public single-AMI offers, awsmp SHALL accept `offer.free_trial_days` as an integer from 5 through 31. awsmp SHALL accept `free_trial: true` on individual `offer.instance_types` entries. A configured trial SHALL have at least one opted-in instance type. An opt-in SHALL require a duration.

#### Scenario: Enable a trial for a subset of instance types

- **WHEN** a paid offer sets `free_trial_days: 21` and opts in one of two active instance types
- **THEN** the pricing update contains one `FreeTrialPricingTerm` with duration `P21D`
- **AND** the term has a grant for only the opted-in instance type
- **AND** the pricing update retains the normal hourly rates and any annual rates

#### Scenario: Reject invalid or unsupported trial configuration

- **WHEN** a configuration has one of these faults:
  - It opts in without a duration.
  - It gives a duration outside the allowed range.
  - It gives no eligible types.
  - It opts in an instance type that is not in `offer.instance_types`.
  - It requests a trial on a free offer (every hourly price is 0) or on a monthly subscription offer.
- **THEN** awsmp reports a configuration error and submits no changeset

### Requirement: Preserve unmanaged trials during pricing updates

If the local configuration does not request trial management, awsmp SHALL preserve any live trial term when it sends a replacement pricing document. An explicitly configured trial SHALL replace the whole grant list. awsmp SHALL NOT infer trial removal from an omitted trial or from an empty grant list.

#### Scenario: Update paid pricing without managing the trial

- **WHEN** an existing offer has a trial and a pricing update omits the trial settings
- **THEN** the generated pricing update retains the live trial term unchanged

#### Scenario: Keep a live trial through an unrelated update

- **WHEN** an existing offer has a trial and the update changes only instance types or rates
- **THEN** the read path does not drop or reject the live trial term
- **AND** the replacement pricing terms contain the raw live trial term

#### Scenario: Restrict a dimension with a live trial grant

- **WHEN** an update would restrict an instance type that an unmanaged live trial grants
- **THEN** awsmp rejects the update
- **AND** awsmp tells the seller to provide an explicit, valid trial configuration before the seller restricts that instance type

#### Scenario: Replace trial eligibility

- **WHEN** the seller explicitly configures a valid trial with a different grant set
- **THEN** the generated trial term includes exactly the opted-in dimensions
- **AND** the term does not include the union of the local and live grant sets

### Requirement: Detect and guard standalone trial changes

awsmp SHALL detect changes to the trial duration or to the eligible dimensions independently of instance-type changes and paid rate changes. awsmp SHALL ignore grant order. A trial change SHALL require the existing price-change opt-in. A dry-run SHALL show the resulting pricing payload and SHALL NOT submit it.

#### Scenario: Change only the trial duration

- **WHEN** a seller updates only the trial duration
- **THEN** awsmp detects a pricing change
- **AND** awsmp rejects the change when the seller does not give `--allow-price-change`
- **AND** when the seller gives the opt-in and `--dry-run`, awsmp shows the updated trial together with the unchanged paid terms and submits no changeset

#### Scenario: Both update commands guard trial changes

- **WHEN** a seller changes only the trial through the public-offer `update` or `update-instance-type` command
- **THEN** both commands detect the change and apply the same guard

#### Scenario: Reorder an unchanged grant list

- **WHEN** the trial duration and the eligible dimensions are unchanged and only the grant order differs
- **THEN** awsmp does not generate a pricing update for the trial

### Requirement: Inspect and download the trial configuration

awsmp SHALL export the duration and the opted-in types of a supported live trial through the public-offer configuration download. awsmp SHALL show explicitly configured trial differences in the live-versus-local diff. awsmp SHALL NOT report an unmanaged trial as a requested removal.

#### Scenario: Private offers ignore the trial

- **WHEN** a seller creates a private offer for a product whose public offer has a trial
- **THEN** the private-offer pricing contains no trial term

#### Scenario: Round-trip a live trial

- **WHEN** a seller downloads a supported live trial and compares the resulting configuration with the unchanged listing
- **THEN** the YAML contains the live duration and the opt-ins for the granted instance types
- **AND** the comparison reports no trial difference

#### Scenario: Compare a changed grant set

- **WHEN** local YAML explicitly opts different instance types into the live trial and changes no rates
- **THEN** the diff reports the eligibility change
