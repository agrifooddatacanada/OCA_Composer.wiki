# Schema Context Feature Impact Matrix

## Overview
This document maps each application feature to its schema context dependencies, showing what data and operations were affected by the refactor.

---

## Feature Impact Legend
- 🔴 **Critical Impact** - Core functionality completely dependent on schema context
- 🟡 **Moderate Impact** - Partially dependent, significant changes
- 🟢 **Minor Impact** - Limited dependency, minor changes
- ⚪ **No Impact** - No schema context dependency

---

## 1. Schema Management

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Upload JSON/ZIP Bundle | 🔴 | `initializeFromPkgUpload`, `setPkgUpload`, `switchToSchema` | Loads schema data into context |
| Multi-Schema Package | 🔴 | All schema CRUD operations, `getSchemaById`, `schemaStates` | Manages multiple schemas |
| Clear Schema | 🔴 | `clearAllSchemas`, localStorage clear | Removes all schema data |
| Export Schema | 🔴 | `pkgBuildFromState`, `getSchemaById` | Builds export from context state |
| Schema Switching | 🔴 | `switchToSchema`, `currentSchemaId`, `getCurrentSchemaId` | Changes active schema |

---

## 2. Metadata Management

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Schema Name & Description | 🔴 | `updateSchema` (metadata.localized) | Per-language schema info |
| Language Management | 🔴 | `updateSchema` (metadata.languages), `getLanguages` | Add/remove languages |
| Classification Codes | 🔴 | `updateSchema` (metadata.classification) | Schema classification |
| Custom ISO Codes | 🟡 | Global Context (customIsos) | Minor schema context impact |

---

## 3. Attribute Management

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Add/Edit/Delete Attributes | 🔴 | `updateSchema` (attributes array) | Core attribute CRUD |
| Attribute Ordering | 🔴 | `updateSchema` (attributes array order) | Attribute sequence |
| Attribute Type Selection | 🔴 | `updateSchema` (attributes[].type) | Type definitions |
| Flagged Attributes | 🔴 | `updateSchema` (attributes[].flagged) | Sensitive flags |
| "Is List" Toggle | 🔴 | `updateSchema` (attributes[].isList) | Array attributes |
| Child Schema Creation | 🔴 | `createChildSchemaPlaceholder`, `updateSchema` | Nested schemas |
| Attributes List (Computed) | 🔴 | `getAttributesList` | Derived attribute names |

---

## 4. Entry Codes

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Manual Entry Code Creation | 🔴 | `updateSchema` (entryCodes) | Add codes manually |
| Upload Entry Codes CSV | 🔴 | `updateSchema` (entryCodes) | Import from file |
| Entry Codes from ZIP | 🔴 | `updateSchema` (entryCodes) | Extract from bundle |
| Multi-Language Entry Codes | 🔴 | `updateSchema` (entryCodes by language) | Translated codes |

---

## 5. Language Details (Translations)

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Attribute Labels | 🔴 | `updateSchema` (lanAttributeRowData) | Display names per language |
| Attribute Descriptions | 🔴 | `updateSchema` (lanAttributeRowData) | Help text per language |
| Entry Code Translations | 🔴 | `updateSchema` (lanAttributeRowData entries) | Translated code labels |
| Language Dropdown | 🔴 | `getLanguages` | Available languages from schema |

---

## 6. Overlays

### 6.1 Format Overlays
| Overlay Type | Impact | Schema Context Methods Used | Description |
|--------------|--------|------------------------------|-------------|
| Character Encoding | 🔴 | `updateSchema` (characterEncodingOverlay) | Encoding per attribute |
| Format Rules | 🔴 | `updateSchema` (attributeFormats) | Validation patterns |
| Conformance | 🔴 | `updateSchema` (attributeFormats) | Standards compliance |

