# Next.js AI Website Builder: Comprehensive Implementation Guide

## Database Schema Analysis & Recommendation

### How Each System Handles Data Persistence:

#### **Frappe Builder**
- **Storage**: Single JSON column `draft_blocks` and `blocks` (published)
- **Schema**: Simple DocType with draft/publish workflow
- **Versioning**: None - overwrites data
- **Performance**: Fast reads/writes, limited querying

**Architecture Overview:**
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
└─────────────────────┘    └─────────────────────┘
```

**Variable Flow Pattern:**
```
User Edits Page → draft_blocks (JSON) → Auto-save (2s debounce)
                       │
                       ▼ Publish Action
                  blocks (Published JSON)
```

**Key Variables:**
- `draft_blocks`: Working copy (JSON)
- `blocks`: Published version (JSON, read-only)
- `page_data_script`: Python server-side logic
- `published`: Boolean publication status

```python
# Frappe DocType structure
{
  "doctype": "Builder Page",
  "fields": [
    {"fieldname": "draft_blocks", "fieldtype": "JSON"},
    {"fieldname": "blocks", "fieldtype": "JSON", "read_only": 1},
    {"fieldname": "published", "fieldtype": "Check"}
  ]
}
```

#### **Webstudio**  
- **Storage**: Fully normalized with separate tables for instances, props, styles
- **Schema**: PostgreSQL with Prisma ORM, complex relationships
- **Versioning**: Build snapshots with tRPC API layer
- **Performance**: Complex JOINs, good for queries

**Architecture Overview:**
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
└─────────────┘    └─────────────┘    └─────────────┘
```

**Data Flow Pattern:**
```
Canvas Edit → Nanostores (Reactive) → tRPC API (Type-safe)
                    │                     │
                    ▼ Auto-sync (2s)      ▼
            Build.instances (JSON) → Static Generation
```

**Key Variables:**
- `instances`: Component tree (JSON string)
- `props`: Component properties (JSON string)
- `styles`: CSS declarations (JSON string)
- `version`: Build sequence number (integer)
- `publishStatus`: PENDING | PUBLISHED | FAILED

```sql
-- Webstudio's normalized approach
CREATE TABLE "Instance" (
  "id" TEXT PRIMARY KEY,
  "component" TEXT NOT NULL,
  "parentId" TEXT REFERENCES "Instance"("id")
);

CREATE TABLE "Prop" (
  "id" TEXT PRIMARY KEY,
  "instanceId" TEXT REFERENCES "Instance"("id"),
  "name" TEXT NOT NULL,
  "value" JSONB
);
```

#### **Plasmic Studio**
- **Storage**: Bundle system with hierarchical JSON + metadata tables
- **Schema**: TypeORM with sophisticated bundle migrations
- **Versioning**: Complete project snapshots with diffs
- **Performance**: Balanced approach with bundle caching

**Architecture Overview:**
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
```

**Data Flow Pattern:**
```
UI Actions → MobX Observable → ChangeRecord[] → Auto-save (2s)
                  │                │                  │
                  ▼                ▼                  ▼
            Bundle.map      Change History       Database
                  │
                  ▼ Bundle Generation
          PkgVersion (Published Components)
```

**Key Variables:**
- `bundle.map`: All project objects by UUID (BundleDict)
- `bundle.deps`: Package dependencies (PkgVersionId[])
- `revision`: Per-branch sequence number
- `data`: Complete project snapshot (JSON)
- `jsBundle`: Pre-compiled JavaScript (string)
- `cssBundle`: Pre-compiled CSS (string)

```typescript
// Plasmic's bundle structure
interface Bundle {
  map: BundleDict; // All objects by UUID
  deps: PkgVersionId[]; // Dependencies
  jsBundle?: string; // Pre-compiled code
}
```  

### Recommended Schema (Best of All Three):

**Storage Pattern Comparison:**

| System | Primary Pattern | Variable Flow | Strengths |
|---------|----------------|---------------|------------|
| **Frappe** | Simple JSON in single table | Direct DOM → JSON → Database | Fast queries, easy to understand |
| **Webstudio** | Normalized tables with JSON fields | UI → Nanostores → tRPC → Database | Good balance, type safety |
| **Plasmic** | Bundle system with metadata | UI → MobX Observable → Bundle → Database | Excellent versioning, dependency management |

**Version Control Patterns:**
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

```prisma
// schema.prisma
model Project {
  id          String   @id @default(cuid())
  name        String
  domain      String?  @unique
  userId      String
  
  // Draft/Publish Pattern (from Frappe)
  published   Boolean  @default(false)
  publishedAt DateTime?
  
  // Current state
  draftData   Json?    // Working copy
  liveData    Json?    // Published version
  
  // Metadata
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relations
  versions    ProjectVersion[]
  assets      Asset[]
  
  @@map("projects")
}

// Version History (inspired by Plasmic bundles)
model ProjectVersion {
  id        String   @id @default(cuid())
  projectId String
  version   Int
  data      Json     // Complete project snapshot
  changes   Json?    // Diff from previous version
  message   String?  // Commit message
  createdAt DateTime @default(now())
  
  project   Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  
  @@unique([projectId, version])
  @@map("project_versions")
}

// Asset Management (from Webstudio)
model Asset {
  id        String   @id @default(cuid())
  projectId String
  filename  String
  url       String
  type      AssetType
  size      Int
  metadata  Json?    // dimensions, alt text, etc.
  createdAt DateTime @default(now())
  
  project   Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  
  @@map("assets")
}

enum AssetType {
  IMAGE
  VIDEO  
  DOCUMENT
  FONT
}
```

### Core Data Types & Variables

**Key Variables Across All Systems:**

| Variable Type | Purpose | Examples |
|---------------|---------|----------|
| **Project State** | Current editing status | `draftData`, `publishedData`, `bundle` |
| **Component Tree** | UI structure hierarchy | Nested JSON with parent-child relationships |
| **Style Definitions** | CSS rules & responsive design | Breakpoint-specific styles, computed values |
| **Asset References** | File storage & metadata | Project-scoped filenames, CDN URLs |
| **Version History** | Change tracking & rollback | Auto-generated snapshots, diff records |
| **User Permissions** | Access control & collaboration | Workspace roles, edit permissions |

**Data Flow Pattern (Universal):**
```
UI Interaction → State Management → Persistence → Publishing
     │               │              │           │
   Events         Observable      Database    Static Files
  (User Input)   (Reactive)      (Durable)   (Deployed)
```

### Data Structure Pattern:

```typescript
// Core component representation
interface ComponentData {
  id: string;
  type: 'container' | 'text' | 'image' | 'button' | 'ai-generated';
  
  // Layout properties (from Webstudio)
  layout: {
    display: 'flex' | 'grid' | 'block' | 'absolute';
    flexDirection?: 'row' | 'column';
    gridTemplate?: string;
    position?: 'relative' | 'absolute';
  };
  
  // Styles (flattened, not relational like Webstudio)
  styles: Record<string, any>;
  
  // Content and props
  props: Record<string, any>;
  children: ComponentData[];
  
  // AI metadata (new addition)
  aiGenerated?: {
    prompt: string;
    model: string;
    timestamp: string;
    confidence: number;
  };
  
  // Responsive data
  responsive: {
    mobile?: Partial<ComponentData>;
    tablet?: Partial<ComponentData>;
  };
}

// Project data structure
interface ProjectData {
  components: ComponentData[];
  globalStyles: Record<string, any>;
  settings: {
    theme: 'light' | 'dark';
    breakpoints: Record<string, number>;
  };
}
```

## How Each System Implements Core Features

### 1. Drag & Drop Implementation Analysis

#### **Frappe Builder**
Uses `useCanvasDropZone.ts` with layout-aware insertion:

```typescript
// Frappe's approach - simple but effective
const findDropIndex = (ev: DragEvent, parentElement: HTMLElement, layoutDirection: LayoutDirection) => {
  const childElements = Array.from(parentElement.querySelectorAll(":scope > .__builder_component__"));
  const mousePos = layoutDirection === "row" ? ev.clientX : ev.clientY;
  
  // Simple midpoint calculation
  const childPositions = childElements.map((child, idx) => {
    const rect = child.getBoundingClientRect();
    const midPoint = layoutDirection === "row" ? rect.left + rect.width / 2 : rect.top + rect.height / 2;
    return { midPoint, idx };
  });
  
  return mousePos <= childPositions[closestIndex].midPoint ? closestIndex : closestIndex + 1;
};
```

**Strengths**: Simple, easy to debug, works well for basic layouts  
**Weaknesses**: Limited layout intelligence, no grid support

**Next.js Implementation**:
```typescript
// hooks/useSimpleDragDrop.ts - Frappe approach for Next.js
import { useState, useCallback } from 'react';

