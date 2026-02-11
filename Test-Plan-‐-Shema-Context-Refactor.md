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

- <input type="checkbox"> Navigate to Landing page
- <input type="checkbox"> Drag and drop `chicken_basic.json` into "Use a Schema" section
- <input type="checkbox"> Verify schema loads without errors
- <input type="checkbox"> Verify you're redirected to View Schema page
- <input type="checkbox"> Verify all schema attributes are displayed correctly
- <input type="checkbox"> Verify schema metadata (name, description) is shown

### 1.2 Upload ZIP Bundle (Single Schema)
Test File: `dummyData/bundles/chicken_basic.zip`

- <input type="checkbox"> Navigate to Landing page
- <input type="checkbox"> Drag and drop `chicken_basic.zip` into "Use a Schema" section
- <input type="checkbox"> Verify ZIP is processed without errors
- <input type="checkbox"> Verify schema content is extracted and displayed
- <input type="checkbox"> Verify all overlays are present

### 1.3 Upload Nested Schema Package
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Navigate to Landing page
- <input type="checkbox"> Drag and drop `nested_schemas.json`
- <input type="checkbox"> Verify package loads with root and child schemas
- <input type="checkbox"> Verify schema visualization shows nested structure
- <input type="checkbox"> Verify you can switch between parent and child schemas
- <input type="checkbox"> Verify each schema maintains its own data

### 1.4 Upload Nested Schema Package (Alternative)
Test File: `dummyData/packages/nested_schemas_2.json`

- <input type="checkbox"> Repeat 1.3 steps with this file
- <input type="checkbox"> Verify different nested structure is handled correctly

### 1.5 Upload Schema with Units
Test File: `dummyData/bundles/chicken_with_units.json`

- <input type="checkbox"> Upload file via Landing page
- <input type="checkbox"> Verify unit framing overlay data loads correctly
- <input type="checkbox"> Navigate to Overlays → Unit Framing
- <input type="checkbox"> Verify unit data is displayed in grid

### 1.6 Upload Schema with Extensions
Test File: `dummyData/packages/soil_adc_extensions.json`

- <input type="checkbox"> Upload via Landing page
- <input type="checkbox"> Verify ADC-specific extensions load correctly
- <input type="checkbox"> Check for any console errors

### 1.7 Upload Error Handling
Test File: `dummyData/bundles/error.json`

- <input type="checkbox"> Attempt to upload `error.json`
- <input type="checkbox"> Verify appropriate error message is displayed
- <input type="checkbox"> Verify app doesn't crash
- <input type="checkbox"> Verify you can recover and upload a valid file

### 1.8 Upload Unknown Language
Test File: `dummyData/bundles/chicken_unknown_lang.zip`

- <input type="checkbox"> Upload ZIP file
- <input type="checkbox"> Verify unknown languages are handled gracefully
- <input type="checkbox"> Check language dropdown shows available languages
- <input type="checkbox"> Verify no console errors

---

## 2. Create Schema Manually (From Scratch)

### 2.1 Basic Manual Creation
- <input type="checkbox"> Navigate to Landing page
- <input type="checkbox"> Click "Write a Schema" or navigate to Home
- <input type="checkbox"> Click "Create Schema" / "Start"
- <input type="checkbox"> Add schema name and description
- <input type="checkbox"> Add 2-3 languages
- <input type="checkbox"> Proceed to Metadata page
- <input type="checkbox"> Verify all languages appear in language inputs
- <input type="checkbox"> Fill in metadata for each language

### 2.2 Add Attributes Manually
- <input type="checkbox"> Continue from 2.1 or start new schema
- <input type="checkbox"> Navigate to Details page (Attribute Details)
- <input type="checkbox"> Add 5+ attributes with different types (Text, Numeric, Boolean, DateTime)
- <input type="checkbox"> Verify attribute list updates in real-time
- <input type="checkbox"> Delete an attribute, verify it's removed
- <input type="checkbox"> Modify an attribute, verify changes persist