### 6.2 Constraint Overlays
| Overlay Type | Impact | Schema Context Methods Used | Description |
|--------------|--------|------------------------------|-------------|
| Required Entries | 🔴 | `updateOverlaySelection`, `getOverlaySelections` | Required attributes |
| Cardinality | 🔴 | `updateSchema` (cardinalityData) | Min/max occurrences |
| Range | 🔴 | `updateSchema` (rangeData) | Value ranges |

### 6.3 Framing Overlays
| Overlay Type | Impact | Schema Context Methods Used | Description |
|--------------|--------|------------------------------|-------------|
| Unit Framing | 🔴 | `updateSchema` (unitRowData) | Units for numeric attrs |
| Attribute Framing | 🔴 | `updateSchema` (attributeFraming) | Attribute grouping |

### 6.4 Form Overlays
| Overlay Type | Impact | Schema Context Methods Used | Description |
|--------------|--------|------------------------------|-------------|
| Form Information | 🔴 | `updateSchema` (FormInformationRowData) | Form metadata |
| Form Builder | 🔴 | `updateSchema` (formBuilderPages) | Page structure |

### 6.5 Semantic Overlays
| Overlay Type | Impact | Schema Context Methods Used | Description |
|--------------|--------|------------------------------|-------------|
| Data Standards | 🔴 | `updateSchema` (dataStandardsRowData) | Ontology mappings |

### 6.6 Structural Overlays
| Overlay Type | Impact | Schema Context Methods Used | Description |
|--------------|--------|------------------------------|-------------|
| Ordering | 🔴 | Derived from attributes array order | Attribute sequence |

---

## 7. View & Visualization

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| View Grid | 🔴 | `getSchema`, all schema data | Display attributes |
| Schema Description View | 🔴 | `getSchema` (metadata) | Show name/desc |
| Language Switching | 🔴 | `getLanguages`, current language display | Change displayed language |
| Overlay Display | 🔴 | `getOverlaySelections`, overlay data | Show active overlays |
| Tree Visualization | 🔴 | `pkgUpload`, `schemaStates`, child relationships | Nested schema tree |
| Detailed vs Tree Toggle | 🟡 | Visualization state + schema data | View mode switching |

---

## 8. Data Validation

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Load Schema for Validation | 🔴 | `initializeFromPkgUpload`, `getSchema` | Schema to validate against |
| Attribute Validation Rules | 🔴 | `getSchema` (all overlay data) | Rules for validation |
| Current Schema Display | 🔴 | `currentSchemaId`, `getSchema` | Active schema info |

---

## 9. Export Operations

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| Export Single Schema JSON | 🔴 | `pkgBuildFromState`, `getSchema` | Build JSON bundle |
| Export Multi-Schema Package | 🔴 | `pkgBuildFromState`, `schemaStates`, all schemas | Build nested package |
| Export ZIP | 🔴 | `pkgBuildFromState` + ZIP builder | Create archive |
| Generate README | 🔴 | `getSchema`, all schema data | Human-readable doc |
| Generate Markdown | 🔴 | `getSchema`, overlay data | Markdown format doc |

---

## 10. Persistence

| Feature | Impact | Schema Context Methods Used | Description |
|---------|--------|------------------------------|-------------|
| LocalStorage Save | 🔴 | `saveToLocalStorage` | Persist schema states |
| LocalStorage Load | 🔴 | `loadFromLocalStorage` | Restore on refresh |
| State Synchronization | 🔴 | schemaStatesRef, setSchemaStates | Ref-state sync |

---

## 11. Pages/Routes Navigation

| Page | Impact | Schema Context Methods Used | Description |
|------|--------|------------------------------|-------------|
| Landing | 🟡 | Upload handlers | Entry point |
| Start Schema | 🟡 | Upload drop handlers | Initial upload |
| Schema Metadata | 🔴 | `getSchema`, `updateSchema` | Edit metadata |
| Attribute Details | 🔴 | `getSchema`, `updateSchema`, `getAttributesList` | Edit attributes |
| Entry Codes | 🔴 | `getSchema`, `updateSchema` | Manage codes |
| Language Details | 🔴 | `getSchema`, `updateSchema`, `getLanguages` | Translations |
| Overlays | 🔴 | `getSchema`, `updateSchema`, overlay methods | Apply overlays |
| View Schema | 🔴 | `getSchema`, `pkgUpload`, all display data | Final view |
| Create Manually | 🔴 | `updateSchema`, attribute creation | Manual schema builder |