export function useSimpleDragDrop() {
  const [draggedId, setDraggedId] = useState<string | null>(null);

  const handleDragStart = useCallback((id: string, event: React.DragEvent) => {
    setDraggedId(id);
    event.dataTransfer.effectAllowed = 'move';
  }, []);

  const handleDragOver = useCallback((event: React.DragEvent) => {
    event.preventDefault();
    event.dataTransfer.dropEffect = 'move';
  }, []);

  const handleDrop = useCallback((event: React.DragEvent, containerId: string) => {
    event.preventDefault();
    if (!draggedId) return;

    const container = event.currentTarget as HTMLElement;
    const children = Array.from(container.children) as HTMLElement[];
    const rect = container.getBoundingClientRect();
    const mouseY = event.clientY - rect.top;

    // Simple insertion logic like Frappe
    let insertIndex = children.length;
    for (let i = 0; i < children.length; i++) {
      const childRect = children[i].getBoundingClientRect();
      const childMiddle = childRect.top + childRect.height / 2 - rect.top;
      if (mouseY < childMiddle) {
        insertIndex = i;
        break;
      }
    }

    // Call your move function
    moveComponent(draggedId, containerId, insertIndex);
    setDraggedId(null);
  }, [draggedId]);

  return { draggedId, handleDragStart, handleDragOver, handleDrop };
}

// Usage in component
function SimpleCanvas({ components, onMove }) {
  const { draggedId, handleDragStart, handleDragOver, handleDrop } = useSimpleDragDrop();

  return (
    <div 
      className="canvas"
      onDragOver={handleDragOver}
      onDrop={(e) => handleDrop(e, 'root')}
    >
      {components.map(component => (
        <div
          key={component.id}
          draggable
          onDragStart={(e) => handleDragStart(component.id, e)}
          className={`component ${draggedId === component.id ? 'dragging' : ''}`}
        >
          {component.content}
        </div>
      ))}
    </div>
  );
}
```

#### **Webstudio**
Sophisticated custom primitives with gesture detection:

```typescript
// Webstudio's advanced approach
export const computeIndicatorPlacement = (options: PlacementIndicatorOptions) => {
  const { placement, element } = options;
  const parentRect = element.getBoundingClientRect();
  const { closestChildIndex, indexAdjustment, childrenOrientation } = placement;

  // Three-tier placement algorithm
  let placementIndicator = getPlacementBetween(parentRect, closestChildRect, neighbourChildRect);
  
  if (placementIndicator === undefined) {
    placementIndicator = getPlacementNextTo(
      parentRect, closestChildRect, childrenOrientation,
      indexAdjustment > 0 ? "forward" : "backward"
    );
  }

  if (placementIndicator === undefined) {
    placementIndicator = getPlacementInside(parentRect, childrenOrientation);
  }
};
```

**Strengths**: Precise geometric calculations, handles complex layouts  
**Weaknesses**: Complex codebase, performance overhead

**Next.js Implementation**:
```typescript
// hooks/useAdvancedDragDrop.ts - Webstudio approach for Next.js
import { useState, useCallback, useRef } from 'react';

interface PlacementIndicator {
  x: number;
  y: number;
  width: number;
  height: number;
  type: 'between' | 'nextTo' | 'inside';
}

export function useAdvancedDragDrop() {
  const [placementIndicator, setPlacementIndicator] = useState<PlacementIndicator | null>(null);
  const dragDataRef = useRef<{ id: string; startPos: { x: number; y: number } } | null>(null);

  const calculatePlacement = useCallback((event: React.DragEvent, container: HTMLElement): PlacementIndicator | null => {
    const rect = container.getBoundingClientRect();
    const children = Array.from(container.children) as HTMLElement[];
    const mouseX = event.clientX - rect.left;
    const mouseY = event.clientY - rect.top;

    if (children.length === 0) {
      return {
        x: rect.left,
        y: rect.top,
        width: rect.width,
        height: rect.height,
        type: 'inside'
      };
    }

    // Find closest child (Webstudio's geometric approach)
    let closestChild: HTMLElement | null = null;
    let shortestDistance = Infinity;

    children.forEach(child => {
      const childRect = child.getBoundingClientRect();
      const centerX = childRect.left + childRect.width / 2 - rect.left;
      const centerY = childRect.top + childRect.height / 2 - rect.top;
      const distance = Math.sqrt(Math.pow(mouseX - centerX, 2) + Math.pow(mouseY - centerY, 2));
      
      if (distance < shortestDistance) {
        shortestDistance = distance;
        closestChild = child;
      }
    });

    if (!closestChild) return null;

    const childRect = closestChild.getBoundingClientRect();
    const style = getComputedStyle(container);
    const isColumn = style.flexDirection === 'column';

    // Three-tier placement like Webstudio
    if (isColumn) {
      const threshold = childRect.top + childRect.height / 2;
      if (event.clientY < threshold) {
        // Place before
        return {
          x: rect.left,
          y: childRect.top - 2,
          width: rect.width,
          height: 4,
          type: 'between'
        };
      } else {
        // Place after
        return {
          x: rect.left,
          y: childRect.bottom - 2,
          width: rect.width,
          height: 4,
          type: 'between'
        };
      }
    } else {
      const threshold = childRect.left + childRect.width / 2;
      if (event.clientX < threshold) {
        return {
          x: childRect.left - 2,
          y: rect.top,
          width: 4,
          height: rect.height,
          type: 'between'
        };
      } else {
        return {
          x: childRect.right - 2,
          y: rect.top,
          width: 4,
          height: rect.height,
          type: 'between'
        };
      }
    }
  }, []);

  const handleDragOver = useCallback((event: React.DragEvent, container: HTMLElement) => {
    event.preventDefault();
    const indicator = calculatePlacement(event, container);
    setPlacementIndicator(indicator);
  }, [calculatePlacement]);

  return {
    placementIndicator,
    handleDragOver,
    setPlacementIndicator
  };
}

// Advanced Canvas Component
function AdvancedCanvas({ components }) {
  const { placementIndicator, handleDragOver, setPlacementIndicator } = useAdvancedDragDrop();
  const canvasRef = useRef<HTMLDivElement>(null);

  return (
    <>
      <div
        ref={canvasRef}
        className="advanced-canvas"
        onDragOver={(e) => canvasRef.current && handleDragOver(e, canvasRef.current)}
        onDragLeave={() => setPlacementIndicator(null)}
      >
        {components.map(component => (
          <ComponentRenderer key={component.id} component={component} />
        ))}
      </div>
      
      {/* Webstudio-style placement indicator */}
      {placementIndicator && (
        <div
          style={{
            position: 'fixed',
            left: placementIndicator.x,
            top: placementIndicator.y,
            width: placementIndicator.width,
            height: placementIndicator.height,
            backgroundColor: '#007bff',
            borderRadius: '2px',
            pointerEvents: 'none',
            zIndex: 9999,
          }}
        />
      )}
    </>
  );
}
```

#### **Plasmic Studio**
Multi-layout system with container type detection:

```typescript
// Plasmic's container-aware system
function createContainerIcon(container: Selectable) {
  const style = getComputedStyleForVal(container);
  const containerType = getRshContainerType(style);
  return (
    <div className="dnd__container-tag__icon">
      {containerType === ContainerLayoutType.free && FREE_CONTAINER_ICON}
      {containerType === ContainerLayoutType.grid && GRID_CONTAINER_ICON}
      {containerType === ContainerLayoutType.flexColumn && VERT_STACK_ICON}
      {containerType === ContainerLayoutType.flexRow && HORIZ_STACK_ICON}
    </div>
  );
}
```

**Strengths**: Visual feedback, supports all layout types, great UX  
**Weaknesses**: Heavy abstraction, cross-iframe complexity

**Next.js Implementation**:
```typescript
// hooks/useContainerAwareDragDrop.ts - Plasmic approach for Next.js
import { useState, useCallback } from 'react';