### 2.3 Create Child Schema Attribute
- <input type="checkbox"> On Attribute Details page
- <input type="checkbox"> Add a new attribute
- <input type="checkbox"> Set type to "Child Schema"
- <input type="checkbox"> Verify child schema placeholder is created
- <input type="checkbox"> Verify you can navigate to child schema
- <input type="checkbox"> Add attributes to child schema
- <input type="checkbox"> Return to parent schema
- <input type="checkbox"> Verify parent schema is unchanged

---

## 3. Schema Metadata

### 3.1 Edit Metadata (Uploaded Schema)
Test File: `dummyData/bundles/chicken_basic.json`

- <input type="checkbox"> Upload schema
- <input type="checkbox"> Click "Edit Schema" button
- <input type="checkbox"> Navigate to Metadata page
- <input type="checkbox"> Modify schema name in first language
- <input type="checkbox"> Modify description in second language
- <input type="checkbox"> Add a new language
- <input type="checkbox"> Click "Next" to save changes
- <input type="checkbox"> Navigate back to Metadata
- <input type="checkbox"> Verify changes persisted

### 3.2 Edit Metadata (Manual Schema)
- <input type="checkbox"> Create new schema manually (2.1)
- <input type="checkbox"> On Metadata page, add schema name/description for each language
- <input type="checkbox"> Add custom ISO language code
- <input type="checkbox"> Remove a language
- <input type="checkbox"> Add it back
- <input type="checkbox"> Verify all changes are saved when navigating pages

### 3.3 Classification Metadata
- <input type="checkbox"> On Metadata page
- <input type="checkbox"> Set classification code (division/group)
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify classification appears in view
- <input type="checkbox"> Edit schema and change classification
- <input type="checkbox"> Verify updated classification shows correctly

---

## 4. Attribute Details (Grid)

### 4.1 Edit Attributes (Uploaded Schema)
Test File: `dummyData/bundles/chicken_basic.json`

- <input type="checkbox"> Upload schema and click "Edit Schema"
- <input type="checkbox"> Navigate to Details page
- <input type="checkbox"> Edit attribute name inline in grid
- <input type="checkbox"> Change attribute type via dropdown
- <input type="checkbox"> Toggle "Is List" checkbox for an attribute
- <input type="checkbox"> Toggle "Flagged" checkbox
- <input type="checkbox"> Delete an attribute
- <input type="checkbox"> Add a new attribute
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify all changes are reflected

### 4.2 Attribute Ordering
- <input type="checkbox"> On Attribute Details page
- <input type="checkbox"> Drag and drop to reorder attributes
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify attributes appear in new order
- <input type="checkbox"> Edit schema again
- <input type="checkbox"> Verify order is maintained

### 4.3 Attribute Types and Validation
- <input type="checkbox"> Create attributes with each type:
  - <input type="checkbox"> Text
  - <input type="checkbox"> Numeric
  - <input type="checkbox"> Boolean
  - <input type="checkbox"> DateTime
  - <input type="checkbox"> Binary (Image, Audio, Video, Document)
  - <input type="checkbox"> Array[Type]
  - <input type="checkbox"> Child Schema
- <input type="checkbox"> Verify each type is handled correctly in downstream pages

---

## 5. Entry Codes

### 5.1 Manual Entry Code Creation
Test File: `dummyData/bundles/chicken_basic.json`

- <input type="checkbox"> Upload schema with list attributes
- <input type="checkbox"> Navigate to Entry Codes page
- <input type="checkbox"> Select an attribute with "Is List" enabled
- <input type="checkbox"> Manually add entry codes (e.g., "Red=1", "Blue=2", "Green=3")
- <input type="checkbox"> Verify codes appear in grid
- <input type="checkbox"> Edit an entry code
- <input type="checkbox"> Delete an entry code
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify entry codes display correctly

### 5.2 Upload Entry Codes CSV
Test Files: 
- Schema: `dummyData/bundles/chicken_basic.json`
- Codes: `dummyData/entry_codes/colors.csv`

- <input type="checkbox"> Upload schema
- <input type="checkbox"> Navigate to Entry Codes page
- <input type="checkbox"> Upload `colors.csv`
- <input type="checkbox"> Match CSV columns to schema attributes
- <input type="checkbox"> Verify codes are imported correctly
- <input type="checkbox"> Check all languages are populated (if multilingual CSV)

