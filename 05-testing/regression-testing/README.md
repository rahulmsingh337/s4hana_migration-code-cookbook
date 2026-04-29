# Regression Testing

---

## The Core Problem

Custom code remediation changes behavior. Even a simple field rename in a SELECT introduces risk. Regression testing proves that remediated objects produce the same output as the ECC originals.

The challenge: most ECC systems have minimal automated test coverage, so regression testing often starts from scratch.

---

## Regression Testing Strategy Options

### Option 1: Manual Script-Based Testing
- Create test scripts for each critical business process
- Execute on ECC → record results
- Execute same script on S/4HANA → compare
- **Good for:** UAT; key user involvement
- **Bad for:** High volume; repeatable execution

### Option 2: ABAP Unit Tests (Automated)
- Write ABAP unit tests for remediated classes and function modules
- Run in CI/CD pipeline (if established)
- **Good for:** Developer-owned logic; repeatable
- **Bad for:** Existing programs without testable architecture

### Option 3: SAP Solution Manager / CBTA
- Capture UI-level test scripts using CBTA (Component Based Test Automation)
- Replay against S/4HANA
- **Good for:** Fiori + GUI process chains
- **Bad for:** Requires Solution Manager infrastructure; setup cost is high

### Option 4: Third-Party Tools (Tricentis, Worksoft)
- Purpose-built SAP regression testing
- Existing test libraries for standard SAP processes
- **Good for:** Large enterprises; faster baseline coverage
- **Bad for:** License cost; custom code still needs manual scripting

---

## ABAP Unit Test Pattern for Remediated Objects

```abap
CLASS z_test_fi_report_remediator DEFINITION
  FOR TESTING
  DURATION SHORT
  RISK LEVEL HARMLESS
  FINAL.

  PRIVATE SECTION.
    METHODS: setup,
             test_acdoca_query_returns_correct_count FOR TESTING,
             test_total_amount_matches_expected       FOR TESTING.

    DATA: mo_cut TYPE REF TO zcl_fi_open_items_reader.
ENDCLASS.

CLASS z_test_fi_report_remediator IMPLEMENTATION.
  METHOD setup.
    mo_cut = NEW zcl_fi_open_items_reader( ).
  ENDMETHOD.

  METHOD test_acdoca_query_returns_correct_count.
    " Arrange
    DATA(lv_bukrs) = CONV bukrs( '1000' ).
    DATA(lv_gjahr) = CONV gjahr( '2023' ).

    " Act
    DATA(lt_result) = mo_cut->get_open_items(
      iv_bukrs = lv_bukrs
      iv_gjahr = lv_gjahr ).

    " Assert — validate count matches known test data
    cl_abap_unit_assert=>assert_not_initial(
      act = lt_result
      msg = 'Result set must not be empty for test company code' ).
  ENDMETHOD.

  METHOD test_total_amount_matches_expected.
    DATA(lt_result) = mo_cut->get_open_items(
      iv_bukrs = '1000'
      iv_gjahr = '2023' ).

    DATA lv_total TYPE dmbtr.
    LOOP AT lt_result INTO DATA(ls_line).
      lv_total = lv_total + ls_line-dmbtr.
    ENDLOOP.

    " Known expected value from ECC baseline run
    cl_abap_unit_assert=>assert_equals(
      exp = CONV dmbtr( '1234567.89' )
      act = lv_total
      msg = 'Total amount must match ECC baseline' ).
  ENDMETHOD.
ENDCLASS.
```

---

## Test Data Management

Regression testing is only as good as your test data:

- **Use a copy of production data** in your test client for regression — sanitized if required for data privacy
- **Freeze the dataset** — test results must be comparable; don't run regression on actively changing data
- **Document the baseline** — what did ECC return for this process on this date with this data?

---

## Regression Test Scope Prioritization

You won't test everything. Prioritize:

| Priority | Criteria |
|---|---|
| P1 | Financial posting programs (anything that touches ACDOCA) |
| P1 | Year-end / period-end processes |
| P1 | Customer-facing output (billing, delivery) |
| P2 | Custom reports used by management |
| P2 | Interface programs (IDoc, RFC, API) |
| P3 | Internal operational reports |
| P4 | Rarely used legacy programs |
