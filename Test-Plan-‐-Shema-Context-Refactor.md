# Manual Test Plan: Schema Context Refactor (agreeable-mushroom branch)

## Overview
This test plan covers all features affected by the schema context refactor introduced in the `agreeable-mushroom` branch. The refactor separated schema-specific data into a dedicated `MultiSchemaContext`, allowing support for nested schemas while keeping global app settings in the main `Context`.

**Test Data Location:** `dummyData/` folder contains test files for schema uploads

**Key Changes:**
- Schema data moved from global Context to MultiSchemaContext
- Support for nested/child schemas
- Each schema maintains independent state
- Ability to switch between schemas for editing
- Schema-specific localStorage persistence

---

## 1. Schema Upload & Import

### 1.1 Upload JSON Bundle (Single Schema)
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Navigate to Landing page
- [ ] Drag and drop `chicken_basic.json` into "Use a Schema" section
- [ ] Verify schema loads without errors
- [ ] Verify you're redirected to View Schema page
- [ ] Verify all schema attributes are displayed correctly
- [ ] Verify schema metadata (name, description) is shown

### 1.2 Upload ZIP Bundle (Single Schema)
Test File: `dummyData/bundles/chicken_basic.zip`

- [ ] Navigate to Landing page
- [ ] Drag and drop `chicken_basic.zip` into "Use a Schema" section
- [ ] Verify ZIP is processed without errors
- [ ] Verify schema content is extracted and displayed
- [ ] Verify all overlays are present

### 1.3 Upload Nested Schema Package
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Navigate to Landing page
- [ ] Drag and drop `nested_schemas.json`
- [ ] Verify package loads with root and child schemas
- [ ] Verify schema visualization shows nested structure
- [ ] Verify you can switch between parent and child schemas
- [ ] Verify each schema maintains its own data

### 1.4 Upload Nested Schema Package (Alternative)
Test File: `dummyData/packages/nested_schemas_2.json`

- [ ] Repeat 1.3 steps with this file
- [ ] Verify different nested structure is handled correctly

### 1.5 Upload Schema with Units
Test File: `dummyData/bundles/chicken_with_units.json`

- [ ] Upload file via Landing page
- [ ] Verify unit framing overlay data loads correctly
- [ ] Navigate to Overlays → Unit Framing
- [ ] Verify unit data is displayed in grid

### 1.6 Upload Schema with Extensions
Test File: `dummyData/packages/soil_adc_extensions.json`

- [ ] Upload via Landing page
- [ ] Verify ADC-specific extensions load correctly
- [ ] Check for any console errors

### 1.7 Upload Error Handling
Test File: `dummyData/bundles/error.json`

- [ ] Attempt to upload `error.json`
- [ ] Verify appropriate error message is displayed
- [ ] Verify app doesn't crash
- [ ] Verify you can recover and upload a valid file

### 1.8 Upload Unknown Language
Test File: `dummyData/bundles/chicken_unknown_lang.zip`

- [ ] Upload ZIP file
- [ ] Verify unknown languages are handled gracefully
- [ ] Check language dropdown shows available languages
- [ ] Verify no console errors

---

## 2. Create Schema Manually (From Scratch)

### 2.1 Basic Manual Creation
- [ ] Navigate to Landing page
- [ ] Click "Write a Schema" or navigate to Home
- [ ] Click "Create Schema" / "Start"
- [ ] Add schema name and description
- [ ] Add 2-3 languages
- [ ] Proceed to Metadata page
- [ ] Verify all languages appear in language inputs
- [ ] Fill in metadata for each language

### 2.2 Add Attributes Manually
- [ ] Continue from 2.1 or start new schema
- [ ] Navigate to Details page (Attribute Details)
- [ ] Add 5+ attributes with different types (Text, Numeric, Boolean, DateTime)
- [ ] Verify attribute list updates in real-time
- [ ] Delete an attribute, verify it's removed
- [ ] Modify an attribute, verify changes persist

### 2.3 Create Child Schema Attribute
- [ ] On Attribute Details page
- [ ] Add a new attribute
- [ ] Set type to "Child Schema"
- [ ] Verify child schema placeholder is created
- [ ] Verify you can navigate to child schema
- [ ] Add attributes to child schema
- [ ] Return to parent schema
- [ ] Verify parent schema is unchanged

---