### 5.3 Upload Entry Codes from ZIP
Test File: `dummyData/bundles/entry_codes.zip`

- <input type="checkbox"> Upload `entry_codes.zip` on Landing page
- <input type="checkbox"> Navigate to Entry Codes page
- <input type="checkbox"> Verify entry codes from ZIP are loaded
- <input type="checkbox"> Edit some codes
- <input type="checkbox"> Export and verify changes are included

### 5.4 Entry Codes with Multiple Languages
- <input type="checkbox"> Create schema with 3 languages
- <input type="checkbox"> Add list attribute
- <input type="checkbox"> Add entry codes with translations for each language
- <input type="checkbox"> Navigate to Language Details
- <input type="checkbox"> Verify codes appear as entries for translation
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Switch language dropdown
- <input type="checkbox"> Verify translated entry codes display correctly

---

## 6. Language Details (Translations)

### 6.1 Basic Attribute Translation
Test File: `dummyData/bundles/chicken_basic.json`

- <input type="checkbox"> Upload schema with multiple languages
- <input type="checkbox"> Navigate to Language Details page
- <input type="checkbox"> Select a language from dropdown
- <input type="checkbox"> Add label (display name) for each attribute
- <input type="checkbox"> Add description for each attribute
- <input type="checkbox"> Switch to another language
- <input type="checkbox"> Add translations for that language
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Change language in dropdown
- <input type="checkbox"> Verify labels/descriptions switch correctly

### 6.2 Translation for List Attributes
- <input type="checkbox"> On Language Details page
- <input type="checkbox"> For attributes with entry codes
- <input type="checkbox"> Verify entry codes appear in translation grid
- <input type="checkbox"> Add translations for entry code labels
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify entry code translations display

### 6.3 Add Language Mid-Creation
- <input type="checkbox"> Create schema with 2 languages
- <input type="checkbox"> Add attributes and translations
- <input type="checkbox"> Return to Metadata page
- <input type="checkbox"> Add a 3rd language
- <input type="checkbox"> Navigate to Language Details
- <input type="checkbox"> Verify new language appears in dropdown
- <input type="checkbox"> Add translations for new language
- <input type="checkbox"> Verify all data persists

---

## 7. Overlays

### 7.1 Character Encoding Overlay
- <input type="checkbox"> Navigate to Overlays page
- <input type="checkbox"> Select "Character Encoding" overlay
- <input type="checkbox"> Check attributes to apply encoding
- <input type="checkbox"> Select encoding type (UTF-8, ISO-8859-1, etc.)
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify overlay is displayed
- <input type="checkbox"> Export schema
- <input type="checkbox"> Verify overlay is in exported JSON

### 7.2 Format Rules Overlay
Test File: `dummyData/packages/conformance_format.json`

- <input type="checkbox"> Upload `conformance_format.json` 
- <input type="checkbox"> Navigate to Overlays → Format Rules
- <input type="checkbox"> Verify existing format rules load
- <input type="checkbox"> Add new format rule (regex pattern for an attribute)
- <input type="checkbox"> Edit existing format rule
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify format rules display
- <input type="checkbox"> Test custom format rule validation

### 7.3 Format Rules - Date Formats
Test File: `dummyData/packages/date_formats.json`

- <input type="checkbox"> Upload file
- <input type="checkbox"> Navigate to Format Rules overlay
- <input type="checkbox"> Verify date format rules are loaded
- <input type="checkbox"> Add DateTime attribute
- <input type="checkbox"> Apply date format rule (e.g., YYYY-MM-DD)
- <input type="checkbox"> Verify format is applied correctly

### 7.4 Cardinality Overlay
- <input type="checkbox"> Navigate to Overlays → Cardinality
- <input type="checkbox"> Set minimum/maximum occurrences for attributes
- <input type="checkbox"> Set required/optional for various attributes
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify cardinality constraints display
- <input type="checkbox"> Export and verify in JSON

### 7.5 Unit Framing Overlay
Test File: `dummyData/bundles/chicken_with_units.json`

