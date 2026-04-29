# ABAP Test Cockpit (ATC) — S/4HANA Configuration

---

## What ATC Does

ATC is SAP's static code analysis tool. For S/4HANA migration, it identifies custom code that:
- References deleted or deprecated objects
- Uses syntax incompatible with S/4HANA
- Uses SQL patterns that perform poorly on HANA
- Violates clean core / ABAP Cloud coding guidelines

**Transaction:** `SATC` (ATC configuration), `SE80` (run from object editor)

---

## Setting Up the S/4HANA Check Variant

Default ATC doesn't catch S/4HANA-specific issues. You need the right check variant.

```
1. SATC → Check Variant Management
2. Create new variant or copy SAP_DEFAULT
3. Add the following check categories:
   - S4HANA_READINESS        ← S/4HANA compatibility
   - DB_PERFORMANCE_CHECK    ← HANA SQL performance
   - CUSTOM_CODE_MIGRATION   ← Deprecated table/API access
   - ABAP_CLOUD_READINESS    ← If targeting ABAP Cloud model
4. Set variant as default for migration project
5. Run across all Z/Y objects in development system
```

---

## Running ATC at Scale

For bulk analysis across all custom objects:

```
SATC → Run ATC Check
  → Scope: Package (select your Z-development packages)
  → Check Variant: Your S/4HANA variant
  → Schedule as background job (large codebases can take hours)
```

Export results as XML or CSV for tracking in remediation backlog.

---

## Custom ATC Check: Detecting BSEG/MARD Access

You can write custom ATC checks to enforce project-specific rules. Example: flag any direct SELECT on deprecated tables.

```abap
CLASS z_atc_deprecated_tables DEFINITION
  INHERITING FROM cl_ci_test_scan
  PUBLIC FINAL CREATE PUBLIC.

  PUBLIC SECTION.
    METHODS constructor.
    METHODS run REDEFINITION.

  PRIVATE SECTION.
    CONSTANTS:
      c_deprecated_tables TYPE string VALUE 'BSEG MARD MSEG MKPF BSIS BSAS'.
ENDCLASS.

CLASS z_atc_deprecated_tables IMPLEMENTATION.
  METHOD constructor.
    super->constructor( ).
    description = 'Direct access to deprecated S/4HANA tables'.
    category    = 'S4H_CUSTOM'.
    version     = '001'.
    position    = 1.
  ENDMETHOD.

  METHOD run.
    " Scan SELECT statements in the object
    LOOP AT ref_scan->statements INTO DATA(ls_stmt)
      WHERE keyword = 'SELECT'.
      " Check if FROM clause references deprecated tables
      DATA(lv_stmt_text) = ls_stmt-str.
      LOOP AT string_utilities=>split( lv_stmt_text ) INTO DATA(lv_word).
        IF c_deprecated_tables CS lv_word.
          inform(
            p_sub_obj_type = c_type_include
            p_sub_obj_name = get_include( )
            p_line         = ls_stmt-row
            p_kind         = warning
            p_test         = myname
            p_code         = '001'
            p_param_1      = lv_word ).
        ENDIF.
      ENDLOOP.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

> This is a simplified example. Real ATC check development uses the scan iterator API — refer to SAP documentation on `CL_CI_TEST_SCAN`.

---

## ATC Finding Priority Mapping

Use this to convert ATC severity into project priority:

| ATC Severity | ATC Category | Project Priority | Action |
|---|---|---|---|
| Error | S/4HANA Compatibility | P1 — Critical | Fix before sandbox conversion |
| Error | ABAP Syntax | P1 — Critical | Fix immediately |
| Warning | Deprecated API | P2 — High | Fix before UAT |
| Warning | HANA Performance | P2 — High | Fix before performance test |
| Information | Code style | P3 — Low | Fix if time permits |

---

## Exemptions

Not all ATC findings need to be fixed immediately. Document exemptions formally:

- Object will be retired before go-live → exempt with retirement date
- Compatibility view acceptable for go-live → exempt with post-go-live remediation date
- False positive identified → exempt with justification

Use `SATC → Exemption Management` to register exemptions. Exemptions without justification will be challenged in audit.