## 3. Schema Metadata

### 3.1 Edit Metadata (Uploaded Schema)
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Upload schema
- [ ] Click "Edit Schema" button
- [ ] Navigate to Metadata page
- [ ] Modify schema name in first language
- [ ] Modify description in second language
- [ ] Add a new language
- [ ] Click "Next" to save changes
- [ ] Navigate back to Metadata
- [ ] Verify changes persisted

### 3.2 Edit Metadata (Manual Schema)
- [ ] Create new schema manually (2.1)
- [ ] On Metadata page, add schema name/description for each language
- [ ] Add custom ISO language code
- [ ] Remove a language
- [ ] Add it back
- [ ] Verify all changes are saved when navigating pages

### 3.3 Classification Metadata
- [ ] On Metadata page
- [ ] Set classification code (division/group)
- [ ] Navigate to View Schema
- [ ] Verify classification appears in view
- [ ] Edit schema and change classification
- [ ] Verify updated classification shows correctly

---

## 4. Attribute Details (Grid)

### 4.1 Edit Attributes (Uploaded Schema)
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Upload schema and click "Edit Schema"
- [ ] Navigate to Details page
- [ ] Edit attribute name inline in grid
- [ ] Change attribute type via dropdown
- [ ] Toggle "Is List" checkbox for an attribute
- [ ] Toggle "Flagged" checkbox
- [ ] Delete an attribute
- [ ] Add a new attribute
- [ ] Navigate to View Schema
- [ ] Verify all changes are reflected

### 4.2 Attribute Ordering
- [ ] On Attribute Details page
- [ ] Drag and drop to reorder attributes
- [ ] Navigate to View Schema
- [ ] Verify attributes appear in new order
- [ ] Edit schema again
- [ ] Verify order is maintained

### 4.3 Attribute Types and Validation
- [ ] Create attributes with each type:
  - [ ] Text
  - [ ] Numeric
  - [ ] Boolean
  - [ ] DateTime
  - [ ] Binary (Image, Audio, Video, Document)
  - [ ] Array[Type]
  - [ ] Child Schema
- [ ] Verify each type is handled correctly in downstream pages

---

## 5. Entry Codes

### 5.1 Manual Entry Code Creation
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Upload schema with list attributes
- [ ] Navigate to Entry Codes page
- [ ] Select an attribute with "Is List" enabled
- [ ] Manually add entry codes (e.g., "Red=1", "Blue=2", "Green=3")
- [ ] Verify codes appear in grid
- [ ] Edit an entry code
- [ ] Delete an entry code
- [ ] Navigate to View Schema
- [ ] Verify entry codes display correctly

### 5.2 Upload Entry Codes CSV
Test Files: 
- Schema: `dummyData/bundles/chicken_basic.json`
- Codes: `dummyData/entry_codes/colors.csv`

- [ ] Upload schema
- [ ] Navigate to Entry Codes page
- [ ] Upload `colors.csv`
- [ ] Match CSV columns to schema attributes
- [ ] Verify codes are imported correctly
- [ ] Check all languages are populated (if multilingual CSV)

### 5.3 Upload Entry Codes from ZIP
Test File: `dummyData/bundles/entry_codes.zip`

- [ ] Upload `entry_codes.zip` on Landing page
- [ ] Navigate to Entry Codes page
- [ ] Verify entry codes from ZIP are loaded
- [ ] Edit some codes
- [ ] Export and verify changes are included

### 5.4 Entry Codes with Multiple Languages
- [ ] Create schema with 3 languages
- [ ] Add list attribute
- [ ] Add entry codes with translations for each language
- [ ] Navigate to Language Details
- [ ] Verify codes appear as entries for translation
- [ ] Navigate to View Schema
- [ ] Switch language dropdown
- [ ] Verify translated entry codes display correctly

---

## 6. Language Details (Translations)

### 6.1 Basic Attribute Translation
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Upload schema with multiple languages
- [ ] Navigate to Language Details page
- [ ] Select a language from dropdown
- [ ] Add label (display name) for each attribute
- [ ] Add description for each attribute
- [ ] Switch to another language
- [ ] Add translations for that language
- [ ] Navigate to View Schema
- [ ] Change language in dropdown
- [ ] Verify labels/descriptions switch correctly