- <input type="checkbox"> Upload schema with units
- <input type="checkbox"> Navigate to Overlays → Unit Framing
- <input type="checkbox"> Verify units are loaded in grid
- <input type="checkbox"> Edit unit for an attribute
- <input type="checkbox"> Add new unit for numeric attribute
- <input type="checkbox"> Set unit system (metric SI, imperial, etc.)
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify units display next to attributes

### 7.6 Form Information Overlay
Test File: `dummyData/packages/soil_form.json`

- <input type="checkbox"> Upload `soil_form.json`
- <input type="checkbox"> Navigate to Overlays → Form Information
- <input type="checkbox"> Verify form metadata loads
- <input type="checkbox"> Edit form titles and help text
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify form info displays

### 7.7 Form Builder
- <input type="checkbox"> Navigate to Overlays → Form Builder
- <input type="checkbox"> Create multiple pages/sections
- <input type="checkbox"> Assign attributes to different pages
- <input type="checkbox"> Reorder pages
- <input type="checkbox"> Add section headers
- <input type="checkbox"> Preview form layout
- <input type="checkbox"> Export and verify structure

### 7.8 Range Overlay
- <input type="checkbox"> Navigate to Overlays → Range
- <input type="checkbox"> Set min/max values for numeric attributes
- <input type="checkbox"> Set date ranges for DateTime attributes
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify ranges display
- <input type="checkbox"> Export and verify in JSON

### 7.9 Data Standards Overlay
- <input type="checkbox"> Navigate to Overlays → Data Standards
- <input type="checkbox"> Map attributes to standard ontologies/vocabularies
- <input type="checkbox"> Add URIs for standards
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify standards are shown
- <input type="checkbox"> Export and check standards overlay

### 7.10 Attribute Framing Overlay
- <input type="checkbox"> Navigate to Overlays → Attribute Framing
- <input type="checkbox"> Add attribute groupings/framing
- <input type="checkbox"> Set framing rules
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify framing is applied
- <input type="checkbox"> Export and verify

### 7.11 Required Entries Overlay
- <input type="checkbox"> Navigate to Overlays → Required Entries
- <input type="checkbox"> Mark several attributes as required
- <input type="checkbox"> Navigate to View Schema
- <input type="checkbox"> Verify required indicator appears (* or visual marker)
- <input type="checkbox"> Export and verify in JSON

### 7.12 Ordering Overlay
Test File: `dummyData/bundles/ordering.zip`

- <input type="checkbox"> Upload `ordering.zip`
- <input type="checkbox"> Verify attribute order is preserved from overlay
- <input type="checkbox"> Edit schema and reorder attributes
- <input type="checkbox"> Export and verify new ordering

---

## 8. View Schema & Visualization

### 8.1 Basic View Schema
Test File: `dummyData/bundles/chicken_basic.json`

- <input type="checkbox"> Upload schema
- <input type="checkbox"> On View Schema page, verify:
  - <input type="checkbox"> Schema name/description displayed
  - <input type="checkbox"> All attributes listed
  - <input type="checkbox"> Attribute types shown
  - <input type="checkbox"> Language dropdown works
  - <input type="checkbox"> Switching language updates labels
  - <input type="checkbox"> Overlays section shows active overlays

### 8.2 Nested Schema Visualization
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested schema package
- <input type="checkbox"> On View Schema page:
  - <input type="checkbox"> Toggle visualization mode (detailed / tree view)
  - <input type="checkbox"> Verify parent-child relationships are shown
  - <input type="checkbox"> Click on child schema node to navigate
  - <input type="checkbox"> Verify you switch to child schema view
  - <input type="checkbox"> Navigate back to parent
  - <input type="checkbox"> Verify tree structure is maintained

### 8.3 Schema Visualization Navigation
- <input type="checkbox"> In tree view mode:
  - <input type="checkbox"> Click nodes to switch between schemas
  - <input type="checkbox"> Verify breadcrumb navigation updates
  - <input type="checkbox"> Verify correct schema data displays for each node
  - <input type="checkbox"> Test navigation with deeply nested schemas (3+ levels)

### 8.4 View Schema - All Languages
- <input type="checkbox"> Upload schema with 4+ languages
- <input type="checkbox"> On View Schema page:
  - <input type="checkbox"> Switch between all languages in dropdown
  - <input type="checkbox"> Verify all translations display correctly
  - <input type="checkbox"> Verify entry code translations work
  - <input type="checkbox"> Verify overlay info updates per language

