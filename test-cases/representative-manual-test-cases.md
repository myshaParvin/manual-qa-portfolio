# Representative Manual Test Cases

> Generalized, fictional examples for portfolio demonstration. These are not original client test cases or execution records.

## TC-001 — Required field validation

**Priority:** High  
**Type:** Functional / negative  
**Preconditions:** The user can open the fictional submission form.

**Steps**
1. Leave a required field blank.
2. Complete the other required fields with valid fictional values.
3. Submit the form.

**Expected result**
- The form is not submitted.
- The missing field is identified with a clear validation message.
- Values already entered in other fields are retained.

**Portfolio sample status:** Illustrative; not executed in this repository.

## TC-002 — Boundary values for a calculator

**Priority:** High  
**Type:** Functional / boundary  
**Preconditions:** The supported minimum and maximum input rules are documented.

**Steps**
1. Enter the documented minimum allowed value and calculate.
2. Enter the documented maximum allowed value and calculate.
3. Try one value below the minimum and one above the maximum.

**Expected result**
- Allowed boundary values are accepted and produce results consistent with the documented rule.
- Out-of-range values are rejected or clearly explained.
- No stale result from a previous calculation is shown as the new result.

**Portfolio sample status:** Illustrative; not executed in this repository.

## TC-003 — Invalid file structure on upload

**Priority:** Medium  
**Type:** Negative / validation  
**Preconditions:** A fictional upload workflow accepts a documented file format.

**Steps**
1. Select a file with an unsupported format or missing required columns.
2. Submit the upload.
3. Review the result and any error details.

**Expected result**
- The upload is rejected without partially creating a record.
- The user receives a useful explanation of the format or fields required.
- The page remains usable and allows a corrected file to be selected.

**Portfolio sample status:** Illustrative; not executed in this repository.

## TC-004 — Dashboard filter and summary consistency

**Priority:** High  
**Type:** Functional / regression  
**Preconditions:** The dashboard contains fictional records with known categories and totals.

**Steps**
1. Record the initial displayed total.
2. Apply a category filter.
3. Compare the visible records and summary with the expected subset.
4. Clear the filter.

**Expected result**
- Only records matching the selected category are shown.
- Summary values reflect the filtered records according to the product's stated behavior.
- Clearing the filter restores the original result set and totals.

**Portfolio sample status:** Illustrative; not executed in this repository.

## TC-005 — Restricted user access

**Priority:** High  
**Type:** Authorization / negative  
**Preconditions:** A fictional restricted account is available and the permission rules are documented.

**Steps**
1. Sign in with the restricted account.
2. Navigate to the relevant page using the normal interface.
3. If a direct route is known in the test environment, try to open it while signed in.

**Expected result**
- Restricted actions and data are unavailable to this account.
- The application presents an appropriate access message or safe redirect.
- No protected information is exposed in the page or response.

**Portfolio sample status:** Illustrative; not executed in this repository.

## Execution record template

For an actual project run, record the test date, build/environment, tester, actual result, status (`Pass`, `Fail`, or `Blocked`), and evidence reference according to the project's data-handling rules.