type ContainerType = 'flex-row' | 'flex-column' | 'grid' | 'absolute' | 'flow';

interface ContainerInfo {
  id: string;
  type: ContainerType;
  rect: DOMRect;
  canAccept: boolean;
}

export function useContainerAwareDragDrop() {
  const [activeContainers, setActiveContainers] = useState<ContainerInfo[]>([]);
  const [draggedComponent, setDraggedComponent] = useState<any>(null);

  const detectContainerType = useCallback((element: HTMLElement): ContainerType => {
    const style = getComputedStyle(element);
    
    if (style.display === 'grid') return 'grid';
    if (style.display === 'flex') {
      return style.flexDirection.includes('column') ? 'flex-column' : 'flex-row';
    }
    if (style.position === 'absolute' || style.position === 'relative') return 'absolute';
    return 'flow';
  }, []);

  const validateDrop = useCallback((containerType: ContainerType, draggedType: string): boolean => {
    // Plasmic-style validation rules
    const rules: Record<ContainerType, string[]> = {
      'flex-row': ['button', 'text', 'image', 'container'],
      'flex-column': ['button', 'text', 'image', 'container'],
      'grid': ['button', 'text', 'image'],
      'absolute': ['button', 'text', 'image'],
      'flow': ['text', 'image']
    };
    
    return rules[containerType]?.includes(draggedType) || false;
  }, []);

  const scanForContainers = useCallback((event: React.DragEvent) => {
    const containers: ContainerInfo[] = [];
    const droppableElements = document.querySelectorAll('[data-droppable="true"]');
    
    droppableElements.forEach(element => {
      const rect = element.getBoundingClientRect();
      const type = detectContainerType(element as HTMLElement);
      const canAccept = draggedComponent ? validateDrop(type, draggedComponent.type) : true;
      
      containers.push({
        id: element.id,
        type,
        rect,
        canAccept
      });
    });
    
    setActiveContainers(containers);
  }, [detectContainerType, validateDrop, draggedComponent]);

  const handleDragStart = useCallback((component: any) => {
    setDraggedComponent(component);
  }, []);

  const handleDragEnd = useCallback(() => {
    setDraggedComponent(null);
    setActiveContainers([]);
  }, []);

  return {
    activeContainers,
    draggedComponent,
    scanForContainers,
    handleDragStart,
    handleDragEnd
  };
}

// Container Icons Component (Plasmic-style)
function ContainerIcons({ containers }: { containers: ContainerInfo[] }) {
  const getIcon = (type: ContainerType) => {
    const icons = {
      'flex-row': '↔️',
      'flex-column': '↕️', 
      'grid': '⊞',
      'absolute': '📍',
      'flow': '📄'
    };
    return icons[type];
  };

  return (
    <>
      {containers.map(container => (
        <div
          key={container.id}
          style={{
            position: 'fixed',
            left: container.rect.right - 40,
            top: container.rect.top + 5,
            backgroundColor: container.canAccept ? '#007bff' : '#dc3545',
            color: 'white',
            padding: '4px 8px',
            borderRadius: '4px',
            fontSize: '12px',
            fontWeight: 'bold',
            pointerEvents: 'none',
            zIndex: 10000,
            opacity: 0.9
          }}
        >
          {getIcon(container.type)} {container.type}
        </div>
      ))}
    </>
  );
}

// Usage in Plasmic-style Canvas
function ContainerAwareCanvas({ components }) {
  const { activeContainers, draggedComponent, scanForContainers, handleDragStart, handleDragEnd } = useContainerAwareDragDrop();

  return (
    <>
      <div 
        className="container-aware-canvas"
        onDragOver={scanForContainers}
      >
        {components.map(component => (
          <div
            key={component.id}
            data-droppable="true"
            draggable
            onDragStart={() => handleDragStart(component)}
            onDragEnd={handleDragEnd}
          >
            <ComponentRenderer component={component} />
          </div>
        ))}
      </div>
      
      {/* Show container info during drag */}
      {draggedComponent && <ContainerIcons containers={activeContainers} />}
    </>
  );
}
```

### 2. State Management Comparison

#### **Frappe Builder**
Simple Frappe framework integration:

```python
# Auto-save with simple state
def savePage(self):
    page_data = json.dumps([getCopyWithoutParent(block) for block in canvas_blocks])
    return webPages.setValue.submit({
        'name': self.selectedPage,
        'draft_blocks': page_data
    })
```

**Next.js Implementation**:
```typescript
// stores/simpleProjectStore.ts - Frappe approach with Zustand
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface SimpleProjectState {
  draftData: any;
  publishedData: any;
  isPublished: boolean;
  
  updateDraft: (data: any) => void;
  publishDraft: () => Promise<void>;
  saveDraft: () => Promise<void>;
}

export const useSimpleProjectStore = create<SimpleProjectState>()(persist(
  (set, get) => ({
    draftData: null,
    publishedData: null,
    isPublished: false,
    
    updateDraft: (data) => set({ draftData: data }),
    
    saveDraft: async () => {
      const { draftData } = get();
      await fetch('/api/projects/save-draft', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ draftData })
      });
    },
    
    publishDraft: async () => {
      const { draftData } = get();
      await fetch('/api/projects/publish', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ data: draftData })
      });
      
      set({ 
        publishedData: draftData, 
        isPublished: true 
      });
    }
  }),
  { name: 'simple-project-storage' }
));

// Auto-save hook (Frappe style)
export function useAutoSave() {
  const saveDraft = useSimpleProjectStore(state => state.saveDraft);
  const draftData = useSimpleProjectStore(state => state.draftData);
  
  useEffect(() => {
    if (!draftData) return;
    
    const timeoutId = setTimeout(() => {
      saveDraft();
    }, 2000);
    
    return () => clearTimeout(timeoutId);
  }, [draftData, saveDraft]);
}
```

#### **Webstudio**
Nanostores with computed values:

```typescript
// Reactive state with indexes
export const $stylesIndex = computed(
  [$styles, $styleSourceSelections],
  (styles, styleSourceSelections) => {
    const stylesByInstanceId = new Map();
    // Efficient indexing logic
    return { stylesByInstanceId, stylesByStyleSourceId };
  }
);
```

**Next.js Implementation**:
```typescript
// stores/webstudioStyleStore.ts - Nanostores approach adapted for Next.js
import { create } from 'zustand';
import { subscribeWithSelector } from 'zustand/middleware';

interface WebstudioStyleState {
  instances: Map<string, any>;
  props: Map<string, any>;
  styles: Map<string, any>;
  styleSources: Map<string, any>;
  
  // Computed indexes (like nanostores computed)
  stylesIndex: Map<string, any[]>;
  
  updateInstance: (id: string, data: any) => void;
  updateStyles: (instanceId: string, styles: any) => void;
  recomputeIndexes: () => void;
}

export const useWebstudioStyleStore = create<WebstudioStyleState>()(subscribeWithSelector(
  (set, get) => ({
    instances: new Map(),
    props: new Map(),
    styles: new Map(),
    styleSources: new Map(),
    stylesIndex: new Map(),
    
    updateInstance: (id, data) => {
      set(state => {
        const newInstances = new Map(state.instances);
        newInstances.set(id, data);
        return { instances: newInstances };
      });
      get().recomputeIndexes();
    },
    
    updateStyles: (instanceId, styles) => {
      set(state => {
        const newStyles = new Map(state.styles);
        newStyles.set(instanceId, styles);
        return { styles: newStyles };
      });
      get().recomputeIndexes();
    },
    
    // Recompute indexes (like nanostores computed)
    recomputeIndexes: () => {
      const { instances, styles } = get();
      const stylesByInstanceId = new Map();
      
      instances.forEach((instance, instanceId) => {
        const instanceStyles = styles.get(instanceId) || [];
        stylesByInstanceId.set(instanceId, instanceStyles);
      });
      
      set({ stylesIndex: stylesByInstanceId });
    }
  })
));

// React hook for computed values (like nanostores)
export function useComputedStyles(instanceId: string) {
  return useWebstudioStyleStore(
    state => state.stylesIndex.get(instanceId) || []
  );
}

