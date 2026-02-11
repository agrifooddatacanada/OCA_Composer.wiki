# Schema Context Refactor

This is internal developer documentation for transitioning from development in a single schema compatible branch to the new multischema compatible branch. The first half shows the before and after of handling schema data. The second half maps each application feature to its schema context dependencies, showing what data and operations were affected by the refactor.

## What Changed?

### Before (Old Context)
```javascript
// In App.js - Global Context held everything
const [languages, setLanguages] = useState([]);
const [attributeRowData, setAttributeRowData] = useState([]);
const [schemaDescription, setSchemaDescription] = useState({});
// ... 50+ more schema-specific states

<Context.Provider value={{ 
  languages, 
  setLanguages,
  attributeRowData,
  setAttributeRowData,
  // ... all mixed together
}}>
```

### After (New Schema Context)
```javascript
// In App.js - Global Context only holds app settings
<Context.Provider value={{
  currentPage,      // ✅ App navigation
  currentTheme,     // ✅ UI settings
  divisionGroup,    // ✅ Global classification
  customIsos,       // ✅ Global ISO codes
  // Schema data REMOVED from here
}}>

// NEW: Separate Schema Context
<MultiSchemaProvider>
  <YourApp />
</MultiSchemaProvider>

// In components - Use new hook
const { getSchema, updateSchema, getLanguages } = useMultiSchema();
```

---

## Key Concepts

### 1. Schema States Map
```javascript
schemaStates = {
  "EABCD1234...": {                    // Schema ID 1 (parent)
    metadata: { languages: [...], ... },
    attributes: [...],
    entryCodes: {...},
    // ... all schema data
  },
  "EXYZ5678...": {                     // Schema ID 2 (child)
    metadata: { languages: [...], ... },
    attributes: [...],
    // ... independent data
  },
  "__manual_creation__": {             // Temp ID for manual creation
    // ... manually created schema
  }
}
```

Each schema operates **independently** with its own complete state.

### 2. Current Schema ID
```javascript
currentSchemaId = "EABCD1234..."  // Which schema is being edited right now
```

Use `switchToSchema(schemaId)` to change which schema you're editing.

### 3. Package Upload (pkgUpload)
```javascript
pkgUpload = {
  bundle: { ... },           // OCA package structure
  dependencies: [...],       // Child schemas
  // Source of truth for schema structure
}
```

The original uploaded OCA package - used for exports and structure.

---

## How to Access Schema Data (Quick Guide)

### ❌ OLD WAY (Don't use anymore)
```javascript
import { Context } from "../App";

function MyComponent() {
  const { 
    languages,           // ❌ Not here anymore
    attributeRowData,    // ❌ Moved to schema context
    setLanguages         // ❌ Don't use
  } = useContext(Context);
}
```

### ✅ NEW WAY (Use this)
```javascript
import { useMultiSchema } from "../schema/schemaContext";

function MyComponent() {
  const { getSchema, updateSchema } = useMultiSchema();
  
  const schemaState = getSchema();
  const languages = schemaState.metadata.languages || [];
  const attributes = schemaState.attributes || [];
  
  // To update:
  updateSchema({
    metadata: {
      ...schemaState.metadata,
      languages: ["English", "French", "Spanish"]
    }
  });
}
```

---

## Common Patterns

### Pattern 1: Read Schema Data
```javascript
const { getSchema } = useMultiSchema();
const schemaState = getSchema();

// Access schema properties
const languages = schemaState.metadata?.languages || [];
const attributes = schemaState.attributes || [];
const entryCodes = schemaState.entryCodes || {};
const lanAttributeRowData = schemaState.lanAttributeRowData || {};
```

### Pattern 2: Update Schema Data
```javascript
const { getSchema, updateSchema } = useMultiSchema();
const schemaState = getSchema();

// Update attributes
updateSchema({
  attributes: [...schemaState.attributes, newAttribute]
});

// Update metadata
updateSchema({
  metadata: {
    ...schemaState.metadata,
    languages: [...schemaState.metadata.languages, "German"]
  }
});
```

### Pattern 3: Get Specific Schema (Multi-Schema)
```javascript
const { getSchemaById } = useMultiSchema();

const parentSchema = getSchemaById("EABCD1234...");
const childSchema = getSchemaById("EXYZ5678...");
```

### Pattern 4: Switch Active Schema
```javascript
const { switchToSchema, currentSchemaId } = useMultiSchema();

// Switch to editing a different schema
switchToSchema("EXYZ5678...");

// Check which schema is active
console.log("Editing schema:", currentSchemaId);
```