### 6.2 Translation for List Attributes
- [ ] On Language Details page
- [ ] For attributes with entry codes
- [ ] Verify entry codes appear in translation grid
- [ ] Add translations for entry code labels
- [ ] Navigate to View Schema
- [ ] Verify entry code translations display

### 6.3 Add Language Mid-Creation
- [ ] Create schema with 2 languages
- [ ] Add attributes and translations
- [ ] Return to Metadata page
- [ ] Add a 3rd language
- [ ] Navigate to Language Details
- [ ] Verify new language appears in dropdown
- [ ] Add translations for new language
- [ ] Verify all data persists

---

## 7. Overlays

### 7.1 Character Encoding Overlay
- [ ] Navigate to Overlays page
- [ ] Select "Character Encoding" overlay
- [ ] Check attributes to apply encoding
- [ ] Select encoding type (UTF-8, ISO-8859-1, etc.)
- [ ] Navigate to View Schema
- [ ] Verify overlay is displayed
- [ ] Export schema
- [ ] Verify overlay is in exported JSON

### 7.2 Format Rules Overlay
Test File: `dummyData/packages/conformance_format.json`

- [ ] Upload `conformance_format.json` 
- [ ] Navigate to Overlays → Format Rules
- [ ] Verify existing format rules load
- [ ] Add new format rule (regex pattern for an attribute)
- [ ] Edit existing format rule
- [ ] Navigate to View Schema
- [ ] Verify format rules display
- [ ] Test custom format rule validation

### 7.3 Format Rules - Date Formats
Test File: `dummyData/packages/date_formats.json`

- [ ] Upload file
- [ ] Navigate to Format Rules overlay
- [ ] Verify date format rules are loaded
- [ ] Add DateTime attribute
- [ ] Apply date format rule (e.g., YYYY-MM-DD)
- [ ] Verify format is applied correctly

### 7.4 Cardinality Overlay
- [ ] Navigate to Overlays → Cardinality
- [ ] Set minimum/maximum occurrences for attributes
- [ ] Set required/optional for various attributes
- [ ] Navigate to View Schema
- [ ] Verify cardinality constraints display
- [ ] Export and verify in JSON

### 7.5 Unit Framing Overlay
Test File: `dummyData/bundles/chicken_with_units.json`

- [ ] Upload schema with units
- [ ] Navigate to Overlays → Unit Framing
- [ ] Verify units are loaded in grid
- [ ] Edit unit for an attribute
- [ ] Add new unit for numeric attribute
- [ ] Set unit system (metric SI, imperial, etc.)
- [ ] Navigate to View Schema
- [ ] Verify units display next to attributes

### 7.6 Form Information Overlay
Test File: `dummyData/packages/soil_form.json`

- [ ] Upload `soil_form.json`
- [ ] Navigate to Overlays → Form Information
- [ ] Verify form metadata loads
- [ ] Edit form titles and help text
- [ ] Navigate to View Schema
- [ ] Verify form info displays

### 7.7 Form Builder
- [ ] Navigate to Overlays → Form Builder
- [ ] Create multiple pages/sections
- [ ] Assign attributes to different pages
- [ ] Reorder pages
- [ ] Add section headers
- [ ] Preview form layout
- [ ] Export and verify structure

### 7.8 Range Overlay
- [ ] Navigate to Overlays → Range
- [ ] Set min/max values for numeric attributes
- [ ] Set date ranges for DateTime attributes
- [ ] Navigate to View Schema
- [ ] Verify ranges display
- [ ] Export and verify in JSON

### 7.9 Data Standards Overlay
- [ ] Navigate to Overlays → Data Standards
- [ ] Map attributes to standard ontologies/vocabularies
- [ ] Add URIs for standards
- [ ] Navigate to View Schema
- [ ] Verify standards are shown
- [ ] Export and check standards overlay

### 7.10 Attribute Framing Overlay
- [ ] Navigate to Overlays → Attribute Framing
- [ ] Add attribute groupings/framing
- [ ] Set framing rules
- [ ] Navigate to View Schema
- [ ] Verify framing is applied
- [ ] Export and verify

### 7.11 Required Entries Overlay
- [ ] Navigate to Overlays → Required Entries
- [ ] Mark several attributes as required
- [ ] Navigate to View Schema
- [ ] Verify required indicator appears (* or visual marker)
- [ ] Export and verify in JSON