// Auto-recompute when dependencies change
export function useWebstudioAutoUpdate() {
  const recomputeIndexes = useWebstudioStyleStore(state => state.recomputeIndexes);
  
  // Subscribe to changes and recompute (like nanostores)
  useWebstudioStyleStore.subscribe(
    state => [state.instances, state.styles],
    () => recomputeIndexes()
  );
}
```

#### **Plasmic Studio**
MobX with sophisticated change tracking:

```typescript
// Observable model with change detection
export function makeObservableModel(inst: ObjInst) {
  return mobx.observable(inst, undefined, {
    deep: false,
    proxy: false
  });
}

mobx.observe(site, (change) => {
  recordChange(change);
  triggerSave();
});
```

**Next.js Implementation**:
```typescript
// stores/plasmicProjectStore.ts - MobX approach adapted for Zustand
import { create } from 'zustand';
import { subscribeWithSelector } from 'zustand/middleware';
import { immer } from 'zustand/middleware/immer';

interface ChangeRecord {
  type: 'create' | 'update' | 'delete';
  path: string;
  oldValue?: any;
  newValue?: any;
  timestamp: number;
}

interface PlasmicProjectState {
  projectData: any;
  changeHistory: ChangeRecord[];
  undoStack: any[];
  redoStack: any[];
  
  updateComponent: (id: string, path: string, value: any) => void;
  recordChange: (change: ChangeRecord) => void;
  undo: () => void;
  redo: () => void;
  createSnapshot: () => any;
  restoreSnapshot: (snapshot: any) => void;
}

export const usePlasmicProjectStore = create<PlasmicProjectState>()(subscribeWithSelector(immer(
  (set, get) => ({
    projectData: null,
    changeHistory: [],
    undoStack: [],
    redoStack: [],
    
    updateComponent: (id, path, value) => set((state) => {
      const oldValue = getValueAtPath(state.projectData, `components.${id}.${path}`);
      
      // Record change (like MobX observe)
      const change: ChangeRecord = {
        type: 'update',
        path: `components.${id}.${path}`,
        oldValue,
        newValue: value,
        timestamp: Date.now()
      };
      
      // Update the data
      setValueAtPath(state.projectData, `components.${id}.${path}`, value);
      
      // Record for undo/redo
      state.undoStack.push(get().createSnapshot());
      state.redoStack = []; // Clear redo stack
      state.changeHistory.push(change);
    }),
    
    recordChange: (change) => set((state) => {
      state.changeHistory.push(change);
    }),
    
    undo: () => set((state) => {
      if (state.undoStack.length === 0) return;
      
      const currentSnapshot = get().createSnapshot();
      state.redoStack.push(currentSnapshot);
      
      const previousSnapshot = state.undoStack.pop();
      if (previousSnapshot) {
        state.projectData = previousSnapshot;
      }
    }),
    
    redo: () => set((state) => {
      if (state.redoStack.length === 0) return;
      
      const currentSnapshot = get().createSnapshot();
      state.undoStack.push(currentSnapshot);
      
      const nextSnapshot = state.redoStack.pop();
      if (nextSnapshot) {
        state.projectData = nextSnapshot;
      }
    }),
    
    createSnapshot: () => {
      return JSON.parse(JSON.stringify(get().projectData));
    },
    
    restoreSnapshot: (snapshot) => set((state) => {
      state.projectData = snapshot;
    })
  })
)));

// Auto-save with change detection (like Plasmic)
export function usePlasmicAutoSave() {
  const changeHistory = usePlasmicProjectStore(state => state.changeHistory);
  
  useEffect(() => {
    if (changeHistory.length === 0) return;
    
    const timeoutId = setTimeout(async () => {
      const projectData = usePlasmicProjectStore.getState().projectData;
      await fetch('/api/projects/save-bundle', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ 
          bundle: projectData,
          changes: changeHistory.slice(-10) // Last 10 changes
        })
      });
    }, 2000);
    
    return () => clearTimeout(timeoutId);
  }, [changeHistory.length]);
}

// Utility functions
function getValueAtPath(obj: any, path: string) {
  return path.split('.').reduce((current, key) => current?.[key], obj);
}

function setValueAtPath(obj: any, path: string, value: any) {
  const keys = path.split('.');
  const lastKey = keys.pop()!;
  const target = keys.reduce((current, key) => {
    if (!current[key]) current[key] = {};
    return current[key];
  }, obj);
  target[lastKey] = value;
}
```

### 3. Export System Implementation

#### **Frappe Builder**
Basic JSON and HTML export:

```python
# Simple template generation
def get_page_html(page_name):
    page = frappe.get_doc("Builder Page", page_name)
    blocks = json.loads(page.blocks or "[]")
    return render_template("builder_page.html", {"blocks": blocks})
```

**Next.js Implementation**:
```typescript
// pages/api/export/simple.ts - Frappe-style simple export
import { NextApiRequest, NextApiResponse } from 'next';
import { prisma } from '../../../lib/prisma';

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { projectId, format } = req.query;
  
  const project = await prisma.project.findUnique({
    where: { id: String(projectId) }
  });
  
  if (!project) {
    return res.status(404).json({ error: 'Project not found' });
  }
  
  const components = project.liveData?.components || [];
  
  if (format === 'html') {
    // Generate simple HTML like Frappe
    const html = generateSimpleHTML(components);
    res.setHeader('Content-Type', 'text/html');
    res.send(html);
  } else {
    // JSON export
    res.json({
      project: project.name,
      components,
      exportedAt: new Date().toISOString()
    });
  }
}

function generateSimpleHTML(components: any[]): string {
  const componentHTML = components.map(component => {
    const styles = Object.entries(component.styles || {})
      .map(([key, value]) => `${kebabCase(key)}: ${value}`)
      .join('; ');
    
    return `
      <div class="component-${component.type}" style="${styles}">
        ${component.props.text || component.props.content || ''}
        ${component.children ? component.children.map(child => generateSimpleHTML([child])).join('') : ''}
      </div>
    `;
  }).join('');
  
  return `
    <!DOCTYPE html>
    <html>
    <head>
      <title>Exported Project</title>
      <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        .component-container { border: 1px solid #ddd; padding: 10px; margin: 10px 0; }
        .component-text { line-height: 1.6; }
        .component-button { 
          background: #007bff; 
          color: white; 
          padding: 10px 20px; 
          border: none; 
          border-radius: 4px; 
          cursor: pointer;
        }
      </style>
    </head>
    <body>
      ${componentHTML}
    </body>
    </html>
  `;
}

function kebabCase(str: string): string {
  return str.replace(/([a-z])([A-Z])/g, '$1-$2').toLowerCase();
}
```

#### **Webstudio**
Static site generation with build system:

```typescript
// Build generation for deployment
export const buildProject = async (projectData) => {
  const pages = generatePages(projectData.instances);
  const styles = generateCSS(projectData.styles);
  const assets = processAssets(projectData.assets);
  
  return {
    pages,
    styles,
    assets,
    manifest: createManifest(projectData)
  };
};
```

**Next.js Implementation**:
```typescript
// pages/api/export/build.ts - Webstudio-style build system
import { NextApiRequest, NextApiResponse } from 'next';
import JSZip from 'jszip';
import { generatePages, generateCSS, processAssets } from '../../../lib/webstudio-codegen';

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { projectId } = req.query;
  
  const project = await prisma.project.findUnique({
    where: { id: String(projectId) },
    include: { assets: true }
  });
  
  if (!project) {
    return res.status(404).json({ error: 'Project not found' });
  }
  
  const zip = new JSZip();
  const projectData = project.liveData;
  
  // Generate pages (like Webstudio)
  const pages = await generatePages(projectData.instances);
  pages.forEach(page => {
    zip.file(`pages/${page.name}.tsx`, page.code);
  });
  
  // Generate global CSS
  const globalCSS = await generateCSS(projectData.styles);
  zip.file('styles/globals.css', globalCSS);
  
  // Process and include assets
  const assets = await processAssets(project.assets);
  assets.forEach(asset => {
    zip.file(`public/${asset.filename}`, asset.buffer);
  });
  
  // Generate Next.js config
  zip.file('next.config.js', generateNextConfig());
  zip.file('package.json', JSON.stringify({
    name: project.name,
    version: '1.0.0',
    scripts: {
      dev: 'next dev',
      build: 'next build',
      start: 'next start'
    },
    dependencies: {
      next: '^14.0.0',
      react: '^18.0.0',
      'react-dom': '^18.0.0'
    }
  }, null, 2));
  
  // Create build manifest (like Webstudio)
  const manifest = {
    version: '1.0',
    buildId: Date.now(),
    pages: pages.map(p => p.name),
    assets: assets.map(a => a.filename),
    generatedAt: new Date().toISOString()
  };
  zip.file('build-manifest.json', JSON.stringify(manifest, null, 2));
  
  const zipBuffer = await zip.generateAsync({ type: 'nodebuffer' });
  
  res.setHeader('Content-Type', 'application/zip');
  res.setHeader('Content-Disposition', `attachment; filename="${project.name}-build.zip"`);
  res.send(zipBuffer);
}