---

## 9. Schema Export

### 9.1 Export Single Schema as JSON
Test File: `dummyData/bundles/chicken_basic.json`

- <input type="checkbox"> Upload schema
- <input type="checkbox"> Click "Export" or "Download JSON"
- <input type="checkbox"> Verify JSON file downloads
- <input type="checkbox"> Open JSON and verify:
  - <input type="checkbox"> Capture base is present
  - <input type="checkbox"> All overlays included
  - <input type="checkbox"> No data corruption
  - <input type="checkbox"> SAIDs are valid

### 9.2 Export Multi-Schema Package
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested schema package
- <input type="checkbox"> Export schema
- <input type="checkbox"> Verify exported package contains:
  - <input type="checkbox"> Root schema
  - <input type="checkbox"> All child schemas
  - <input type="checkbox"> Correct dependencies/references
  - <input type="checkbox"> Proper nesting structure

### 9.3 Export as ZIP
- <input type="checkbox"> Create or upload schema with multiple overlays
- <input type="checkbox"> Export as ZIP
- <input type="checkbox"> Extract and verify:
  - <input type="checkbox"> Separate JSON files for capture base and overlays
  - <input type="checkbox"> README file included
  - <input type="checkbox"> All files valid JSON

### 9.4 Export After Editing
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Edit metadata, attributes, overlays
- <input type="checkbox"> Export
- <input type="checkbox"> Re-upload exported file
- <input type="checkbox"> Verify all changes persisted correctly

### 9.5 Generate README
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Export with README option
- <input type="checkbox"> Verify README contains:
  - <input type="checkbox"> Schema description
  - <input type="checkbox"> Attribute list with types
  - <input type="checkbox"> Overlay information
  - <input type="checkbox"> Human-readable format

---

## 10. Schema Switching & Multi-Schema Editing

### 10.1 Switch Between Schemas
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested schema package
- <input type="checkbox"> Navigate to Attribute Details (editing root schema)
- <input type="checkbox"> Add an attribute to root schema
- <input type="checkbox"> Navigate to child schema (via tree or clicking child attribute)
- <input type="checkbox"> Verify child schema data loads
- <input type="checkbox"> Add attribute to child schema
- <input type="checkbox"> Switch back to root
- <input type="checkbox"> Verify root changes are preserved
- <input type="checkbox"> Switch to child again
- <input type="checkbox"> Verify child changes are preserved

### 10.2 Independent Schema States
- <input type="checkbox"> Upload nested schema with 2+ child schemas
- <input type="checkbox"> Edit each schema independently:
  - <input type="checkbox"> Add different languages to each
  - <input type="checkbox"> Add different overlays to each
  - <input type="checkbox"> Set different metadata for each
- <input type="checkbox"> Navigate between all schemas
- <input type="checkbox"> Verify each schema maintains independent state
- <input type="checkbox"> Export and verify all changes in package

### 10.3 Schema Context Persistence
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Make several edits (metadata, attributes, overlays)
- <input type="checkbox"> Refresh browser page (F5)
- <input type="checkbox"> Verify schema data is restored from localStorage
- <input type="checkbox"> Verify you're on the same page
- <input type="checkbox"> Verify currentSchemaId is preserved

---

## 11. Data Validator (OCA Data Verification)

### 11.1 Validate Data with Schema
Test Files:
- Schema: `dummyData/bundles/chicken_basic.json`
- Data: `dummyData/tabular/chicken_basic.csv`

- <input type="checkbox"> Navigate to "Use a Schema with Data" section
- <input type="checkbox"> Upload `chicken_basic.json`
- <input type="checkbox"> Upload `chicken_basic.csv`
- <input type="checkbox"> Verify validation runs
- <input type="checkbox"> Verify valid data shows success
- <input type="checkbox"> Verify data grid displays correctly

### 11.2 Validation Errors
Test Files:
- Schema: `dummyData/bundles/chicken_basic.json`
- Data: `dummyData/tabular/error_validation_chicken.csv`

