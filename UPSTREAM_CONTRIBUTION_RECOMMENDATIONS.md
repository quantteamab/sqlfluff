# Upstream Contribution Recommendations
## Collate-SQLFluff → SQLFluff Upstream

**Generated:** 2025-11-18

This document provides a prioritized list of commits from the collate-sqlfluff fork that should be contributed back to the upstream sqlfluff project.

---

## Priority 1: High-Impact, Production-Ready Commits

These commits add significant functionality, have comprehensive test coverage, and are ready for immediate submission to upstream.

### 1. Redshift: Handle quoted, system and array types
- **Commit:** `a2c32da8d4a00f24ded3c8461bb21acc301e13b9`
- **Author:** Mohit Tilala <63147650+mohittilala@users.noreply.github.com>
- **Date:** 2025-10-15
- **Impact:** HIGH - 9 files changed, 819+ insertions
- **Description:** Adds comprehensive support for Redshift type system including quoted identifiers as types, system-defined types, and array types in CAST operations
- **Test Coverage:** Excellent - includes 3 new test files with comprehensive fixtures
- **Files Modified:**
  - `src/sqlfluff/dialects/dialect_redshift.py`
  - `src/sqlfluff/dialects/dialect_redshift_keywords.py`
  - Test fixtures for array types, quoted identifiers, and system types
- **Recommendation:** Submit as standalone PR to upstream immediately
- **Notes:** This fills a critical gap in Redshift support and is well-tested

### 2. Trino: Handle create view statements
- **Commit:** `a6258d836af1ac80eb0028b996a4ccaf3d52ddc1`
- **Author:** Mohit Tilala <tilalamohit123@gmail.com>
- **Date:** 2025-10-01
- **Impact:** HIGH - 4 files changed, 322+ insertions
- **Description:** Adds support for Trino CREATE VIEW statements with security definitions (DEFINER/INVOKER)
- **Test Coverage:** Excellent - comprehensive test fixtures
- **Files Modified:**
  - `src/sqlfluff/dialects/dialect_trino.py`
  - `src/sqlfluff/dialects/dialect_trino_keywords.py`
  - `test/fixtures/dialects/trino/create_view.sql`
  - `test/fixtures/dialects/trino/create_view.yml`
- **Recommendation:** Submit as standalone PR to upstream
- **Notes:** Unique to collate fork, fills critical Trino dialect gap

### 3. Teradata: Allow `with check option` clause in create view
- **Commit:** `78903a7e264ad666dc629afca878f89bc2e74376`
- **Author:** Mohit Tilala <tilalamohit123@gmail.com>
- **Date:** 2025-05-27
- **Impact:** MEDIUM-HIGH - 3 files changed, 265+ insertions
- **Description:** Adds WITH CHECK OPTION clause support in Teradata CREATE VIEW statements (standard SQL feature)
- **Test Coverage:** Good - dedicated test fixtures
- **Files Modified:**
  - `src/sqlfluff/dialects/dialect_teradata.py`
  - `test/fixtures/dialects/teradata/create_view_with_check_option.sql`
  - `test/fixtures/dialects/teradata/create_view_with_check_option.yml`
- **Recommendation:** Submit as standalone PR to upstream
- **Notes:** Standard SQL feature, well-implemented

### 4. Snowflake: Add support for CORTEX SEARCH SERVICE
- **Commit:** `28704687a0cab32b5da79e5e8f1a2c6b5d754d5b`
- **Author:** Arne Mauser
- **Date:** 2025-02-08
- **PR:** #6639
- **Impact:** MEDIUM - New Snowflake feature
- **Description:** Adds support for Snowflake CORTEX SEARCH SERVICE
- **Recommendation:** Submit to upstream
- **Notes:** New Snowflake AI/ML feature

### 5. Snowflake: Dynamic Table improvements
- **Commits:**
  - `daec8eda4` - Fix Snowflake Dynamic table Missing Options
  - `cb8852927` - fix clone dynamic tables
