# Selected Project Case Examples

These scenarios are paraphrased from actual manual QA test-case sheets. Project names are included at my direction. The original case IDs, internal links, login data, employee names, customer or participant details, financial test values, screenshots, and execution records are omitted. All example inputs are fictional or described by category only.

## Brookfield Universal Funds

### BU-01 — Conditional form section appears for an affirmative answer

**Source area:** Individual/IRA and Entity subscriber forms  
**Type:** Functional / decision-table coverage

**Precondition:** Open the relevant form with safe test data.

**Steps**
1. Answer Question 6 with `Yes`.
2. Review the form sections and available document actions.
3. Repeat for both Individual/IRA and Entity forms.

**Expected result:** Annex J becomes visible with its expected download and upload actions for both form types.

### BU-02 — Conditional form section stays hidden for negative or unanswered answers

**Type:** Negative / boundary

**Steps**
1. Answer Question 6 with `No` and review the form.
2. Repeat with Question 6 unanswered.
3. Repeat for both Individual/IRA and Entity forms.

**Expected result:** Annex J remains hidden when the answer is `No` or blank.

### BU-03 — Starting a new subscription requires a fund selection

**Source area:** Production smoke checks

**Steps**
1. Open the dashboard and start a new subscription.
2. Check that available fund options populate the selection list.
3. Before choosing an option, check the Start button.
4. Select an available fund and check the Start button again.

**Expected result:** The available options appear; Start remains disabled until a fund is selected and becomes enabled after selection.

## Penn Mutual

### PM-01 — Create a CSIO Guaranteed Issue plan

**Type:** End-to-end / functional

**Precondition:** A safe test account and valid fictional employer/case context are available.

**Steps**
1. Open the plan creation workflow.
2. Select product type `CSIO` and issuance type `Guaranteed Issue`.
3. Save the plan.

**Expected result:** The plan is created and displays the selected product and issuance metadata.

### PM-02 — Start the insured enrollment flow from a test plan

**Precondition:** A CSIO Guaranteed Issue test plan has safe test census and illustration data.

**Steps**
1. Open the plan’s participant area.
2. Select a test insured and initiate enrollment.
3. Open the enrollment flow using the test invitation.

**Expected result:** Enrollment opens with the expected participant information and the Guaranteed Issue steps.

### PM-03 — Grantor information can be skipped when optional

**Precondition:** The trust path is selected and the trust information step is complete.

**Steps**
1. Continue to the Grantor Information page.
2. Leave the grantor list empty.
3. Continue to the next step.

**Expected result:** The flow advances without requiring a grantor when that information is optional.

## Prosperity Life Income Calculator

### PLC-01 — Validate the updated withdrawal percentage label in the PDF

**Precondition:** A calculation has been completed using safe fictional inputs.

**Steps**
1. Download the calculation PDF.
2. Find the withdrawal percentage column in the results table.
3. Review its label, displayed value, and alignment.

**Expected result:** The column uses the updated label `Guaranteed Annual Withdrawal Percentage`, displays the expected calculated value, and remains legible in the PDF.

### PLC-02 — Validate the product-specific form number in the PDF footer

**Steps**
1. Generate a PDF for each supported product variant using fictional inputs.
2. Review the footer on the first page and any later pages.

**Expected result:** The correct configured form number appears consistently for the selected product variant. Actual form numbers are intentionally omitted from this portfolio.

## Farm Family Call Center Portal

### FF-01 — Verify core call controls during an active test call

**Precondition:** An authorized test agent is signed in and an inbound test call is available. Do not use real caller data.

**Steps**
1. Receive the test call and confirm the Intake Call screen appears.
2. Check the active call status.
3. Use Mute, then Hold, and confirm each control changes the call state as expected.
4. Open Transfer and review the available warm and cold transfer actions without selecting a real person.

**Expected result:** The call opens on the intake screen, shows the expected active status, responds to Mute and Hold, and presents the supported transfer choices.

### FF-02 — Verify linked-policy modal and page-size control

**Precondition:** Caller Verification is open with a fictional test record.

**Steps**
1. Open Linked Policies.
2. Change the page-size selection to `10 per page`.
3. Review the visible rows and select a safe test policy.

**Expected result:** The modal opens, the requested page size is applied, and the selected test policy is associated with the intended caller context.

## How to read these examples

These are rewritten portfolio samples based on test scenarios from my project sheets. Detailed execution outcomes are omitted because they belong to the original project records. In a real team, I record the actual result, status, build/environment, and permitted evidence for each test run.