### 7.12 Ordering Overlay
Test File: `dummyData/bundles/ordering.zip`

- [ ] Upload `ordering.zip`
- [ ] Verify attribute order is preserved from overlay
- [ ] Edit schema and reorder attributes
- [ ] Export and verify new ordering

---

## 8. View Schema & Visualization

### 8.1 Basic View Schema
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Upload schema
- [ ] On View Schema page, verify:
  - [ ] Schema name/description displayed
  - [ ] All attributes listed
  - [ ] Attribute types shown
  - [ ] Language dropdown works
  - [ ] Switching language updates labels
  - [ ] Overlays section shows active overlays

### 8.2 Nested Schema Visualization
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested schema package
- [ ] On View Schema page:
  - [ ] Toggle visualization mode (detailed / tree view)
  - [ ] Verify parent-child relationships are shown
  - [ ] Click on child schema node to navigate
  - [ ] Verify you switch to child schema view
  - [ ] Navigate back to parent
  - [ ] Verify tree structure is maintained

### 8.3 Schema Visualization Navigation
- [ ] In tree view mode:
  - [ ] Click nodes to switch between schemas
  - [ ] Verify breadcrumb navigation updates
  - [ ] Verify correct schema data displays for each node
  - [ ] Test navigation with deeply nested schemas (3+ levels)

### 8.4 View Schema - All Languages
- [ ] Upload schema with 4+ languages
- [ ] On View Schema page:
  - [ ] Switch between all languages in dropdown
  - [ ] Verify all translations display correctly
  - [ ] Verify entry code translations work
  - [ ] Verify overlay info updates per language

---

## 9. Schema Export

### 9.1 Export Single Schema as JSON
Test File: `dummyData/bundles/chicken_basic.json`

- [ ] Upload schema
- [ ] Click "Export" or "Download JSON"
- [ ] Verify JSON file downloads
- [ ] Open JSON and verify:
  - [ ] Capture base is present
  - [ ] All overlays included
  - [ ] No data corruption
  - [ ] SAIDs are valid

### 9.2 Export Multi-Schema Package
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested schema package
- [ ] Export schema
- [ ] Verify exported package contains:
  - [ ] Root schema
  - [ ] All child schemas
  - [ ] Correct dependencies/references
  - [ ] Proper nesting structure

### 9.3 Export as ZIP
- [ ] Create or upload schema with multiple overlays
- [ ] Export as ZIP
- [ ] Extract and verify:
  - [ ] Separate JSON files for capture base and overlays
  - [ ] README file included
  - [ ] All files valid JSON

### 9.4 Export After Editing
- [ ] Upload schema
- [ ] Edit metadata, attributes, overlays
- [ ] Export
- [ ] Re-upload exported file
- [ ] Verify all changes persisted correctly

### 9.5 Generate README
- [ ] Upload schema
- [ ] Export with README option
- [ ] Verify README contains:
  - [ ] Schema description
  - [ ] Attribute list with types
  - [ ] Overlay information
  - [ ] Human-readable format

---

## 10. Schema Switching & Multi-Schema Editing

### 10.1 Switch Between Schemas
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested schema package
- [ ] Navigate to Attribute Details (editing root schema)
- [ ] Add an attribute to root schema
- [ ] Navigate to child schema (via tree or clicking child attribute)
- [ ] Verify child schema data loads
- [ ] Add attribute to child schema
- [ ] Switch back to root
- [ ] Verify root changes are preserved
- [ ] Switch to child again
- [ ] Verify child changes are preserved

### 10.2 Independent Schema States
- [ ] Upload nested schema with 2+ child schemas
- [ ] Edit each schema independently:
  - [ ] Add different languages to each
  - [ ] Add different overlays to each
  - [ ] Set different metadata for each
- [ ] Navigate between all schemas
- [ ] Verify each schema maintains independent state
- [ ] Export and verify all changes in package

### 10.3 Schema Context Persistence
- [ ] Upload schema
- [ ] Make several edits (metadata, attributes, overlays)
- [ ] Refresh browser page (F5)
- [ ] Verify schema data is restored from localStorage
- [ ] Verify you're on the same page
- [ ] Verify currentSchemaId is preserved

---

## 11. Data Validator (OCA Data Verification)