### Pattern 5: Build Export Package
```javascript
const { pkgBuildFromState, pkgUpload } = useMultiSchema();

// Build complete OCA package with all schemas and edits
const completePackage = pkgBuildFromState(pkgUpload);
```

---

## Schema State Structure

```javascript
schemaState = {
  metadata: {
    schemaName: "My Schema",
    languages: ["English", "French"],
    localized: {
      en: { name: "...", description: "..." },
      fr: { name: "...", description: "..." }
    },
    classification: "..."
  },
  
  attributes: [
    {
      name: "attribute1",
      type: "Text",
      isList: false,
      flagged: false,
      // ...
    }
  ],
  
  entryCodes: {
    attribute1: {
      en: [{ code: "1", label: "Option 1" }, ...],
      fr: [{ code: "1", label: "Option 1 FR" }, ...]
    }
  },
  
  lanAttributeRowData: {
    attribute1: {
      en: { label: "Attribute 1", description: "..." },
      fr: { label: "Attribut 1", description: "..." }
    }
  },
  
  // Overlay data
  characterEncodingOverlay: {...},
  attributeFormats: {...},
  unitRowData: {...},
  cardinalityData: {...},
  rangeData: {...},
  FormInformationRowData: {...},
  formBuilderPages: [...],
  dataStandardsRowData: {...},
  attributeFraming: {...},
  
  // Overlay selections
  overlaySelections: {
    characterEncoding: true,
    formatRules: true,
    // ...
  }
}
```

---

## Available Methods

### Core Methods
```javascript
const {
  // Read Operations
  getSchema,              // Get current schema
  getSchemaById,          // Get specific schema by ID
  getAttributesList,      // Get list of attribute names
  getLanguages,           // Get languages for current schema
  getCurrentSchemaId,     // Get active schema ID
  getOverlaySelections,   // Get selected overlays
  
  // Write Operations
  updateSchema,           // Update current schema
  updateOverlaySelection, // Toggle overlay on/off
  
  // Schema Management
  switchToSchema,         // Change active schema
  clearAllSchemas,        // Clear all schema data
  createChildSchemaPlaceholder, // Create new child schema
  
  // Package Operations
  pkgBuildFromState,      // Build OCA package from edits
  initializeFromPkgUpload, // Load OCA package into context
  setPkgUpload,           // Set package source
  
  // State
  schemaStates,           // Map of all schemas
  currentSchemaId,        // Active schema ID
  pkgUpload,              // Original package
  
  // Persistence
  saveToLocalStorage,     // Manual save
  loadFromLocalStorage    // Manual load
  
} = useMultiSchema();
```

---

## Migration Checklist for Existing Components

If you have an old component using global Context, here's how to migrate:

### Step 1: Change Import
```javascript
// OLD
import { Context } from "../App";

// NEW
import { useMultiSchema } from "../schema/schemaContext";
```

### Step 2: Update Hook Usage
```javascript
// OLD
const { 
  languages, 
  setLanguages,
  attributeRowData,
  setAttributeRowData 
} = useContext(Context);

// NEW
const { getSchema, updateSchema } = useMultiSchema();
const schemaState = getSchema();
const languages = schemaState.metadata?.languages || [];
const attributes = schemaState.attributes || [];
```

### Step 3: Update Read Operations
```javascript
// OLD
const firstLanguage = languages[0];
const attributeNames = attributeRowData.map(a => a.name);

// NEW
const firstLanguage = schemaState.metadata.languages[0];
const attributeNames = schemaState.attributes.map(a => a.name);
```

### Step 4: Update Write Operations
```javascript
// OLD
setLanguages([...languages, "German"]);
setAttributeRowData([...attributeRowData, newAttribute]);

// NEW
updateSchema({
  metadata: {
    ...schemaState.metadata,
    languages: [...schemaState.metadata.languages, "German"]
  }
});

updateSchema({
  attributes: [...schemaState.attributes, newAttribute]
});
```

---

## Testing Your Changes

### Quick Test
```javascript
// In browser console after loading schema:
import { useMultiSchema } from "./schema/schemaContext";

// In component with React DevTools:
// 1. Find component using useMultiSchema
// 2. Check hooks - should see context values
// 3. Verify schemaStates is populated
// 4. Verify currentSchemaId is set
```

### What to Verify
✅ Schema data loads correctly
✅ Edits persist when navigating pages
✅ Export includes all changes
✅ Re-importing works perfectly
✅ No console errors
✅ LocalStorage saves data
✅ Page refresh restores data

---

## Common Gotchas