- <input type="checkbox"> Upload schema
- <input type="checkbox"> Upload error CSV
- <input type="checkbox"> Verify validation errors are displayed
- <input type="checkbox"> Verify error messages are clear
- <input type="checkbox"> Verify line numbers are shown
- <input type="checkbox"> Check error severity levels

### 11.3 Severe Validation Errors
Test File: `dummyData/tabular/error_severe_chicken.csv`

- <input type="checkbox"> Upload schema
- <input type="checkbox"> Upload severe error CSV
- <input type="checkbox"> Verify severe errors are caught
- <input type="checkbox"> Verify appropriate error messages
- <input type="checkbox"> Verify validation doesn't crash

---

## 12. Schema Translation Helper

### 12.1 Use Translation Feature
- <input type="checkbox"> Navigate to Schema Translator page (if available)
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Select source and target languages
- <input type="checkbox"> Attempt auto-translation (if feature exists)
- <input type="checkbox"> Verify schema context data is accessible
- <input type="checkbox"> Verify translations can be applied

---

## 13. Clear/Reset Operations

### 13.1 Clear Schema
- <input type="checkbox"> Upload or create schema
- <input type="checkbox"> Make several edits
- <input type="checkbox"> Click "Clear" or "Reset" button
- <input type="checkbox"> Verify confirmation dialog appears
- <input type="checkbox"> Confirm clear
- <input type="checkbox"> Verify schema data is cleared
- <input type="checkbox"> Verify localStorage is cleared
- <input type="checkbox"> Verify you're redirected to start page
- <input type="checkbox"> Verify no residual data remains

### 13.2 Clear All Schemas (Multi-Schema)
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested schemas
- <input type="checkbox"> Edit multiple schemas
- <input type="checkbox"> Clear all schemas
- <input type="checkbox"> Verify all schema states cleared
- <input type="checkbox"> Verify schemaStates map is empty
- <input type="checkbox"> Verify currentSchemaId is reset

---

## 14. Browser & Persistence Testing

### 14.1 LocalStorage Persistence
- <input type="checkbox"> Upload schema and make edits
- <input type="checkbox"> Close browser tab
- <input type="checkbox"> Reopen application
- <input type="checkbox"> Navigate to Home or refresh
- <input type="checkbox"> Verify schema loads from localStorage
- <input type="checkbox"> Verify all edits are preserved

### 14.2 LocalStorage - Multiple Schemas
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested schemas
- <input type="checkbox"> Edit each schema
- <input type="checkbox"> Refresh page
- <input type="checkbox"> Verify all schemas restored
- <input type="checkbox"> Verify currentSchemaId restored
- <input type="checkbox"> Verify you can continue editing

### 14.3 Clear Browser Storage
- <input type="checkbox"> Open browser DevTools
- <input type="checkbox"> Clear localStorage manually
- <input type="checkbox"> Refresh page
- <input type="checkbox"> Verify app handles missing data gracefully
- <input type="checkbox"> Verify you can start fresh

---

## 15. Edge Cases & Error Handling

### 15.1 Empty Schema
- <input type="checkbox"> Try to export empty schema (no attributes)
- <input type="checkbox"> Verify appropriate warning/error
- <input type="checkbox"> Verify app doesn't crash

