# Database Schema Analysis: Frappe, Webstudio & Plasmic

## Overview

This document analyzes the database architectures of three visual website builders, focusing on data structures, variable flows, and implementation patterns.

## 1. Frappe Builder Database Schema

### Architecture Overview
```
┌─────────────────────┐
│  Builder Settings   │ (Singleton)
│  Global Config      │
└─────────────────────┘

┌─────────────────────┐    ┌─────────────────────┐
│ Builder Project     │    │   Block Template   │
│ Folder              │    │   (Pre-built)      │
└──────┬──────────────┘    └─────────────────────┘
       │
       ▼ (1:N)
┌─────────────────────┐    ┌─────────────────────┐
│   Builder Page      │◄──►│  Builder Variable   │
│   (Core Entity)     │    │  (Design System)   │
└──────┬──────────────┘    └─────────────────────┘
       │
       ▼ (1:N)
┌─────────────────────┐
│ Builder Component   │
│ (Reusable Blocks)   │
└─────────────────────┘

┌─────────────────────┐    ┌─────────────────────┐
│ Builder Client      │◄──►│ Builder Page Client │
│ Script              │    │ Script (Bridge)     │
└─────────────────────┘    └─────────────────────┘
```

### Core Data Flow
```
1. Project Creation
   Project Folder → Builder Page (draft_blocks)

2. Design Process
   Block Templates → Builder Page (blocks assembly)
   Builder Variables → CSS Custom Properties
   
3. Publishing Flow
   draft_blocks → blocks (published state)
   
4. Component Reuse
   Builder Page → Builder Component (extraction)
   Builder Component → Builder Page (insertion)
```

### Key Variables & Data Types

#### Builder Page (Primary Entity)
```json
{
  "name": "string (PK, auto-generated)",
  "page_name": "string (unique identifier)",
  "route": "string (URL path)",
  "published": "boolean (publication status)",
  "blocks": "JSON (published page structure)",
  "draft_blocks": "JSON (working copy)",
  "page_data_script": "Python (server-side data)",
  "project_folder": "FK → Builder Project Folder"
}
```

#### Block Structure (JSON Schema)
```json
{
  "blockId": "string (unique)",
  "element": "string (HTML tag)",
  "styles": {
    "property": "value (CSS)"
  },
  "attributes": {
    "attr": "value (HTML attributes)"
  },
  "children": ["Block[] (nested structure)"]
}
```

#### Design System Variables
```json
{
  "variable_name": "--primary-color",
  "type": "Color | Spacing",
  "value": "#007bff (light mode)",
  "dark_value": "#0056b3 (dark mode)",
  "is_standard": "boolean (system vs custom)"
}
```

#### Component Reuse Pattern
```json
{
  "component_id": "string (unique)",
  "component_name": "string (human-readable)",
  "block": "JSON (same structure as page blocks)",
  "for_web_page": "FK → Builder Page (origin)"
}
```

### Data Persistence Flow
```
┌────────────────┐
│ User Edits Page │
└────────┬───────┘
         │
         ▼
┌─────────────────┐    Auto-save (2s debounce)
│  draft_blocks   │◄─────────────────────────────────┐
│  (JSON field)   │                                  │
└────────┬────────┘                                  │
         │                                          │
         ▼ Publish Action                           │
┌─────────────────┐                                  │
│     blocks      │                                  │
│ (Published JSON)│                                  │
└─────────────────┘                                  │
                                                     │
┌─────────────────┐                                  │
│ Real-time Edit  │──────────────────────────────────┘
│ (Browser State) │
└─────────────────┘
```

---

## 2. Webstudio Database Schema

### Architecture Overview
```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Team     │◄──►│    User     │◄──►│ ClientRefs  │
│ (Billing)   │    │ (Identity)  │    │(External)   │
└──────┬──────┘    └─────────────┘    └─────────────┘
       │
       ▼ (1:N)
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Project   │◄──►│    Build    │◄──►│   Asset     │
│ (Container) │    │(Versioned)  │    │ (Files)     │
└──────┬──────┘    └─────────────┘    └─────────────┘
       │
       ▼ (1:N)                        ┌─────────────┐
┌─────────────┐                       │   Domain    │
│ProjectDomain│◄──────────────────────┤ (Hosting)   │
│ (Mapping)   │                       │             │
└─────────────┘                       └─────────────┘
```