// lib/webstudio-codegen.ts
export async function generatePages(instances: any[]) {
  return instances.filter(i => i.type === 'page').map(page => ({
    name: page.name || 'index',
    code: `
import React from 'react';
import { ComponentRenderer } from '../components/ComponentRenderer';

const ${page.name || 'Index'}Page = () => {
  return (
    <div className="page">
      {${JSON.stringify(page.children)}.map(component => (
        <ComponentRenderer key={component.id} component={component} />
      ))}
    </div>
  );
};

export default ${page.name || 'Index'}Page;
    `
  }));
}

export async function generateCSS(styles: any[]): Promise<string> {
  const cssRules = styles.map(style => {
    const selector = `.${style.className}`;
    const properties = Object.entries(style.properties)
      .map(([key, value]) => `  ${kebabCase(key)}: ${value};`)
      .join('\n');
    
    return `${selector} {\n${properties}\n}`;
  }).join('\n\n');
  
  return `
/* Generated CSS */
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

${cssRules}
  `;
}

function generateNextConfig(): string {
  return `
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  images: {
    domains: ['localhost'],
  },
}

module.exports = nextConfig
  `;
}
```

#### **Plasmic Studio**
Multiple export formats with codegen:

```typescript
// React component generation
export function generateReactComponent(bundle: Bundle) {
  const components = bundle.map.filter(isComponent);
  return components.map(component => {
    const code = `export function ${component.name}(props) {
      return ${generateJSX(component)};
    }`;
    return { name: component.name, code };
  });
}
```

**Next.js Implementation**:
```typescript
// pages/api/export/components.ts - Plasmic-style component export
import { NextApiRequest, NextApiResponse } from 'next';
import JSZip from 'jszip';
import { generateReactComponents, generateBundle } from '../../../lib/plasmic-codegen';

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { projectId, format } = req.query;
  
  const project = await prisma.project.findUnique({
    where: { id: String(projectId) }
  });
  
  if (!project) {
    return res.status(404).json({ error: 'Project not found' });
  }
  
  switch (format) {
    case 'react':
      await exportReactComponents(res, project);
      break;
    case 'bundle':
      await exportBundle(res, project);
      break;
    case 'headless':
      await exportHeadlessAPI(res, project);
      break;
    default:
      res.status(400).json({ error: 'Unsupported format' });
  }
}

async function exportReactComponents(res: NextApiResponse, project: any) {
  const zip = new JSZip();
  const components = await generateReactComponents(project.liveData);
  
  // Generate individual component files
  components.forEach(component => {
    zip.file(`src/components/${component.name}.tsx`, component.code);
    zip.file(`src/components/${component.name}.module.css`, component.styles);
  });
  
  // Generate index file
  const indexCode = `
${components.map(c => `export { ${c.name} } from './${c.name}';`).join('\n')}
  `;
  zip.file('src/components/index.ts', indexCode);
  
  // Generate TypeScript definitions
  const typesCode = components.map(c => `
export interface ${c.name}Props {
  ${c.props.map(p => `${p.name}${p.optional ? '?' : ''}: ${p.type};`).join('\n  ')}
  className?: string;
  children?: React.ReactNode;
}
  `).join('\n');
  zip.file('src/types/components.ts', typesCode);
  
  const zipBuffer = await zip.generateAsync({ type: 'nodebuffer' });
  
  res.setHeader('Content-Type', 'application/zip');
  res.setHeader('Content-Disposition', `attachment; filename="${project.name}-components.zip"`);
  res.send(zipBuffer);
}

async function exportBundle(res: NextApiResponse, project: any) {
  const bundle = await generateBundle(project.liveData);
  
  res.json({
    version: '1.0',
    projectId: project.id,
    bundle,
    metadata: {
      exportedAt: new Date().toISOString(),
      componentCount: bundle.components.length,
      dependencies: bundle.dependencies
    }
  });
}

async function exportHeadlessAPI(res: NextApiResponse, project: any) {
  // Plasmic-style headless API response
  const bundle = await generateBundle(project.liveData);
  
  res.json({
    entryCompMeta: {
      id: project.id,
      name: project.name,
      displayName: project.name,
      isPage: true
    },
    bundle,
    remoteFontUrls: extractFontUrls(bundle),
    external: extractExternalDependencies(bundle)
  });
}

// lib/plasmic-codegen.ts
export async function generateReactComponents(projectData: any) {
  const components = projectData.components || [];
  
  return components.map(component => ({
    name: component.name || `Component${component.id}`,
    code: `
import React from 'react';
import classNames from 'classnames';
import styles from './${component.name}.module.css';

export interface ${component.name}Props {
  ${Object.keys(component.props || {}).map(key => 
    `${key}?: any;`
  ).join('\n  ')}
  className?: string;
  children?: React.ReactNode;
  variants?: {
    ${component.variants?.map(v => `${v.name}?: boolean;`).join('\n    ') || ''}
  };
}

export function ${component.name}({
  ${Object.keys(component.props || {}).join(', ')},
  className,
  children,
  variants = {},
  ...restProps
}: ${component.name}Props) {
  return (
    <${component.element || 'div'}
      className={classNames(
        styles.root,
        ${component.variants?.map(v => 
          `variants.${v.name} && styles.${v.className}`
        ).join(',\n        ') || ''}
        className
      )}
      {...restProps}
    >
      {children}
      ${generateChildrenJSX(component.children)}
    </${component.element || 'div'}>
  );
}
    `,
    styles: generateComponentCSS(component),
    props: extractPropsFromComponent(component)
  }));
}

function generateChildrenJSX(children: any[]): string {
  if (!children || children.length === 0) return '';
  
  return children.map(child => {
    if (child.type === 'text') {
      return child.content;
    }
    return `<${child.name} {...${JSON.stringify(child.props)}} />`;
  }).join('\n      ');
}

function generateComponentCSS(component: any): string {
  const styles = component.styles || {};
  const variants = component.variants || [];
  
  return `
.root {
  ${Object.entries(styles).map(([key, value]) => 
    `${kebabCase(key)}: ${value};`
  ).join('\n  ')}
}

${variants.map(variant => `
.${variant.className} {
  ${Object.entries(variant.styles || {}).map(([key, value]) => 
    `${kebabCase(key)}: ${value};`
  ).join('\n  ')}
}`).join('')}
  `;
}
```

## Implementation Decision Analysis

### 1. Component Structure Pros/Cons

#### **Hierarchical Tree (Recommended)**
```typescript
interface ComponentTree {
  root: ComponentData;
  children: ComponentData[];
}
```
**Pros:**
- Natural DOM representation
- Easy drag-and-drop operations
- Familiar to developers

**Cons:**  
- Deep nesting can be complex
- Circular reference issues

#### **Flat Structure with References**
```typescript
interface FlatStructure {
  components: Record<string, ComponentData>;
  tree: { id: string; children: string[] }[];
}
```
**Pros:**
- No circular references
- Easy to update individual components
- Better for large projects

**Cons:**
- Less intuitive
- Requires reference resolution

**Winner:** Hierarchical for simplicity, flat for scale

### 2. Canvas Setup Analysis

#### **iframe-based (Plasmic approach)**
```typescript
const CanvasIframe = () => {
  const iframeRef = useRef<HTMLIFrameElement>(null);
  
  useEffect(() => {
    const iframe = iframeRef.current;
    const doc = iframe?.contentDocument;
    
    if (doc) {
      // Inject styles and components
      doc.head.innerHTML = generateStyles();
      doc.body.innerHTML = generateHTML(components);
    }
  }, [components]);
  
  return <iframe ref={iframeRef} className="canvas" />;
};
```

**Pros:**
- Perfect style isolation
- Accurate preview rendering
- No CSS conflicts

**Cons:**
- Complex drag-and-drop (cross-frame)
- Event handling complications
- Performance overhead

#### **Direct DOM (Frappe/Webstudio approach)**
```typescript
const DirectCanvas = () => {
  return (
    <div className="canvas" style={{ isolation: 'isolate' }}>
      {components.map(renderComponent)}
    </div>
  );
};
```

**Pros:**
- Simple event handling
- Native drag-and-drop
- Better performance

**Cons:**
- CSS conflicts possible
- Preview accuracy issues

**Winner:** Direct DOM for development speed, iframe for accuracy

### 3. Database Schema Decision

#### **Simple JSON (Frappe approach)**
```typescript
// Single JSON column
model Project {
  data Json // Everything in one blob
}
```

**Pros:**
- Schema flexibility
- Fast reads/writes
- Simple to implement

**Cons:**
- No relational queries
- Versioning difficulties
- Limited indexing

#### **Normalized Relational (Webstudio)**
```typescript
// Separate tables for everything
model Component { }
model Style { }
model Props { }
```

**Pros:**
- Proper normalization
- Complex queries possible
- Data integrity

**Cons:**
- Many JOINs required
- Complex migrations
- Slower for simple operations

#### **Hybrid Bundle (Plasmic + improvements)**
```typescript
// JSON for component data, relational for metadata
model Project {
  data Json // Component tree
  // Separate tables for users, versions, etc.
}
```

**Pros:**
- Best of both worlds
- Good performance
- Reasonable complexity

**Cons:**
- Still some duplication
- Requires careful design

**Winner:** Hybrid approach (recommended schema above)

## Core Implementation Patterns

### 1. Smart Drag & Drop System

```typescript
// hooks/useDragDrop.ts
import { useCallback, useRef, useState } from 'react';