### 11.1 Validate Data with Schema
Test Files:
- Schema: `dummyData/bundles/chicken_basic.json`
- Data: `dummyData/tabular/chicken_basic.csv`

- [ ] Navigate to "Use a Schema with Data" section
- [ ] Upload `chicken_basic.json`
- [ ] Upload `chicken_basic.csv`
- [ ] Verify validation runs
- [ ] Verify valid data shows success
- [ ] Verify data grid displays correctly

### 11.2 Validation Errors
Test Files:
- Schema: `dummyData/bundles/chicken_basic.json`
- Data: `dummyData/tabular/error_validation_chicken.csv`

- [ ] Upload schema
- [ ] Upload error CSV
- [ ] Verify validation errors are displayed
- [ ] Verify error messages are clear
- [ ] Verify line numbers are shown
- [ ] Check error severity levels

### 11.3 Severe Validation Errors
Test File: `dummyData/tabular/error_severe_chicken.csv`

- [ ] Upload schema
- [ ] Upload severe error CSV
- [ ] Verify severe errors are caught
- [ ] Verify appropriate error messages
- [ ] Verify validation doesn't crash

---

## 12. Schema Translation Helper

### 12.1 Use Translation Feature
- [ ] Navigate to Schema Translator page (if available)
- [ ] Upload schema
- [ ] Select source and target languages
- [ ] Attempt auto-translation (if feature exists)
- [ ] Verify schema context data is accessible
- [ ] Verify translations can be applied

---

## 13. Clear/Reset Operations

### 13.1 Clear Schema
- [ ] Upload or create schema
- [ ] Make several edits
- [ ] Click "Clear" or "Reset" button
- [ ] Verify confirmation dialog appears
- [ ] Confirm clear
- [ ] Verify schema data is cleared
- [ ] Verify localStorage is cleared
- [ ] Verify you're redirected to start page
- [ ] Verify no residual data remains

### 13.2 Clear All Schemas (Multi-Schema)
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested schemas
- [ ] Edit multiple schemas
- [ ] Clear all schemas
- [ ] Verify all schema states cleared
- [ ] Verify schemaStates map is empty
- [ ] Verify currentSchemaId is reset

---

## 14. Browser & Persistence Testing

### 14.1 LocalStorage Persistence
- [ ] Upload schema and make edits
- [ ] Close browser tab
- [ ] Reopen application
- [ ] Navigate to Home or refresh
- [ ] Verify schema loads from localStorage
- [ ] Verify all edits are preserved

### 14.2 LocalStorage - Multiple Schemas
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested schemas
- [ ] Edit each schema
- [ ] Refresh page
- [ ] Verify all schemas restored
- [ ] Verify currentSchemaId restored
- [ ] Verify you can continue editing

### 14.3 Clear Browser Storage
- [ ] Open browser DevTools
- [ ] Clear localStorage manually
- [ ] Refresh page
- [ ] Verify app handles missing data gracefully
- [ ] Verify you can start fresh

---

## 15. Edge Cases & Error Handling

### 15.1 Empty Schema
- [ ] Try to export empty schema (no attributes)
- [ ] Verify appropriate warning/error
- [ ] Verify app doesn't crash