### Build Data Structure (Core Innovation)
```
┌─────────────────────┐
│       Build         │
│  (Project Version)  │
├─────────────────────┤
│ pages: JSON[]       │ ← Page definitions
│ instances: JSON[]   │ ← Component instances
│ props: JSON[]       │ ← Component properties  
│ styles: JSON[]      │ ← CSS declarations
│ styleSources: JSON[]│ ← Style organization
│ breakpoints: JSON[] │ ← Responsive settings
│ dataSources: JSON[] │ ← API connections
│ resources: JSON[]   │ ← External resources
└─────────────────────┘
```

### Data Flow Pattern
```
1. User Interaction
   Canvas Edit → Local State (Nanostores)
   
2. State Persistence  
   Local State → Build.instances (JSON)
   Local State → Build.styles (JSON)
   
3. Build Generation
   Build Data → Static Site Generation
   Build Data → React Components
   
4. Deployment
   Generated Code → CDN (via Domain)
```

### Key Variables & Relationships

#### Project Entity
```json
{
  "id": "UUID (primary key)",
  "title": "string",
  "domain": "string (unique, auto-generated)",
  "userId": "FK → User",
  "marketplaceApprovalStatus": "enum",
  "isDeleted": "boolean (soft delete)"
}
```

#### Build Entity (Version Control)
```json
{
  "id": "UUID",
  "version": "integer (auto-increment)", 
  "projectId": "FK → Project",
  "pages": "JSON string (serialized array)",
  "instances": "JSON string (component tree)",
  "styles": "JSON string (CSS rules)",
  "publishStatus": "PENDING | PUBLISHED | FAILED"
}
```

#### Asset Management Pattern
```json
{
  "File": {
    "name": "string (filename as PK)",
    "format": "string (mime type)",
    "size": "integer (bytes)",
    "status": "UPLOADING | UPLOADED",
    "isDeleted": "boolean"
  },
  "Asset": {
    "id": "string (not unique globally)",
    "projectId": "FK → Project",
    "name": "FK → File.name",
    "filename": "string (project-specific)",
    "@@id": "[id, projectId] (composite key)"
  }
}
```

### State Management Flow
```
┌─────────────────┐    ┌─────────────────┐
│   Nanostores    │────│  Computed Values│
│  (Reactive)     │    │   (Derived)     │
└────────┬────────┘    └─────────────────┘
         │
         ▼ Auto-sync (2s)
┌─────────────────┐    ┌─────────────────┐
│ Build.instances │────│   tRPC API      │
│    (JSON)       │    │ (Type-safe)     │
└─────────────────┘    └─────────────────┘
         │
         ▼ Publish
┌─────────────────┐    ┌─────────────────┐
│ Static Files    │────│   CDN Deploy    │
│ (Generated)     │    │  (via Domain)   │
└─────────────────┘    └─────────────────┘
```

---

## 3. Plasmic Database Schema

### Architecture Overview
```
┌─────────────┐    ┌─────────────┐
│     Org     │◄──►│    Team     │ (Billing Unit)
│(Top Level)  │    │             │
└─────────────┘    └──────┬──────┘
                          │
                          ▼ (1:N)
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Workspace   │◄──►│   Project   │◄──►│   Branch    │
│(Container)  │    │ (Design)    │    │ (Version)   │
└─────────────┘    └──────┬──────┘    └─────────────┘
                          │
                          ▼ (1:N)
┌─────────────┐    ┌─────────────┐
│ProjectRev   │◄──►│   Bundle    │
│(Snapshot)   │    │ (Data)      │
└─────────────┘    └─────────────┘

┌─────────────┐    ┌─────────────┐
│     Pkg     │◄──►│ PkgVersion  │ (Component Library)
│(Package)    │    │ (Release)   │
└─────────────┘    └─────────────┘
```

### Bundle System (Core Innovation)
```json
{
  "Bundle": {
    "map": "BundleDict (all objects by UUID)",
    "deps": "PkgVersionId[] (dependencies)",
    "jsBundle": "string (pre-compiled JS)",
    "cssBundle": "string (pre-compiled CSS)"
  },
  "BundleDict": {
    "[uuid]": "ObjInst (serialized model object)"
  }
}
```