interface DragState {
  draggedId: string | null;
  dragPreview: { x: number; y: number } | null;
  dropTarget: DropTarget | null;
}

interface DropTarget {
  id: string;
  position: 'before' | 'after' | 'inside';
  rect: DOMRect;
  containerType: 'flex' | 'grid' | 'absolute';
}

export function useDragDrop() {
  const [dragState, setDragState] = useState<DragState>({
    draggedId: null,
    dragPreview: null,
    dropTarget: null,
  });

  // Webstudio's geometric calculation approach
  const calculateDropTarget = useCallback((event: DragEvent): DropTarget | null => {
    const elements = document.elementsFromPoint(event.clientX, event.clientY);
    
    for (const element of elements) {
      const droppable = element.closest('[data-droppable="true"]');
      if (!droppable) continue;
      
      const rect = droppable.getBoundingClientRect();
      const containerType = getContainerType(droppable as HTMLElement);
      const position = calculatePosition(droppable as HTMLElement, event, containerType);
      
      return {
        id: droppable.id,
        position,
        rect,
        containerType,
      };
    }
    
    return null;
  }, []);

  const handleDragStart = useCallback((id: string, event: DragEvent) => {
    setDragState({
      draggedId: id,
      dragPreview: { x: event.clientX, y: event.clientY },
      dropTarget: null,
    });
    
    // Create custom drag image (Plasmic approach)
    const dragImage = createDragPreview(id);
    event.dataTransfer?.setDragImage(dragImage, 0, 0);
  }, []);

  const handleDragMove = useCallback((event: DragEvent) => {
    if (!dragState.draggedId) return;
    
    const dropTarget = calculateDropTarget(event);
    
    setDragState(prev => ({
      ...prev,
      dragPreview: { x: event.clientX, y: event.clientY },
      dropTarget,
    }));
  }, [dragState.draggedId, calculateDropTarget]);

  const handleDrop = useCallback((event: DragEvent) => {
    const { draggedId, dropTarget } = dragState;
    if (!draggedId || !dropTarget) return;
    
    // Perform the actual move operation
    moveComponent(draggedId, dropTarget);
    
    setDragState({
      draggedId: null,
      dragPreview: null,
      dropTarget: null,
    });
  }, [dragState]);

  return {
    dragState,
    handlers: {
      onDragStart: handleDragStart,
      onDragOver: handleDragMove,
      onDrop: handleDrop,
    },
  };
}

// Smart container detection (from Webstudio)
function getContainerType(element: HTMLElement): 'flex' | 'grid' | 'absolute' {
  const style = getComputedStyle(element);
  
  if (style.display === 'grid') return 'grid';
  if (style.display === 'flex') return 'flex';
  if (style.position === 'absolute' || style.position === 'relative') return 'absolute';
  
  return 'flex'; // default
}

// Position calculation (Webstudio's algorithm simplified)
function calculatePosition(
  container: HTMLElement, 
  event: DragEvent, 
  containerType: 'flex' | 'grid' | 'absolute'
): 'before' | 'after' | 'inside' {
  const children = Array.from(container.children) as HTMLElement[];
  
  if (children.length === 0) return 'inside';
  
  if (containerType === 'flex') {
    const style = getComputedStyle(container);
    const isColumn = style.flexDirection.includes('column');
    
    for (let i = 0; i < children.length; i++) {
      const child = children[i];
      const rect = child.getBoundingClientRect();
      
      const threshold = isColumn 
        ? rect.top + rect.height / 2
        : rect.left + rect.width / 2;
      
      const mousePos = isColumn ? event.clientY : event.clientX;
      
      if (mousePos < threshold) {
        return 'before';
      }
    }
    
    return 'after';
  }
  
  if (containerType === 'grid') {
    // Simplified grid logic - find empty cell
    return 'inside';
  }
  
  // Absolute positioning - anywhere inside
  return 'inside';
}

// Create drag preview (Plasmic approach)
function createDragPreview(componentId: string): HTMLElement {
  const element = document.querySelector(`[data-component-id="${componentId}"]`);
  if (!element) return document.createElement('div');
  
  const preview = element.cloneNode(true) as HTMLElement;
  preview.style.opacity = '0.8';
  preview.style.transform = 'rotate(5deg)';
  preview.style.pointerEvents = 'none';
  
  // Add to body temporarily
  document.body.appendChild(preview);
  
  return preview;
}
```

### 2. Visual Feedback System

```typescript
// components/DragFeedback.tsx
import { useDragDrop } from '../hooks/useDragDrop';

export function DragFeedback() {
  const { dragState } = useDragDrop();
  
  if (!dragState.dropTarget) return null;
  
  return (
    <>
      <InsertionIndicator target={dragState.dropTarget} />
      <ContainerHighlight target={dragState.dropTarget} />
      {dragState.dragPreview && (
        <DragPreview position={dragState.dragPreview} />
      )}
    </>
  );
}

// Insertion line (from Webstudio)
function InsertionIndicator({ target }: { target: DropTarget }) {
  const style = useMemo(() => {
    const { rect, position, containerType } = target;
    
    if (position === 'inside') {
      return {
        position: 'fixed' as const,
        left: rect.left - 2,
        top: rect.top - 2,
        width: rect.width + 4,
        height: rect.height + 4,
        border: '2px solid #007bff',
        borderRadius: '4px',
        backgroundColor: 'rgba(0, 123, 255, 0.1)',
        pointerEvents: 'none' as const,
        zIndex: 9999,
      };
    }
    
    if (containerType === 'flex') {
      const isVertical = position === 'before' || position === 'after';
      
      return {
        position: 'fixed' as const,
        left: isVertical ? rect.left : (position === 'before' ? rect.left - 2 : rect.right),
        top: isVertical ? (position === 'before' ? rect.top - 2 : rect.bottom) : rect.top,
        width: isVertical ? rect.width : 4,
        height: isVertical ? 4 : rect.height,
        backgroundColor: '#007bff',
        borderRadius: '2px',
        pointerEvents: 'none' as const,
        zIndex: 9999,
      };
    }
    
    return {};
  }, [target]);
  
  return <div style={style} />;
}