---

## 12. Global Context vs Schema Context

### Moved TO Schema Context (from Global Context)
- ✅ `languages` → `metadata.languages` (per schema)
- ✅ `schemaDescription` → `metadata.localized` (per schema)
- ✅ `attributesList` → Computed from `attributes` (per schema)
- ✅ `attributeRowData` → `attributes` (per schema)
- ✅ `lanAttributeRowData` → Per schema
- ✅ `entryCodeRowData` / `savedEntryCodes` → Per schema
- ✅ `attributesWithLists` → Per schema
- ✅ `attributeFormats` → Per schema
- ✅ All overlay data → Per schema
- ✅ `pkgUpload` → Schema context (source of truth)

### Remain in Global Context
- ⚫ `currentPage` (navigation state)
- ⚫ `currentTheme` (UI theme)
- ⚫ `divisionGroup` (global classification selection)
- ⚫ `customIsos` (global custom language definitions)
- ⚫ `fileData` / `rawFile` (upload state)
- ⚫ `isZip` (upload type flag)
- ⚫ `showIntroCard` (UI state)
- ⚫ `history` (navigation history)

---

## 13. New Capabilities (Post-Refactor)

| Capability | Schema Context Methods | Description |
|------------|------------------------|-------------|
| Nested Schema Support | `getSchemaById`, `schemaStates map` | Multiple schemas in hierarchy |
| Schema Switching | `switchToSchema`, `currentSchemaId` | Edit different schemas |
| Per-Schema Independence | Separate state per schemaId | Isolated editing |
| Child Schema Creation | `createChildSchemaPlaceholder` | Add child dynamically |
| Multi-Schema Export | `pkgBuildFromState` with all states | Export complete packages |

---

## Testing Priority Matrix

### Priority 1 - MUST TEST (Critical Path)
1. Upload single schema → Edit → Export
2. Upload nested schema → Switch schemas → Edit each
3. Attribute CRUD operations
4. Overlay application and persistence
5. Export/import cycle data fidelity
6. LocalStorage persistence across refresh

### Priority 2 - SHOULD TEST (High Impact)
7. Language management and translations
8. Entry code management
9. All overlay types
10. Schema visualization (tree/detailed)
11. Multi-schema navigation

### Priority 3 - NICE TO TEST (Moderate Impact)
12. Error handling and edge cases
13. Large schemas (100+ attributes)
14. Special characters
15. Browser compatibility

---

## Schema Context API Reference

### Primary Methods
```javascript
// Access
const { getSchema, updateSchema, getSchemaById } = useMultiSchema();

// Schema Management
switchToSchema(schemaId)
clearAllSchemas()
getCurrentSchemaId()

// Data Access
getSchema() // Current schema
getSchemaById(schemaId) // Specific schema
getAttributesList() // Computed list
getLanguages() // Current schema languages

// Data Mutation
updateSchema(updates) // Partial schema update
createChildSchemaPlaceholder() // New child schema

// Overlay Management
updateOverlaySelection(overlayType, isSelected)
getOverlaySelections()

// Export/Import
pkgBuildFromState(pkgUpload) // Build package from states
initializeFromPkgUpload(pkg) // Load package into context

// Persistence
saveToLocalStorage()
loadFromLocalStorage()
```

---

## Summary

**Total Features Assessed:** 50+
**Critical Impact (🔴):** ~45 features
**Moderate Impact (🟡):** ~5 features
**Minor/No Impact:** ~5 features

**Conclusion:** The schema context refactor is a **major architectural change** that affects nearly all schema-related functionality. Comprehensive testing is essential before production deployment.