### Data Flow Architecture
```
1. Design Creation
   UI Actions → MobX Observable Model
   
2. Change Tracking
   MobX Observer → ChangeRecord[] 
   ChangeRecord → Auto-save (2s debounce)
   
3. Bundle Generation  
   Observable Model → Bundle.map (serialization)
   Dependencies → Bundle.deps (resolution)
   
4. Version Control
   Bundle → ProjectRevision (immutable snapshot)
   ProjectRevision → Branch (feature development)
   
5. Package Publishing
   Bundle → PkgVersion (reusable components)
   PkgVersion → CDN Distribution
```

### Key Variables & Data Types

#### Project Revision (Version Control)
```json
{
  "id": "string (opaque ID)",
  "projectId": "FK → Project",
  "branchId": "FK → Branch", 
  "revision": "integer (per branch sequence)",
  "data": "JSON (complete bundle)",
  "dataLength": "integer (size tracking)",
  "createdAt": "timestamp"
}
```

#### Bundle Structure
```json
{
  "Component": {
    "uuid": "string (unique identifier)",
    "name": "string", 
    "type": "component",
    "tplTree": "TplNode (template structure)",
    "variants": "Variant[] (state variations)"
  },
  "TplNode": {
    "uuid": "string",
    "type": "tag | component | slot",
    "tag": "string (HTML element)",
    "children": "TplNode[]",
    "vsettings": "VariantSetting[]"
  }
}
```

### CMS Integration
```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│CmsDatabase  │◄──►│  CmsTable   │◄──►│   CmsRow    │
│(Container)  │    │ (Schema)    │    │ (Content)   │
└─────────────┘    └─────────────┘    └──────┬──────┘
                                             │
                                             ▼ (1:N)
                                     ┌─────────────┐
                                     │CmsRowRev    │
                                     │(History)    │
                                     └─────────────┘
```

#### CMS Data Flow
```json
{
  "CmsTable": {
    "identifier": "string (table name)",
    "schema": "JSON (field definitions)",
    "settings": "JSON (table config)"
  },
  "CmsRow": {
    "identifier": "string (row ID)",
    "data": "JSON (published content)",
    "draftData": "JSON (unpublished changes)",
    "rank": "string (lexicographic ordering)"
  }
}
```

---

## Comparative Analysis

### Data Storage Patterns

| System | Primary Pattern | Strengths | Weaknesses |
|---------|----------------|-----------|------------|
| **Frappe** | Simple JSON in single table | Fast queries, easy to understand | No relational benefits, limited querying |
| **Webstudio** | Normalized tables with JSON fields | Good balance, type safety with tRPC | Complex JOINs, migration overhead |
| **Plasmic** | Bundle system with bundles | Excellent versioning, dependency management | High complexity, storage overhead |

### Version Control Approaches

```
Frappe:  draft_blocks → blocks (simple)
         [Working] → [Published]

Webstudio: Build.version (incremental)
          [Build 1] → [Build 2] → [Build 3]
          
Plasmic:  ProjectRevision per Branch
         [main/rev1] → [main/rev2]
              ↓
         [feature/rev1] → [feature/rev2]
```

### State Management Patterns

```
Frappe:   Direct DOM → JSON → Database
          ├── Simple but limited
          └── No sophisticated state management

Webstudio: UI → Nanostores → tRPC → Database
          ├── Reactive updates
          ├── Computed values
          └── Type-safe API

Plasmic:   UI → MobX Observable → Bundle → Database
          ├── Change tracking
          ├── Undo/Redo system
          └── Complex but powerful
```

### Performance Optimization Strategies

| System | Caching Strategy | Query Optimization | Scale Approach |
|---------|------------------|-------------------|----------------|
| **Frappe** | Application-level cache | Simple indexed queries | Vertical scaling |
| **Webstudio** | Database views, JSON indexing | Composite indexes, materialized views | Horizontal with CDN |
| **Plasmic** | Bundle pre-compilation | Extensive indexing, soft deletes | Multi-tenant with bundles |

