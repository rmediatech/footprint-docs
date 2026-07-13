# 🧪 Test-Driven Development (TDD) Coverage

`footprint` utilizes strict Test-Driven Development (TDD). Every capability is verified under happy paths, error boundaries, edge cases, and unexpected/corrupt inputs.

---

## 🚀 Running the Tests
Execute the entire test suite:
```bash
./scripts/run_tests.sh
```

---

## 📊 Test Case Matrix

### 1. Happy/Good Paths
*   `test_parse_valid_profile`: Standard configuration parsing with all fields.
*   `test_parse_profile_missing_optional_phone`: Profiles without optional fields.
*   `test_parse_profile_good_unicode`: Verifies names containing complex unicode characters (e.g. `Jörgen`, `Néz`) parse correctly.
*   `test_render_template`: Verifies key-value replacement on valid templates.
*   `test_orchestrator_scans_and_detects`: Confirms orchestrator tracks registered scanners and records positive detections.
*   `test_json_writer` / `test_jsonl_writer` / `test_csv_writer`: Validates serialization output for JSON, JSON Lines, and CSV formats.
*   `test_logger_levels`: Verifies message filtration by severity.
*   `test_spinner_lifecycle`: Asserts console spinner async spawns, updates, and stops safely.
*   `test_sanitize_email` / `test_sanitize_phone` / `test_sanitize_username`: Normalizes PII configurations containing whitespace, parenthesized symbols, or capitalizations.
*   `test_sqlite_relationships_and_saving`: Verifies relational integrity, cascade deletions, and upserts inside SQLite databases.
*   `test_second_notice_compilation` / `test_cease_desist_compilation` / `test_gdpr_complaint_compilation` / `test_ccpa_complaint_compilation`: Validates correct rendering of follow-up notices, cease-and-desists, DPA filings, and CPPA complaints.

### 2. Bad Paths (Error Handling)
*   `test_parse_profile_bad_missing_required`: Verifies configuration load fails if required schema properties (such as `first_name`) are missing.
*   `test_load_or_create_config_bad_target_is_directory`: Verifies that attempting to read a folder path as a config file returns a clean I/O error instead of crashing.

### 3. Edge Cases
*   `test_render_template_edge_cases` (Overlapping Keys): Checks variable replacement when keys overlap (e.g. `{name}` and `{name_longer}`).
*   `test_render_template_edge_cases` (No Placeholders): Verifies rendering returns the string unchanged when no bracket expressions are found.
*   `test_load_or_create_config_nested_directories`: Tests file system creation by requesting configurations inside deep, non-existent directories.

### 4. Unexpected/Corrupt Inputs
*   `test_parse_profile_unexpected_types`: Ensures invalid schemas (e.g. integer names or string arrays) are rejected.
*   `test_parse_profile_malformed_toml`: Ensures invalid syntax generates clean TOML parsing errors.
*   `test_render_template_edge_cases` (Mismatched Brackets): Confirms unclosed brackets (`{name` or `{{name}}`) fail safely without crashing.