- **Author:** ulixius9
- **Date:** 2025-03-26
- **Impact:** MEDIUM - Fixes for Snowflake Dynamic Tables
- **Description:** Fixes missing options and clone support for Snowflake Dynamic Tables
- **Recommendation:** Combine into single PR and submit to upstream
- **Notes:** Should be merged with related Dynamic Table work

### 6. AL03: Lint for missing aliases on subqueries
- **Commit:** `766bba400`
- **Author:** Cameron
- **Date:** 2025-02-22
- **PR:** #6666
- **Impact:** MEDIUM - New linting rule
- **Description:** New rule to enforce aliases on subqueries
- **Recommendation:** Submit to upstream as new rule
- **Notes:** Improves code quality enforcement

---

## Priority 2: Valuable Dialect Enhancements

These commits add important dialect features and should be submitted after reviewing current upstream state.

### Snowflake Features (7 commits by LoganPrice344)

#### 7. Fill in Gap in Snowflake `DROP DYNAMIC TABLE`
- **Commit:** `0891e288c`
- **PR:** #6673
- **Date:** 2025-03-01

#### 8. Fill in Gap in Snowflake `ALTER TABLE` Parsing
- **Commits:** `8816cbb8b` (#6654), `1fb1c6d67` (#6671)
- **Date:** 2025-03-01

#### 9. Fill in Gap in Snowflake `CREATE AUTHENTICATION POLICY` Parsing
- **Commit:** `24fc3f9f7`
- **PR:** #6685
- **Date:** 2025-03-01

#### 10. Fill in Gap in Snowflake `Exception` Parsing
- **Commit:** `b50ebd1ea`
- **PR:** #6645
- **Date:** 2025-02-11

#### 11. Allows Snowflake `CREATE ROW ACCESS POLICY` to Parse Quoted Policy Names
- **Commit:** `6666db9ed`
- **PR:** #6648
- **Date:** 2025-02-11

#### 12. Snowflake: Add TITLE parameter support in CREATE STREAMLIT statement
- **Commit:** `ba97309a4`
- **PR:** #6642
- **Author:** Kawashiro Nitori
- **Date:** 2025-02-10

#### 13. Fill in gap in parsing `create user rsa_public_key=...` / snowflake
- **Commit:** `2fd4b0e96`
- **PR:** #6731
- **Author:** Julian Badillo
- **Date:** 2025-03-22

**Recommendation:** Group these Snowflake enhancements and submit as 2-3 focused PRs (security features, DDL enhancements, advanced features)

### BigQuery & Redshift

#### 14. BigQuery: support UNION ALL BY NAME and other new set operator modifiers
- **Commit:** `2e5bd6c53`
- **PR:** #6722
- **Author:** Robin C.
- **Date:** 2025-03-22
- **Recommendation:** Submit to upstream

#### 15. Redshift: Support GROUP BY ALL
- **Commit:** `5179bed18`
- **PR:** #6714
- **Author:** Danny Jones
- **Date:** 2025-03-17
- **Recommendation:** Submit to upstream

### PostgreSQL Enhancements (4 commits by João Filipe Cavichiolo Storrer)

#### 16. Remove `USER` from reserved words in Postgres
- **Commit:** `1d3a0f0d5`
- **PR:** #6707
- **Date:** 2025-03-06

#### 17. Add support for `key: value` syntax in functions in Postgres
- **Commit:** `d307dd251`
- **PR:** #6708
- **Date:** 2025-03-06

#### 18. Adds support for `JoinClauseSegment` in `DeleteStatementSegment` in Postgres
- **Commit:** `9c5d60856`
- **PR:** #6692
- **Date:** 2025-03-01

#### 19. Add support for `WithCompoundStatementSegment` in procedures in Postgres
- **Commit:** `a6c5c8a1e`
- **PR:** #6632
- **Date:** 2025-02-07

**Recommendation:** Submit as 1-2 focused PRs

### TSQL Enhancements

#### 20. Update TSQL Execute Statement for Expressions
- **Commit:** `f7eb5f172`
- **PR:** #6744
- **Author:** Nathan Thorell
- **Date:** 2025-03-23

#### 21. Add support in TSQL for Open Symmetric Key
- **Commit:** `32c6aeff7`
- **PR:** #6736
- **Author:** Nathan Thorell
- **Date:** 2025-03-22

#### 22. TSQL: Add support for OPENQUERY
- **Commit:** `ef213d50f`
- **PR:** #6640
- **Author:** Nathan Thorell
- **Date:** 2025-02-09

#### 23. Add support for `DEFAULT` keyword as function parameter in tsql
- **Commit:** `5bb969da9`
- **PR:** #6663
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-02-22

**Recommendation:** Submit as 1-2 focused PRs

### MySQL Enhancements (3 commits)

#### 24. Adds support for partition options in `ALTER TABLE` statements in MySQL
- **Commit:** `6d6a56332`
- **PR:** #6742
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-03-22

#### 25. Add support for `EVENT` statements in MySQL
- **Commit:** `e230b7c7a`
- **PR:** #6646
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-02-11

#### 26. Add support for `SET NEW.<column>` statements in MySQL
- **Commit:** `bc09bc86f`
- **PR:** #6634
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-02-07

**Recommendation:** Submit as single MySQL enhancement PR

---

## Priority 3: Other Dialect & Rule Improvements

### Other Dialects

#### 27. DuckDB: Adding InsertStatementSegment for DuckDB specifics
- **Commit:** `24c6c7762`
- **PR:** #6740
- **Author:** Nathan Thorell
- **Date:** 2025-03-23

#### 28. SparkSQL: Make colon optional in `STRUCT` datatype
- **Commit:** `1ca5ed37b`
- **PR:** #6739
- **Author:** Matt H
- **Date:** 2025-03-22

#### 29. IN TABLE/CTE and implicit Array, Tuple support for ClickHouse
- **Commit:** `0b3a24b00`
- **PR:** #6667
- **Author:** Filipp Abapolov
- **Date:** 2025-02-22

#### 30. Update oracle reserved keywords
- **Commit:** `5439b5313`
- **PR:** #6730
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-03-22

#### 31. Fix check constraints in `ALTER TABLE` statements in Oracle
- **Commit:** `e1448f8e7`
- **PR:** #6661
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-02-22

### Rules & Documentation

#### 32. ST11: Fix rule name in documentation for `noqa`
- **Commit:** `eed575dbc`
- **PR:** #6668
- **Author:** Cameron
- **Date:** 2025-02-22

### Miscellaneous

#### 33. Add support for Obevo annotations
- **Commit:** `2efc07688`
- **PR:** #6662
- **Author:** João Filipe Cavichiolo Storrer
- **Date:** 2025-02-22

#### 34. Fill in gap in `DECLARE` Syntax
- **Commit:** `c88b265c6`
- **PR:** #6665
- **Author:** LoganPrice344
- **Date:** 2025-02-22

#### 35. feat: Add missing parquet file format keywords to SF dialect
- **Commit:** `7b56a50cf`
- **PR:** #6638
- **Author:** Jeroen Kant
- **Date:** 2025-02-07

---

## Priority 4: Infrastructure & Test Fixes

These should be reviewed to see if they're still relevant for current upstream:

#### 36. Fix tests with Click 8.2
- **Commit:** `cc30de4fc`
- **PR:** #6706
- **Author:** Colin Watson
- **Date:** 2025-03-07

#### 37. Fix tox config so that it supports spaces in the path name
- **Commit:** `004ed009e`
- **PR:** #6726 / #6727
- **Author:** Max Grender-Jones
- **Date:** 2025-03-22

---

## DO NOT SUBMIT

These commits are specific to the collate fork and should NOT be submitted upstream:

- `ee709d2be` - Version bump to 3.3.5 (collate-specific)
- `72638b406` - Fix end of lines in sql fixtures (minor)
- `dc7fd0eaa` - CI: Ignore mypy call-arg for CliRunner mix_stderr (CI-specific)
- `a7db8c2c4` - CI changes & revert 3.8 support removal (CI-specific)
- `9a98b9c36` - Revert "Drop support for Python 3.8 (#6743)" (collate-specific decision)
- `911a6eb3e` - Drop support for Python 3.8 (#6743) (contradictory)
- `410869860` - Cleaning: Remove Todo set tag from Snowflake ALTER TABLE statement (cleanup)

---

## Submission Checklist

Before submitting any commit to upstream, ensure:

1. ✅ **Rebase:** Rebase the commit onto current upstream main (4.0.0a2+)
2. ✅ **Test:** All tests pass with current upstream codebase
3. ✅ **Style:** Code matches current SQLFluff style guidelines
4. ✅ **Documentation:** Update relevant docs if needed
5. ✅ **Changelog:** Add entry to CHANGELOG.md following upstream format
6. ✅ **Credit:** Credit original author(s) in PR description
7. ✅ **Search:** Verify no duplicate PR exists in upstream
8. ✅ **Dependencies:** Check if commit depends on other collate commits
9. ✅ **Conflicts:** Resolve any conflicts with upstream changes
10. ✅ **Review:** Have another developer review before submission

---

## Recommended Submission Order

### Phase 1: Quick Wins (Week 1-2)
Submit these standalone, high-value commits first:
1. Redshift types (`a2c32da8d`)
2. Trino views (`a6258d836`)
3. Teradata check option (`78903a7e2`)

### Phase 2: Snowflake Bundle (Week 3-4)
Group and submit Snowflake enhancements:
- Security features (AUTHENTICATION POLICY, ROW ACCESS POLICY)
- DDL improvements (ALTER TABLE, DROP DYNAMIC TABLE)
- Advanced features (CORTEX, STREAMLIT, Dynamic Tables)

### Phase 3: Multi-Dialect (Week 5-6)
Submit by dialect:
- PostgreSQL bundle (4 commits)
- TSQL bundle (4 commits)
- MySQL bundle (3 commits)

### Phase 4: Remaining (Week 7+)
- BigQuery, Redshift GROUP BY ALL
- DuckDB, SparkSQL, ClickHouse, Oracle
- Rules & infrastructure fixes

---

## Collaboration Notes

### Key Contributors to Contact

Based on commit analysis, these are the main contributors:

1. **Mohit Tilala** (open-metadata org)
   - Top 3 priority commits
   - Redshift, Trino, Teradata expertise

2. **LoganPrice344**
   - 7 Snowflake commits
   - Snowflake dialect expert

3. **João Filipe Cavichiolo Storrer**
   - 8 commits across PostgreSQL, MySQL, Oracle, TSQL
   - Multi-dialect expertise

4. **Nathan Thorell**
   - TSQL and DuckDB commits

5. **ulixius9** (Mayur Singal, open-metadata org)
   - Snowflake Dynamic Tables

### Recommended Approach

1. **Create tracking issue** in upstream SQLFluff with title: "Contributions from collate-sqlfluff fork"
2. **Engage maintainers** early to discuss contribution strategy
3. **Reference this analysis** in the tracking issue
4. **Submit PRs incrementally** to avoid overwhelming maintainers
5. **Cross-reference PRs** to show they're part of coordinated effort
6. **Monitor feedback** and adjust strategy based on maintainer preferences

---

## Conclusion

The collate-sqlfluff fork contains **at least 35 valuable commits** that should be contributed upstream, with the top 6 being production-ready for immediate submission. Following the phased approach above will maximize acceptance while minimizing maintainer burden.

**Estimated total contribution value:** 3000+ lines of dialect improvements, new rules, and bug fixes that benefit the entire SQLFluff community.

---

**Document End**