### Data Migration Patterns

```
Frappe:   Simple field migrations
         Old JSON → Transform → New JSON
         
Webstudio: Prisma migrations  
          Schema Change → Auto-migration
          
Plasmic:   Bundle migrations
          Old Bundle → Migration Script → New Bundle
          ├── 250+ migrations handled
          └── Data model versioning
```

---

## Implementation Recommendations

### For Simple Projects (Frappe Approach)
```typescript
// Next.js Schema - Simple approach
model Project {
  id        String @id @default(cuid())
  name      String
  userId    String
  published Boolean @default(false)
  
  // Simple JSON storage like Frappe
  draftData Json?  // Working copy
  liveData  Json?  // Published version
  
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### For Professional Projects (Webstudio Approach)
```typescript
// Next.js Schema - Normalized approach  
model Project {
  id     String @id @default(cuid())
  name   String
  userId String
  
  builds Build[]
  assets Asset[]
}

model Build {
  id        String @id @default(cuid())
  version   Int
  projectId String
  
  // JSON fields for flexibility
  components String @default("[]")
  styles     String @default("[]")
  
  publishStatus PublishStatus
  
  project Project @relation(fields: [projectId], references: [id])
  @@unique([projectId, version])
}
```

### For Enterprise Projects (Plasmic Approach)
```typescript
// Next.js Schema - Bundle approach
model Project {
  id          String @id @default(cuid())
  name        String 
  workspaceId String
  
  revisions ProjectRevision[]
  branches  Branch[]
}

model ProjectRevision {
  id        String @id @default(cuid())
  projectId String
  branchId  String  
  revision  Int
  
  // Bundle data
  bundle    Json    // Complete project snapshot
  bundleSize Int    // Size tracking
  
  createdAt DateTime @default(now())
  
  @@unique([projectId, branchId, revision])
}
```

### Variable Flow Patterns

```typescript
// Pattern 1: Simple State (Frappe-style)
const updateProject = (changes: any) => {
  setDraftData(prev => ({ ...prev, ...changes }));
  debouncedSave(draftData); // Auto-save after 2s
};

// Pattern 2: Reactive State (Webstudio-style)  
const $components = atom(new Map());
const $computedStyles = computed([$components], (components) => {
  // Derive styles from components
  return computeStyles(components);
});

// Pattern 3: Observable State (Plasmic-style)
class ProjectStore {
  @observable components = new Map();
  @action updateComponent(id: string, changes: any) {
    this.components.set(id, { ...this.components.get(id), ...changes });
    this.recordChange(id, changes); // Change tracking
  }
}
```

---

## Summary: Key Takeaways

### Choose Your Approach Based On:

#### **Simple Projects → Frappe Pattern**
- Single developer or small team
- Simple websites with basic interactivity
- Fast development and deployment needed
- Limited collaborative features required

```
Pros: Simple, fast, easy to understand
Cons: Limited scalability, no sophisticated versioning
```

#### **Professional Projects → Webstudio Pattern**  
- Growing teams with collaboration needs
- Professional websites with complex layouts
- Need for proper versioning and asset management
- Integration with existing tools/workflows

```
Pros: Good balance of features vs complexity, type-safe APIs
Cons: More complex than needed for simple sites
```

#### **Enterprise Projects → Plasmic Pattern**
- Large teams with complex collaboration
- Component libraries and design systems
- Advanced versioning and branching needed
- Enterprise-grade features and compliance

```
Pros: Sophisticated features, excellent versioning, component reuse
Cons: High complexity, significant development overhead
```

### Critical Variables to Track:
1. **Project State**: `draftData` vs `publishedData` vs `bundle`
2. **Component Tree**: Hierarchical structure in JSON
3. **Style Definitions**: CSS rules and responsive breakpoints  
4. **Asset References**: File storage and project-scoped metadata
5. **Version History**: Change tracking and rollback capability
6. **User Permissions**: Access control and collaboration rules

### Data Flow Patterns:
```
UI Interaction → State Management → Persistence → Publishing
     ↓               ↓              ↓           ↓
   Events         Observable      Database    Static Files
  (User Input)   (Reactive)      (Durable)   (Deployed)
```