### 15.2 Special Characters in Names
- [ ] Create schema with special characters in:
  - [ ] Schema name (éàü, 中文, العربية)
  - [ ] Attribute names (!@#$%^&*)
  - [ ] Descriptions with quotes and newlines
- [ ] Verify all data handles correctly
- [ ] Export and re-import
- [ ] Verify characters preserved

### 15.3 Large Schema
- [ ] Create schema with 100+ attributes
- [ ] Add multiple overlays
- [ ] Verify performance is acceptable
- [ ] Verify pagination or virtualization works
- [ ] Export and verify file size

### 15.4 Mixed Language Locale
- [ ] Change browser language
- [ ] Upload schema
- [ ] Verify UI language matches browser
- [ ] Verify schema language handling is independent
- [ ] Test RTL languages (Arabic, Hebrew) if supported

---

## 16. Integration Tests

### 16.1 Complete Workflow - Manually Created
- [ ] Create schema from scratch
- [ ] Add metadata with 3 languages
- [ ] Add 10 attributes of various types
- [ ] Add entry codes for list attributes
- [ ] Add translations for all languages
- [ ] Apply 5+ overlays
- [ ] Preview in View Schema
- [ ] Export as JSON
- [ ] Re-import exported JSON
- [ ] Verify 100% data fidelity

### 16.2 Complete Workflow - Uploaded & Edited
Test File: `dummyData/packages/questionnaire.json`

- [ ] Upload `questionnaire.json`
- [ ] Edit metadata
- [ ] Add/remove attributes
- [ ] Modify overlays
- [ ] Add new language
- [ ] Add translations for new language
- [ ] Export as ZIP
- [ ] Extract and verify all changes

### 16.3 Nested Schema Complete Workflow
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested package
- [ ] Edit root schema metadata
- [ ] Edit child schema attributes
- [ ] Add overlay to child schema only
- [ ] Switch between schemas multiple times
- [ ] Export package
- [ ] Re-import and verify structure
- [ ] Verify all edits persisted across all schemas

---

## 17. Compatibility Tests

### 17.1 Old Schema Format
- [ ] If available, upload old format schema (pre-refactor)
- [ ] Verify migration/compatibility
- [ ] Verify all features work
- [ ] Export and verify new format

### 17.2 Cross-Browser Testing
Test in each browser:

**Chrome:**
- [ ] Upload schema
- [ ] Full edit workflow
- [ ] Export/import
- [ ] LocalStorage persistence

**Firefox:**
- [ ] Repeat Chrome tests

**Edge:**
- [ ] Repeat Chrome tests

**Safari (if available):**
- [ ] Repeat Chrome tests

### 17.3 Mobile/Responsive
- [ ] Open app on mobile device or resize browser
- [ ] Upload schema (if file upload works on mobile)
- [ ] Navigate pages
- [ ] Verify UI is responsive
- [ ] Verify touch interactions work

---

## 18. Performance & Stability

### 18.1 Memory Leaks
- [ ] Upload schema
- [ ] Navigate between all pages 20+ times
- [ ] Monitor browser memory (DevTools Performance)
- [ ] Verify no significant memory growth
- [ ] Verify no console warnings

### 18.2 Rapid Schema Switching
Test File: `dummyData/packages/nested_schemas.json`

- [ ] Upload nested schemas
- [ ] Rapidly switch between schemas (10+ times)
- [ ] Verify no crashes
- [ ] Verify correct schema always displays
- [ ] Verify no data corruption

### 18.3 Concurrent Edits Simulation
- [ ] Edit attribute on Details page
- [ ] Before saving/navigating, edit overlay
- [ ] Navigate to Language Details
- [ ] Make changes
- [ ] Navigate back to Details
- [ ] Verify all changes persisted correctly
- [ ] Verify no data loss

---

## Test Completion Summary

### Overall Results
- **Total Tests:** _____ 
- **Passed:** _____
- **Failed:** _____
- **Blocked:** _____
- **Not Tested:** _____

### Critical Issues Found
_(List any critical bugs that block production release)_

1. 
2. 
3. 

### Minor Issues Found
_(List non-blocking issues that should be addressed)_

1. 
2. 
3. 

### Recommendations
- [ ] All critical features tested and working
- [ ] No data loss or corruption observed
- [ ] Performance is acceptable for production
- [ ] Export/import cycle maintains data fidelity
- [ ] Multi-schema functionality works as expected
- [ ] LocalStorage persistence reliable
- [ ] Error handling is robust

### Sign-off
- **Tester Name:** _______________
- **Date:** _______________
- **Ready for Production:** YES / NO
- **Notes:** _______________________________________________

---

## Notes & Tips

**Using Dummy Data:**
- All test files in `dummyData/` folder
- `bundles/` = Complete schema bundles (JSON/ZIP)
- `packages/` = Multi-schema packages with nesting
- `tabular/` = CSV test data for validation
- `entry_codes/` = Entry code CSV files

**Console Monitoring:**
- Keep browser DevTools console open during testing
- Report any errors, warnings, or unexpected messages
- Note the exact steps that triggered any console output

**Testing Efficiency:**
- Test features in order listed (dependencies flow logically)
- Use browser's "Preserve log" option to track page navigation
- Take screenshots of any issues
- Note browser and OS version for any bugs found

**Schema Context Key Points:**
- Each schema operates independently
- Changes to one schema don't affect others
- CurrentSchemaId tracks which schema is active
- Export includes all schemas in a nested package
- LocalStorage saves complete state