// Container highlight (from Plasmic)
function ContainerHighlight({ target }: { target: DropTarget }) {
  const iconStyle = {
    position: 'fixed' as const,
    left: target.rect.right - 30,
    top: target.rect.top + 5,
    zIndex: 10000,
    backgroundColor: '#007bff',
    color: 'white',
    padding: '4px 8px',
    borderRadius: '4px',
    fontSize: '12px',
    pointerEvents: 'none' as const,
  };
  
  const getIcon = () => {
    switch (target.containerType) {
      case 'flex': return '↔️';
      case 'grid': return '⊞';
      case 'absolute': return '📍';
      default: return '📦';
    }
  };
  
  return (
    <div style={iconStyle}>
      {getIcon()} {target.containerType}
    </div>
  );
}
```

### 3. State Management with Optimistic Updates

```typescript
// stores/projectStore.ts
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface ProjectState {
  project: ProjectData | null;
  isDirty: boolean;
  isSaving: boolean;
  lastSaved: Date | null;
  
  // Actions
  updateComponent: (id: string, updates: Partial<ComponentData>) => void;
  moveComponent: (draggedId: string, target: DropTarget) => void;
  addComponent: (component: ComponentData, target?: DropTarget) => void;
  deleteComponent: (id: string) => void;
  
  // Persistence
  saveProject: () => Promise<void>;
  loadProject: (id: string) => Promise<void>;
  publishProject: () => Promise<void>;
}