### 15.2 Special Characters in Names
- <input type="checkbox"> Create schema with special characters in:
  - <input type="checkbox"> Schema name (éàü, 中文, العربية)
  - <input type="checkbox"> Attribute names (!@#$%^&*)
  - <input type="checkbox"> Descriptions with quotes and newlines
- <input type="checkbox"> Verify all data handles correctly
- <input type="checkbox"> Export and re-import
- <input type="checkbox"> Verify characters preserved

### 15.3 Large Schema
- <input type="checkbox"> Create schema with 100+ attributes
- <input type="checkbox"> Add multiple overlays
- <input type="checkbox"> Verify performance is acceptable
- <input type="checkbox"> Verify pagination or virtualization works
- <input type="checkbox"> Export and verify file size

### 15.4 Mixed Language Locale
- <input type="checkbox"> Change browser language
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Verify UI language matches browser
- <input type="checkbox"> Verify schema language handling is independent
- <input type="checkbox"> Test RTL languages (Arabic, Hebrew) if supported

---

## 16. Integration Tests

### 16.1 Complete Workflow - Manually Created
- <input type="checkbox"> Create schema from scratch
- <input type="checkbox"> Add metadata with 3 languages
- <input type="checkbox"> Add 10 attributes of various types
- <input type="checkbox"> Add entry codes for list attributes
- <input type="checkbox"> Add translations for all languages
- <input type="checkbox"> Apply 5+ overlays
- <input type="checkbox"> Preview in View Schema
- <input type="checkbox"> Export as JSON
- <input type="checkbox"> Re-import exported JSON
- <input type="checkbox"> Verify 100% data fidelity

### 16.2 Complete Workflow - Uploaded & Edited
Test File: `dummyData/packages/questionnaire.json`

- <input type="checkbox"> Upload `questionnaire.json`
- <input type="checkbox"> Edit metadata
- <input type="checkbox"> Add/remove attributes
- <input type="checkbox"> Modify overlays
- <input type="checkbox"> Add new language
- <input type="checkbox"> Add translations for new language
- <input type="checkbox"> Export as ZIP
- <input type="checkbox"> Extract and verify all changes

### 16.3 Nested Schema Complete Workflow
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested package
- <input type="checkbox"> Edit root schema metadata
- <input type="checkbox"> Edit child schema attributes
- <input type="checkbox"> Add overlay to child schema only
- <input type="checkbox"> Switch between schemas multiple times
- <input type="checkbox"> Export package
- <input type="checkbox"> Re-import and verify structure
- <input type="checkbox"> Verify all edits persisted across all schemas

---

## 17. Compatibility Tests

### 17.1 Old Schema Format
- <input type="checkbox"> If available, upload old format schema (pre-refactor)
- <input type="checkbox"> Verify migration/compatibility
- <input type="checkbox"> Verify all features work
- <input type="checkbox"> Export and verify new format

### 17.2 Cross-Browser Testing
Test in each browser:

**Chrome:**
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Full edit workflow
- <input type="checkbox"> Export/import
- <input type="checkbox"> LocalStorage persistence

**Firefox:**
- <input type="checkbox"> Repeat Chrome tests

**Edge:**
- <input type="checkbox"> Repeat Chrome tests

**Safari (if available):**
- <input type="checkbox"> Repeat Chrome tests

### 17.3 Mobile/Responsive
- <input type="checkbox"> Open app on mobile device or resize browser
- <input type="checkbox"> Upload schema (if file upload works on mobile)
- <input type="checkbox"> Navigate pages
- <input type="checkbox"> Verify UI is responsive
- <input type="checkbox"> Verify touch interactions work

---

## 18. Performance & Stability

### 18.1 Memory Leaks
- <input type="checkbox"> Upload schema
- <input type="checkbox"> Navigate between all pages 20+ times
- <input type="checkbox"> Monitor browser memory (DevTools Performance)
- <input type="checkbox"> Verify no significant memory growth
- <input type="checkbox"> Verify no console warnings

### 18.2 Rapid Schema Switching
Test File: `dummyData/packages/nested_schemas.json`

- <input type="checkbox"> Upload nested schemas
- <input type="checkbox"> Rapidly switch between schemas (10+ times)
- <input type="checkbox"> Verify no crashes
- <input type="checkbox"> Verify correct schema always displays
- <input type="checkbox"> Verify no data corruption

### 18.3 Concurrent Edits Simulation
- <input type="checkbox"> Edit attribute on Details page
- <input type="checkbox"> Before saving/navigating, edit overlay
- <input type="checkbox"> Navigate to Language Details
- <input type="checkbox"> Make changes
- <input type="checkbox"> Navigate back to Details
- <input type="checkbox"> Verify all changes persisted correctly
- <input type="checkbox"> Verify no data loss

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
- <input type="checkbox"> All critical features tested and working
- <input type="checkbox"> No data loss or corruption observed
- <input type="checkbox"> Performance is acceptable for production
- <input type="checkbox"> Export/import cycle maintains data fidelity
- <input type="checkbox"> Multi-schema functionality works as expected
- <input type="checkbox"> LocalStorage persistence reliable
- <input type="checkbox"> Error handling is robust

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