### ❌ Problem: "Cannot read property of undefined"
```javascript
// BAD - might be undefined
const languages = schemaState.metadata.languages;

// GOOD - safe with fallback
const languages = schemaState?.metadata?.languages || [];
```

### ❌ Problem: Data not updating
```javascript
// BAD - direct mutation
schemaState.attributes.push(newAttribute);

// GOOD - immutable update
updateSchema({
  attributes: [...schemaState.attributes, newAttribute]
});
```

### ❌ Problem: Wrong schema data showing
```javascript
// Check which schema is active
console.log("Current schema ID:", currentSchemaId);

// If wrong, switch to correct one
switchToSchema(correctSchemaId);
```

### ❌ Problem: Changes not persisting
```javascript
// Verify updateSchema is called
updateSchema({ /* changes */ });

// Check LocalStorage
localStorage.getItem('oca_composer_multischema_state_v2');

// Make sure you're not clearing on accident
```

---

## When to Use Global Context vs Schema Context

### Use Global Context For:
- ✅ Page navigation (`currentPage`)
- ✅ UI theme (`currentTheme`)
- ✅ App-wide settings
- ✅ User preferences
- ✅ Modal/dialog states
- ✅ Loading states (global)

### Use Schema Context For:
- ✅ Schema metadata (name, description, languages)
- ✅ Attributes
- ✅ Entry codes
- ✅ Translations (language details)
- ✅ Overlays
- ✅ Anything that varies per schema

---

## Debugging Tips

### View Schema State in Console
```javascript
// In browser console (after loading page):
// Open React DevTools → Components
// Find component using useMultiSchema
// Look at hooks → Context values

// Or add temporary logging:
console.log("Schema State:", getSchema());
console.log("All Schemas:", schemaStates);
console.log("Current Schema ID:", currentSchemaId);
```

### Check LocalStorage
```javascript
// In browser console:
const stored = localStorage.getItem('oca_composer_multischema_state_v2');
console.log(JSON.parse(stored));
```

### Clear LocalStorage (Reset)
```javascript
// In browser console:
localStorage.removeItem('oca_composer_multischema_state_v2');
location.reload();
```

---

## Files to Know

### Core Files
- `src/schema/schemaContext.js` - Main context provider
- `src/schema/schemaStore.js` - CRUD operations
- `src/schema/ocaLoader.js` - Package loading
- `src/schema/ocaBuilder.js` - Package export
- `src/schema/schemaPersistence.js` - LocalStorage
- `src/App.js` - Global context (non-schema stuff)

### Key Components Using Schema Context
- `src/SchemaMetadata/` - Metadata editing
- `src/AttributeDetails/` - Attribute management
- `src/EntryCodes/` - Entry code management
- `src/LanguageDetails/` - Translations
- `src/Overlays/` - All overlay components
- `src/ViewSchema/` - Schema display
- `src/hooks/useOCAExport.js` - Export logic

---

## Quick Reference: Before & After

| Operation | Before | After |
|-----------|--------|-------|
| Get languages | `languages` from Context | `getSchema().metadata.languages` |
| Get attributes | `attributeRowData` from Context | `getSchema().attributes` |
| Update language | `setLanguages([...])` | `updateSchema({ metadata: {...}})` |
| Add attribute | `setAttributeRowData([...])` | `updateSchema({ attributes: [...] })` |
| Get entry codes | `savedEntryCodes` from Context | `getSchema().entryCodes` |
| Get translations | `lanAttributeRowData` from Context | `getSchema().lanAttributeRowData` |
| Switch schema | N/A (single schema only) | `switchToSchema(schemaId)` |
| Clear data | Multiple setters to clear | `clearAllSchemas()` |

---

## Summary

- **One Context → Two Contexts:** Global app settings vs. per-schema data
- **Single Schema → Multi-Schema:** Support for nested/child schemas
- **Direct State → Managed State:** Use `updateSchema()` instead of individual setters
- **Global Data → Per-Schema Data:** Each schema is independent
- **New Capability:** Switch between schemas while editing

**Key Takeaway:** All schema-specific data is now in `MultiSchemaContext`. Use `useMultiSchema()` hook to access it.

---

## Need Help?

- **Full Test Plan:** `TEST_PLAN_SCHEMA_CONTEXT_REFACTOR.md`
- **Feature Matrix:** `SCHEMA_CONTEXT_FEATURE_MATRIX.md`
- **Testing Guide:** `TESTING_GUIDE.md`
- **Smoke Test:** `QUICK_SMOKE_TEST_CHECKLIST.md`
- **Code:** `src/schema/schemaContext.js`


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