export const useProjectStore = create<ProjectState>()(
  immer((set, get) => ({
    project: null,
    isDirty: false,
    isSaving: false,
    lastSaved: null,
    
    updateComponent: (id, updates) => set((state) => {
      const component = findComponentById(state.project?.components || [], id);
      if (component) {
        Object.assign(component, updates);
        state.isDirty = true;
      }
    }),
    
    moveComponent: (draggedId, target) => set((state) => {
      if (!state.project) return;
      
      // Remove from current position
      const component = removeComponentById(state.project.components, draggedId);
      if (!component) return;
      
      // Insert at new position
      insertComponentAtTarget(state.project.components, component, target);
      state.isDirty = true;
    }),
    
    addComponent: (component, target) => set((state) => {
      if (!state.project) return;
      
      if (target) {
        insertComponentAtTarget(state.project.components, component, target);
      } else {
        state.project.components.push(component);
      }
      state.isDirty = true;
    }),
    
    // Auto-save implementation (from Frappe)
    saveProject: async () => {
      const state = get();
      if (!state.project || !state.isDirty) return;
      
      set((draft) => { draft.isSaving = true; });
      
      try {
        await fetch(`/api/projects/${state.project.id}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ 
            draftData: state.project,
            version: Date.now() // Simple versioning
          }),
        });
        
        set((draft) => {
          draft.isDirty = false;
          draft.isSaving = false;
          draft.lastSaved = new Date();
        });
      } catch (error) {
        set((draft) => { draft.isSaving = false; });
        console.error('Save failed:', error);
      }
    },
    
    publishProject: async () => {
      const state = get();
      if (!state.project) return;
      
      // Save first
      await state.saveProject();
      
      // Then publish (move draft to live)
      await fetch(`/api/projects/${state.project.id}/publish`, {
        method: 'POST',
      });
    },
  }))
);

// Auto-save hook (debounced like all three systems)
export function useAutoSave() {
  const { isDirty, saveProject } = useProjectStore();
  
  useEffect(() => {
    if (!isDirty) return;
    
    const timeoutId = setTimeout(() => {
      saveProject();
    }, 2000); // 2 second debounce
    
    return () => clearTimeout(timeoutId);
  }, [isDirty, saveProject]);
}

// Utility functions
function findComponentById(components: ComponentData[], id: string): ComponentData | null {
  for (const component of components) {
    if (component.id === id) return component;
    const found = findComponentById(component.children, id);
    if (found) return found;
  }
  return null;
}

function removeComponentById(components: ComponentData[], id: string): ComponentData | null {
  for (let i = 0; i < components.length; i++) {
    if (components[i].id === id) {
      return components.splice(i, 1)[0];
    }
    const found = removeComponentById(components[i].children, id);
    if (found) return found;
  }
  return null;
}

function insertComponentAtTarget(
  components: ComponentData[], 
  component: ComponentData, 
  target: DropTarget
) {
  // Find target component
  const targetComponent = findComponentById(components, target.id);
  if (!targetComponent) return;
  
  switch (target.position) {
    case 'inside':
      targetComponent.children.push(component);
      break;
    case 'before':
      // Insert before target in parent
      insertBeforeInParent(components, target.id, component);
      break;
    case 'after':
      // Insert after target in parent
      insertAfterInParent(components, target.id, component);
      break;
  }
}
```

### 4. API Routes for Persistence

```typescript
// pages/api/projects/[id].ts
import { NextApiRequest, NextApiResponse } from 'next';
import { prisma } from '../../../lib/prisma';
import { ProjectData } from '../../../types/project';

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { id } = req.query;
  
  if (req.method === 'GET') {
    // Load project
    const project = await prisma.project.findUnique({
      where: { id: String(id) },
      include: { versions: { orderBy: { createdAt: 'desc' }, take: 5 } }
    });
    
    if (!project) {
      return res.status(404).json({ error: 'Project not found' });
    }
    
    res.json(project);
  }
  
  if (req.method === 'POST') {
    // Save project (draft)
    const { draftData, version } = req.body;
    
    try {
      // Validate data structure
      const validatedData = validateProjectData(draftData);
      
      // Create version snapshot (Plasmic approach)
      const currentProject = await prisma.project.findUnique({
        where: { id: String(id) }
      });
      
      if (currentProject?.draftData) {
        // Create version entry
        await prisma.projectVersion.create({
          data: {
            projectId: String(id),
            version: version || Date.now(),
            data: currentProject.draftData,
            message: `Auto-save ${new Date().toISOString()}`,
          }
        });
      }
      
      // Update current draft
      const updatedProject = await prisma.project.update({
        where: { id: String(id) },
        data: {
          draftData: validatedData,
          updatedAt: new Date(),
        }
      });
      
      res.json({ success: true, project: updatedProject });
    } catch (error) {
      console.error('Save error:', error);
      res.status(400).json({ error: 'Invalid project data' });
    }
  }
}

// pages/api/projects/[id]/publish.ts
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { id } = req.query;
  
  if (req.method === 'POST') {
    try {
      const project = await prisma.project.findUnique({
        where: { id: String(id) }
      });
      
      if (!project) {
        return res.status(404).json({ error: 'Project not found' });
      }
      
      // Move draft to live (Frappe approach)
      await prisma.project.update({
        where: { id: String(id) },
        data: {
          liveData: project.draftData,
          published: true,
          publishedAt: new Date(),
        }
      });
      
      res.json({ success: true });
    } catch (error) {
      res.status(500).json({ error: 'Publish failed' });
    }
  }
}

function validateProjectData(data: any): ProjectData {
  // Add your validation logic here
  if (!data.components || !Array.isArray(data.components)) {
    throw new Error('Invalid components data');
  }
  
  return data as ProjectData;
}
```

### 5. Performance Optimizations

```typescript
// components/VirtualizedCanvas.tsx
import { FixedSizeList as List } from 'react-window';
import { useMemo } from 'react';

interface VirtualizedCanvasProps {
  components: ComponentData[];
  onComponentUpdate: (id: string, updates: Partial<ComponentData>) => void;
}

export function VirtualizedCanvas({ components, onComponentUpdate }: VirtualizedCanvasProps) {
  // Only virtualize if many components (performance threshold)
  const shouldVirtualize = components.length > 50;
  
  const itemHeight = 200; // Average component height
  const containerHeight = 800; // Canvas height
  
  const ComponentItem = useMemo(() => ({ index, style }: any) => {
    const component = components[index];
    
    return (
      <div style={style}>
        <ComponentRenderer 
          component={component}
          onUpdate={(updates) => onComponentUpdate(component.id, updates)}
        />
      </div>
    );
  }, [components, onComponentUpdate]);
  
  if (shouldVirtualize) {
    return (
      <List
        height={containerHeight}
        itemCount={components.length}
        itemSize={itemHeight}
        itemData={components}
      >
        {ComponentItem}
      </List>
    );
  }
  
  // Regular rendering for smaller lists
  return (
    <div className="canvas">
      {components.map(component => (
        <ComponentRenderer
          key={component.id}
          component={component}
          onUpdate={(updates) => onComponentUpdate(component.id, updates)}
        />
      ))}
    </div>
  );
}

// Debounced component updates (all three systems use this)
import { useMemo } from 'react';
import { debounce } from 'lodash';

export function useDebounceUpdate(callback: Function, delay: number = 300) {
  return useMemo(
    () => debounce(callback, delay),
    [callback, delay]
  );
}

// Usage in component
function ComponentEditor({ component, onUpdate }: ComponentEditorProps) {
  const debouncedUpdate = useDebounceUpdate(onUpdate, 300);
  
  const handleStyleChange = (property: string, value: any) => {
    debouncedUpdate({
      styles: {
        ...component.styles,
        [property]: value,
      }
    });
  };
  
  return (
    <div>
      <input 
        onChange={(e) => handleStyleChange('backgroundColor', e.target.value)}
        defaultValue={component.styles.backgroundColor}
      />
    </div>
  );
}
```

### 6. Export System

```typescript
// pages/api/projects/[id]/export.ts
import JSZip from 'jszip';
import { generateReactComponent, generateCSS } from '../../../lib/codegen';

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { id } = req.query;
  const { format = 'react' } = req.body;
  
  const project = await prisma.project.findUnique({
    where: { id: String(id) }
  });
  
  if (!project?.liveData) {
    return res.status(404).json({ error: 'No published version found' });
  }
  
  const projectData = project.liveData as ProjectData;
  
  switch (format) {
    case 'react':
      await exportReactComponents(res, projectData, project.name);
      break;
    case 'html':
      await exportStaticHTML(res, projectData, project.name);
      break;
    case 'json':
      res.json({
        version: '1.0',
        project: projectData,
        exportedAt: new Date().toISOString(),
      });
      break;
    default:
      res.status(400).json({ error: 'Unsupported format' });
  }
}

async function exportReactComponents(
  res: NextApiResponse, 
  projectData: ProjectData, 
  projectName: string
) {
  const zip = new JSZip();
  
  // Generate components
  for (const component of projectData.components) {
    const code = generateReactComponent(component);
    const styles = generateCSS(component);
    
    zip.file(`src/components/${component.type}/${component.id}.tsx`, code);
    zip.file(`src/components/${component.type}/${component.id}.module.css`, styles);
  }
  
  // Generate package.json
  zip.file('package.json', JSON.stringify({
    name: projectName.toLowerCase().replace(/\s+/g, '-'),
    version: '1.0.0',
    dependencies: {
      'react': '^18.0.0',
      'react-dom': '^18.0.0',
      'next': '^14.0.0',
    },
  }, null, 2));
  
  // Generate Next.js app structure
  zip.file('pages/_app.tsx', generateAppFile());
  zip.file('pages/index.tsx', generateIndexFile(projectData));
  
  const zipBuffer = await zip.generateAsync({ type: 'nodebuffer' });
  
  res.setHeader('Content-Type', 'application/zip');
  res.setHeader('Content-Disposition', `attachment; filename="${projectName}.zip"`);
  res.send(zipBuffer);
}

// lib/codegen.ts - Code generation utilities
export function generateReactComponent(component: ComponentData): string {
  const { type, props, styles, children } = component;
  
  return `
import React from 'react';
import styles from './${component.id}.module.css';

export interface ${capitalize(type)}Props {
  className?: string;
  children?: React.ReactNode;
  ${Object.keys(props).map(key => `${key}?: any;`).join('\n  ')}
}

export function ${capitalize(type)}Component(props: ${capitalize(type)}Props) {
  const { className, children, ${Object.keys(props).join(', ')}, ...rest } = props;
  
  return (
    <${component.layout.display === 'flex' ? 'div' : 'div'}
      className={\`\${styles.root} \${className || ''}\`}
      {...rest}
    >
      ${children.length > 0 ? 
        children.map(child => `<${capitalize(child.type)}Component key="${child.id}" {...${JSON.stringify(child.props)}} />`)
        : '${children}'
      }
    </${component.layout.display === 'flex' ? 'div' : 'div'}>
  );
}`;
}

export function generateCSS(component: ComponentData): string {
  const { styles, layout } = component;
  
  return `
.root {
  display: ${layout.display};
  ${layout.flexDirection ? `flex-direction: ${layout.flexDirection};` : ''}
  ${layout.gridTemplate ? `grid-template: ${layout.gridTemplate};` : ''}
  ${Object.entries(styles).map(([key, value]) => 
    `${kebabCase(key)}: ${value};`
  ).join('\n  ')}
}

/* Responsive styles */
@media (max-width: 768px) {
  .root {
    ${component.responsive?.mobile ? 
      Object.entries(component.responsive.mobile.styles || {})
        .map(([key, value]) => `${kebabCase(key)}: ${value};`)
        .join('\n    ')
      : ''
    }
  }
}`;
}
```

## Comprehensive Analysis: Pros and Cons

### Component Structure Decision

#### **Hierarchical Tree (Recommended)**
```typescript
interface ComponentTree {
  root: ComponentData;
  children: ComponentData[];
}
```
**Pros:**
- Natural DOM representation
- Easy drag-and-drop operations
- Familiar to developers

**Cons:**  
- Deep nesting can be complex
- Circular reference issues

#### **Flat Structure with References**
```typescript
interface FlatStructure {
  components: Record<string, ComponentData>;
  tree: { id: string; children: string[] }[];
}
```
**Pros:**
- No circular references
- Easy to update individual components
- Better for large projects

**Cons:**
- Less intuitive
- Requires reference resolution

**Winner:** Hierarchical for simplicity, flat for scale

### Canvas Setup Analysis

#### **iframe-based (Plasmic approach)**
```typescript
const CanvasIframe = () => {
  const iframeRef = useRef<HTMLIFrameElement>(null);
  
  useEffect(() => {
    const iframe = iframeRef.current;
    const doc = iframe?.contentDocument;
    
    if (doc) {
      // Inject styles and components
      doc.head.innerHTML = generateStyles();
      doc.body.innerHTML = generateHTML(components);
    }
  }, [components]);
  
  return <iframe ref={iframeRef} className="canvas" />;
};
```

**Pros:**
- Perfect style isolation
- Accurate preview rendering
- No CSS conflicts

**Cons:**
- Complex drag-and-drop (cross-frame)
- Event handling complications
- Performance overhead

#### **Direct DOM (Frappe/Webstudio approach)**
```typescript
const DirectCanvas = () => {
  return (
    <div className="canvas" style={{ isolation: 'isolate' }}>
      {components.map(renderComponent)}
    </div>
  );
};
```

**Pros:**
- Simple event handling
- Native drag-and-drop
- Better performance

**Cons:**
- CSS conflicts possible
- Preview accuracy issues

**Winner:** Direct DOM for development speed, iframe for accuracy

### Database Schema Decision

#### **Simple JSON (Frappe approach)**
```typescript
// Single JSON column
model Project {
  data Json // Everything in one blob
}
```

**Pros:**
- Schema flexibility
- Fast reads/writes
- Simple to implement

**Cons:**
- No relational queries
- Versioning difficulties
- Limited indexing

#### **Normalized Relational (Webstudio)**
```typescript
// Separate tables for everything
model Component { }
model Style { }
model Props { }
```

**Pros:**
- Proper normalization
- Complex queries possible
- Data integrity

**Cons:**
- Many JOINs required
- Complex migrations
- Slower for simple operations

#### **Hybrid Bundle (Plasmic + improvements)**
```typescript
// JSON for component data, relational for metadata
model Project {
  data Json // Component tree
  // Separate tables for users, versions, etc.
}
```

**Pros:**
- Best of both worlds
- Good performance
- Reasonable complexity

**Cons:**
- Still some duplication
- Requires careful design

**Winner:** Hybrid approach (recommended schema above)

## Key Implementation Takeaways

### What Works Best from Each System:

1. **Webstudio's geometric algorithms** - Most sophisticated placement detection
2. **Frappe's simplicity** - Easy to understand and maintain  
3. **Plasmic's bundle versioning** - Good for collaborative editing

### Critical Performance Patterns:

- **Debounced saves** (2 second delay)
- **Virtualization** for 50+ components  
- **WeakMap caching** for DOM calculations
- **Optimistic updates** with rollback capability

### Database Strategy:

- **Hybrid approach**: JSON for component data, relational for metadata
- **Draft/publish pattern** for safe editing
- **Version snapshots** before major changes
- **Asset separation** for media files

This guide gives you the core patterns and actual implementation code from all three systems, optimized for Next.js deployment.

<function_calls>
<invoke name="TodoWrite">
<parameter name="todos">[{"content": "Create comprehensive implementation guide with database schema and implementation analysis", "status": "completed", "activeForm": "Created comprehensive implementation guide"}]