# Plasmic Drag-and-Drop & Data Persistence Technical Analysis

## Executive Summary

Plasmic Studio implements a sophisticated drag-and-drop visual builder system with comprehensive data persistence capabilities. The architecture combines real-time visual feedback, intelligent placement algorithms, and enterprise-grade data management.

### Key Capabilities
- **Advanced DnD Engine**: Canvas-based drag-and-drop with smart insertion detection
- **Real-time Persistence**: MobX-powered reactive state management with instant saves
- **Bundle System**: Hierarchical component and design system management
- **Cross-platform Export**: Multiple output formats including React codegen and JSON
- **Multiplayer Support**: Real-time collaborative editing with conflict resolution

### Technology Stack
- **Frontend**: React + TypeScript + MobX
- **Backend**: Node.js + TypeORM + PostgreSQL
- **Canvas**: iframe-based isolated rendering environment
- **DnD Library**: react-draggable with custom abstractions
- **Real-time**: WebSockets for multiplayer functionality

---

## 1. Drag & Drop Engine Analysis

### Core Components

#### 1.1 DragInsertManager (`/client/Dnd.tsx`)

The central drag-and-drop orchestrator that manages all insertion operations:

```typescript
interface InsertionSpec {
  type: "SiblingInsertion" | "FreeBoxInsertion" | "GridInsertion" | "ErrorInsertion";
  insertionBox?: InsertionBox;
  nodeBox?: NodeBox;
}

class InsertionBox {
  constructor(
    public readonly loc: "before" | "after" | Side,
    public readonly valNode: ValNode,
    public readonly dom: HTMLElement,
    public readonly box: Box,
    public readonly flowDir: Orientation
  ) {}
}
```

**Key Features:**
- Smart insertion detection based on layout type (flex, grid, free-form)
- Visual feedback with placement markers and container highlighting
- Error handling for invalid drop zones
- Support for different container layouts (horizontal/vertical stacks, grids)

#### 1.2 XDraggable Component (`/commons/components/XDraggable.tsx`)

Enhanced wrapper around react-draggable providing:

```typescript
export interface XDraggableData {
  initX: number;
  initY: number;
  started: boolean;
  aborted: boolean;
  deltaX: number;
  deltaY: number;
}

export type XDraggableEventHandler = (e: XDraggableEvent) => void;
```

**Enhanced Features:**
- Minimum pixel threshold before drag starts (prevents accidental drags)
- Keyboard escape to abort drag operations
- Batched React updates for performance
- Integrated with app-wide event system

#### 1.3 Visual Feedback System

The DnD system provides rich visual feedback through multiple marker components:

```typescript
// Drag ghost elements
function DndMarkers_(props: { viewCtx: ViewCtx }) {
  return (
    <>
      {props.viewCtx.focusedTpls().map((tpl, i) => (
        <div
          key={tpl?.uuid ?? i}
          className={"dnd__drag-ghost dnd__drag-ghost-" + i}
        />
      ))}
      <DndTentativeSlotDropMarker viewCtx={props.viewCtx} />
      <DndTentativeContainerMarker viewCtx={props.viewCtx} />
    </>
  );
}
```

**Visual Elements:**
- **Container Markers**: Show valid drop zones with type-specific icons
- **Insertion Strips**: Visual indicators showing exact placement location
- **Error States**: Red highlighting for invalid drop attempts
- **Layout-aware Icons**: Different icons for flex, grid, free-form containers

### Smart Placement Algorithms

#### 1.4 Layout Detection System

```typescript
function createContainerIcon(container: Selectable) {
  if (container instanceof ValTag) {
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
}
```

The system intelligently detects and handles different layout types:
- **Free Layout**: Absolute positioning with pixel-perfect placement
- **Flexbox**: Row/column flow with before/after insertion
- **Grid**: Cell-based placement with area detection
- **Content Layout**: Flow-based text and inline content

#### 1.5 Insertion Logic

```typescript
// Sibling insertion for flow layouts
class InsertionBox {
  constructor(
    public readonly loc: "before" | "after" | Side,
    public readonly valNode: ValNode,
    public readonly dom: HTMLElement,
    public readonly box: Box,
    public readonly flowDir: Orientation
  ) {}
}

// Free-form insertion for absolute layouts
interface FreeBoxInsertion {
  type: "FreeBoxInsertion";
  nodeBox: NodeBox;
  pt: Pt; // Exact pixel coordinates
}
```

---

## 2. Data Persistence & Export System

### Architecture Overview

Plasmic implements a sophisticated multi-layered data persistence system:

#### 2.1 Bundle System (`/server/db/bundle-migration-utils.ts`)

The core data structure for storing designs:

```typescript
interface Bundle {
  map: BundleDict; // Component and asset references  
  deps: PkgVersionId[]; // Dependency packages
  jsBundle?: string; // Pre-compiled JavaScript
  cssBundle?: string; // Pre-compiled CSS
}

interface BundleDict {
  [uuid: string]: ObjInst; // Serialized model objects
}
```

**Key Features:**
- **Hierarchical Storage**: Components, variants, and assets organized in bundles
- **Dependency Management**: Automatic resolution of component dependencies
- **Migration System**: Versioned bundle format with automatic upgrades
- **Backup System**: Automatic backups before major changes

#### 2.2 Database Schema

Plasmic uses TypeORM with PostgreSQL for persistence:

```typescript
// Core entities
@Entity()
export class Project {
  @Column() name: string;
  @Column({ type: 'jsonb' }) latestRevisionBundle: Bundle;
  @OneToMany(() => ProjectRevision) revisions: ProjectRevision[];
}

@Entity() 
export class ProjectRevision {
  @Column({ type: 'jsonb' }) data: Bundle;
  @Column() version: string;
  @ManyToOne(() => Project) project: Project;
}
```

**Storage Strategy:**
- **JSONB Storage**: Efficient JSON storage with indexing support
- **Revision History**: Complete version history with diff-based storage
- **Asset Management**: Separate S3 storage for images and media
- **Bundle Caching**: Pre-computed bundles for faster loading

### 2.3 Real-time Persistence (`/shared/core/observable-model.ts`)

MobX-powered reactive persistence with automatic change detection:

```typescript
export interface ChangeNode {
  readonly inst: ObjInst;
  readonly field: string;
}

interface ArraySpliceChange<T = any> {
  type: "array-splice";
  object: T[];
  index: number;
  added: T[];
  removed: T[];
}

// Auto-save implementation
const saveChanges = debounce((changes: ChangeNode[]) => {
  const bundle = bundler.bundle(site, projectDeps);
  api.saveProject(projectId, { data: bundle });
}, 2000);
```

**Persistence Features:**
- **Granular Change Tracking**: Field-level change detection
- **Optimistic Updates**: UI updates immediately, syncs in background
- **Conflict Resolution**: Merge algorithms for concurrent edits
- **Auto-save**: Debounced saves every 2 seconds

### 2.4 Export System

Multiple export formats supported:

#### React Codegen Export
```typescript
// Generated React component
export function Button(props: ButtonProps) {
  const { variant, children, className, ...restProps } = props;
  
  return (
    <div
      className={classNames(
        projectcss.Button,
        variant === "primary" && projectcss.Button__variant_primary,
        className
      )}
      {...restProps}
    >
      {children}
    </div>
  );
}
```

#### JSON Bundle Export
```typescript
interface ProjectExport {
  version: string;
  components: ComponentBundle[];
  globalVariants: VariantBundle[];
  tokens: TokenBundle[];
  assets: AssetBundle[];
}
```

#### Headless API Response
```typescript
interface PlasmicComponentData {
  entryCompMeta: ComponentMeta;
  bundle: Bundle;
  remoteFontUrls: string[];
  external: ExternalDependency[];
}
```

---

## 3. State Management Architecture

### 3.1 MobX Observable Model

Plasmic uses MobX for reactive state management with custom observable model implementation:

```typescript
// Core observable model base
interface ObjInst {
  __type: string;
  uuid: string;
  [field: string]: any;
}

// Making model objects observable
export function makeObservableModel(inst: ObjInst) {
  return mobx.observable(inst, undefined, {
    deep: false, // Manually control observation depth
    proxy: false // Use defineProperty for better performance
  });
}

// Change tracking
mobx.observe(site, (change) => {
  recordChange(change);
  triggerSave();
});
```

**State Architecture:**
- **Site**: Root model containing all components and pages
- **Component**: Individual reusable components with variants
- **TplNode**: Template nodes representing DOM structure
- **StyleRule**: CSS rules and responsive variants
- **ValNode**: Runtime values during canvas rendering

### 3.2 ViewCtx State Management

The ViewCtx manages canvas-specific state and interactions:

```typescript
export class ViewCtx {
  // Selection state
  @observable private _focusedTpls: TplNode[] = [];
  @observable private _selection: Selectable[] = [];
  
  // Drag and drop state
  @observable private _dragInsertManager: DragInsertManager | null = null;
  @observable private _tentativeInsertion: InsertionSpec | null = null;
  
  // Canvas state
  @observable private _hoverBoxTargets: Selectable[] = [];
  @observable private _highlightedAdoptees: Adoptee[] = [];
}
```

### 3.3 Undo/Redo System

Sophisticated undo/redo with state snapshots:

```typescript
interface UndoRecord {
  snapshot: Bundle;
  timestamp: number;
  description: string;
}

class UndoManager {
  @observable private undoStack: UndoRecord[] = [];
  @observable private redoStack: UndoRecord[] = [];
  
  recordChange(description: string) {
    const snapshot = bundler.bundle(site);
    this.undoStack.push({ snapshot, timestamp: Date.now(), description });
    this.redoStack.length = 0; // Clear redo stack
  }
  
  undo() {
    const record = this.undoStack.pop();
    if (record) {
      this.redoStack.push(this.createCurrentSnapshot());
      this.restoreSnapshot(record.snapshot);
    }
  }
}
```

---

## 4. Next.js Implementation Guide

Here's how to implement similar functionality using modern Next.js patterns:

### 4.1 Drag & Drop with Zustand

```typescript
// Store definition
interface DndStore {
  dragState: DragState | null;
  insertionHint: InsertionHint | null;
  isDragging: boolean;
  
  // Actions
  startDrag: (item: DraggableItem, event: DragEvent) => void;
  updateDrag: (event: DragEvent) => void;
  endDrag: (event: DragEvent) => void;
  setInsertionHint: (hint: InsertionHint | null) => void;
}

const useDndStore = create<DndStore>()((set, get) => ({
  dragState: null,
  insertionHint: null,
  isDragging: false,
  
  startDrag: (item, event) => {
    set({
      dragState: {
        item,
        startPos: { x: event.clientX, y: event.clientY },
        currentPos: { x: event.clientX, y: event.clientY },
      },
      isDragging: true,
    });
  },
  
  updateDrag: (event) => {
    const state = get().dragState;
    if (!state) return;
    
    set({
      dragState: {
        ...state,
        currentPos: { x: event.clientX, y: event.clientY },
      }
    });
    
    // Calculate insertion hint
    const hint = calculateInsertionHint(event);
    get().setInsertionHint(hint);
  },
  
  endDrag: (event) => {
    const { dragState, insertionHint } = get();
    if (!dragState || !insertionHint) return;
    
    // Perform the drop
    insertComponent(dragState.item, insertionHint);
    
    set({
      dragState: null,
      insertionHint: null,
      isDragging: false,
    });
  },
}));
```

### 4.2 Smart Insertion Detection

```typescript
interface InsertionHint {
  targetId: string;
  position: 'before' | 'after' | 'inside';
  rect: DOMRect;
  containerType: 'flex' | 'grid' | 'absolute';
}

function calculateInsertionHint(event: DragEvent): InsertionHint | null {
  const elements = document.elementsFromPoint(event.clientX, event.clientY);
  
  for (const element of elements) {
    const droppable = element.closest('[data-droppable]');
    if (!droppable) continue;
    
    const rect = droppable.getBoundingClientRect();
    const containerType = getContainerType(droppable);
    
    switch (containerType) {
      case 'flex':
        return calculateFlexInsertion(droppable, event, rect);
      case 'grid':
        return calculateGridInsertion(droppable, event, rect);
      case 'absolute':
        return calculateAbsoluteInsertion(droppable, event, rect);
    }
  }
  
  return null;
}

function calculateFlexInsertion(
  container: Element, 
  event: DragEvent, 
  rect: DOMRect
): InsertionHint {
  const style = getComputedStyle(container);
  const isColumn = style.flexDirection.includes('column');
  const children = Array.from(container.children);
  
  if (children.length === 0) {
    return {
      targetId: container.id,
      position: 'inside',
      rect,
      containerType: 'flex'
    };
  }
  
  for (let i = 0; i < children.length; i++) {
    const child = children[i];
    const childRect = child.getBoundingClientRect();
    
    const isBeforeChild = isColumn 
      ? event.clientY < childRect.top + childRect.height / 2
      : event.clientX < childRect.left + childRect.width / 2;
    
    if (isBeforeChild) {
      return {
        targetId: child.id,
        position: 'before',
        rect: childRect,
        containerType: 'flex'
      };
    }
  }
  
  // Insert after last child
  const lastChild = children[children.length - 1];
  return {
    targetId: lastChild.id,
    position: 'after',
    rect: lastChild.getBoundingClientRect(),
    containerType: 'flex'
  };
}
```

### 4.3 Visual Feedback Components

```typescript
// Insertion marker component
function InsertionMarker() {
  const insertionHint = useDndStore(state => state.insertionHint);
  
  if (!insertionHint) return null;
  
  const markerStyle = useMemo(() => {
    const { rect, position, containerType } = insertionHint;
    
    if (containerType === 'flex') {
      return {
        position: 'fixed' as const,
        left: position === 'before' || position === 'after' 
          ? rect.left : rect.left - 2,
        top: position === 'before' ? rect.top - 2 
           : position === 'after' ? rect.bottom 
           : rect.top - 2,
        width: position === 'inside' ? rect.width + 4 : rect.width,
        height: position === 'inside' ? rect.height + 4 : 4,
        backgroundColor: '#007bff',
        borderRadius: '2px',
        zIndex: 9999,
        pointerEvents: 'none' as const,
      };
    }
    
    return {};
  }, [insertionHint]);
  
  return <div style={markerStyle} />;
}

// Drag preview component  
function DragPreview() {
  const dragState = useDndStore(state => state.dragState);
  
  if (!dragState) return null;
  
  const { item, currentPos } = dragState;
  
  return (
    <div
      style={{
        position: 'fixed',
        left: currentPos.x + 10,
        top: currentPos.y + 10,
        zIndex: 10000,
        pointerEvents: 'none',
        opacity: 0.8,
        transform: 'rotate(5deg)',
      }}
    >
      <ComponentThumbnail component={item} />
    </div>
  );
}
```

### 4.4 Data Persistence with Next.js

```typescript
// API route for saving projects
// pages/api/projects/[id].ts
export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  const { id } = req.query;
  
  if (req.method === 'POST') {
    const { data } = req.body;
    
    try {
      // Validate the data
      const validatedData = ProjectSchema.parse(data);
      
      // Save to database
      await db.project.update({
        where: { id: String(id) },
        data: {
          data: validatedData,
          updatedAt: new Date(),
        }
      });
      
      // Broadcast changes to other clients
      await broadcastChange(String(id), validatedData);
      
      res.json({ success: true });
    } catch (error) {
      res.status(400).json({ error: error.message });
    }
  }
}

// Real-time sync hook
function useProjectSync(projectId: string) {
  const { data, mutate } = useSWR(`/api/projects/${projectId}`);
  
  useEffect(() => {
    const socket = io();
    
    socket.on(`project:${projectId}:update`, (update) => {
      mutate({ ...data, ...update }, false);
    });
    
    return () => socket.disconnect();
  }, [projectId, data, mutate]);
  
  const saveProject = useCallback(
    debounce(async (projectData) => {
      await fetch(`/api/projects/${projectId}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ data: projectData }),
      });
    }, 2000),
    [projectId]
  );
  
  return { data, saveProject };
}
```

### 4.5 Export System Implementation

```typescript
// Export API route
// pages/api/projects/[id]/export.ts
export default async function handler(req, res) {
  const { id } = req.query;
  const { format } = req.body;
  
  const project = await getProject(id);
  
  switch (format) {
    case 'react':
      const reactCode = await generateReactComponents(project);
      res.setHeader('Content-Type', 'application/zip');
      res.setHeader('Content-Disposition', 'attachment; filename="components.zip"');
      res.send(await createZip(reactCode));
      break;
      
    case 'json':
      res.json({
        version: '1.0',
        components: project.components,
        metadata: project.metadata,
        exportedAt: new Date().toISOString(),
      });
      break;
      
    default:
      res.status(400).json({ error: 'Unsupported format' });
  }
}

// React component generator
async function generateReactComponents(project: Project) {
  const components = new Map<string, string>();
  
  for (const component of project.components) {
    const code = `
import React from 'react';
import classNames from 'classnames';
import styles from './${component.name}.module.css';

export interface ${component.name}Props {
  ${component.props.map(prop => 
    `${prop.name}${prop.optional ? '?' : ''}: ${prop.type};`
  ).join('\n  ')}
  className?: string;
  children?: React.ReactNode;
}

export function ${component.name}(props: ${component.name}Props) {
  const { ${component.props.map(p => p.name).join(', ')}, className, children, ...rest } = props;
  
  return (
    <${component.rootElement}
      className={classNames(
        styles.root,
        ${component.variants.map(variant => 
          `${variant.name} && styles.${variant.className}`
        ).join(',\n        ')},
        className
      )}
      {...rest}
    >
      ${generateComponentBody(component)}
    </${component.rootElement}>
  );
}
`;
    
    components.set(`${component.name}.tsx`, code);
    components.set(`${component.name}.module.css`, generateCSS(component));
  }
  
  return components;
}
```

---

## 5. Code Examples & Patterns

### 5.1 Smart Container Detection Algorithm

```typescript
function detectContainerLayout(element: HTMLElement): ContainerType {
  const computedStyle = window.getComputedStyle(element);
  
  // Check for CSS Grid
  if (computedStyle.display === 'grid' || computedStyle.display === 'inline-grid') {
    return {
      type: 'grid',
      columns: computedStyle.gridTemplateColumns,
      rows: computedStyle.gridTemplateRows,
      gap: computedStyle.gap,
    };
  }
  
  // Check for Flexbox
  if (computedStyle.display === 'flex' || computedStyle.display === 'inline-flex') {
    return {
      type: 'flex',
      direction: computedStyle.flexDirection,
      wrap: computedStyle.flexWrap,
      justifyContent: computedStyle.justifyContent,
      alignItems: computedStyle.alignItems,
    };
  }
  
  // Check for positioned container
  if (computedStyle.position === 'relative' || computedStyle.position === 'absolute') {
    return {
      type: 'absolute',
      position: computedStyle.position,
    };
  }
  
  // Default to flow layout
  return {
    type: 'flow',
    display: computedStyle.display,
  };
}

// Smart insertion point calculation
function calculateInsertionPoints(
  container: HTMLElement,
  containerType: ContainerType
): InsertionPoint[] {
  const points: InsertionPoint[] = [];
  const children = Array.from(container.children) as HTMLElement[];
  
  switch (containerType.type) {
    case 'flex':
      const isColumn = containerType.direction.includes('column');
      const isReverse = containerType.direction.includes('reverse');
      
      children.forEach((child, index) => {
        const rect = child.getBoundingClientRect();
        const containerRect = container.getBoundingClientRect();
        
        if (isColumn) {
          // Add insertion point before
          points.push({
            type: 'before',
            targetIndex: index,
            rect: new DOMRect(
              containerRect.left,
              rect.top - 2,
              containerRect.width,
              4
            ),
            element: child,
          });
          
          // Add insertion point after last child
          if (index === children.length - 1) {
            points.push({
              type: 'after',
              targetIndex: index + 1,
              rect: new DOMRect(
                containerRect.left,
                rect.bottom - 2,
                containerRect.width,
                4
              ),
              element: child,
            });
          }
        } else {
          // Horizontal flex - similar logic for left/right
          points.push({
            type: 'before',
            targetIndex: index,
            rect: new DOMRect(
              rect.left - 2,
              containerRect.top,
              4,
              containerRect.height
            ),
            element: child,
          });
        }
      });
      break;
      
    case 'grid':
      // Grid insertion is more complex - need to find empty cells
      const gridColumns = parseGridTemplate(containerType.columns);
      const gridRows = parseGridTemplate(containerType.rows);
      
      for (let row = 1; row <= gridRows.length; row++) {
        for (let col = 1; col <= gridColumns.length; col++) {
          if (!isGridCellOccupied(container, row, col)) {
            points.push({
              type: 'grid-cell',
              gridRow: row,
              gridColumn: col,
              rect: calculateGridCellRect(container, row, col),
            });
          }
        }
      }
      break;
      
    case 'absolute':
      // For absolute positioning, any point within the container is valid
      const containerRect = container.getBoundingClientRect();
      points.push({
        type: 'absolute',
        rect: containerRect,
        container: container,
      });
      break;
  }
  
  return points;
}
```

### 5.2 Advanced State Synchronization

```typescript
class ProjectSyncManager {
  private ws: WebSocket;
  private pendingChanges = new Map<string, any>();
  private conflictResolver = new ConflictResolver();
  
  constructor(projectId: string) {
    this.ws = new WebSocket(`wss://api.example.com/projects/${projectId}/sync`);
    this.setupEventHandlers();
  }
  
  private setupEventHandlers() {
    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      
      switch (message.type) {
        case 'change':
          this.handleRemoteChange(message.data);
          break;
        case 'conflict':
          this.handleConflict(message.data);
          break;
        case 'sync-complete':
          this.handleSyncComplete();
          break;
      }
    };
  }
  
  // Optimistic local updates
  applyLocalChange(change: ProjectChange) {
    const changeId = generateId();
    this.pendingChanges.set(changeId, change);
    
    // Apply immediately to local state
    this.applyChange(change);
    
    // Send to server
    this.ws.send(JSON.stringify({
      type: 'change',
      id: changeId,
      data: change,
      timestamp: Date.now(),
    }));
    
    // Set timeout for conflict detection
    setTimeout(() => {
      if (this.pendingChanges.has(changeId)) {
        this.handlePotentialConflict(changeId);
      }
    }, 5000);
  }
  
  private handleRemoteChange(change: ProjectChange) {
    // Check for conflicts with pending changes
    const conflicts = this.detectConflicts(change);
    
    if (conflicts.length > 0) {
      this.resolveConflicts(conflicts, change);
    } else {
      this.applyChange(change);
    }
  }
  
  private detectConflicts(remoteChange: ProjectChange): Conflict[] {
    const conflicts: Conflict[] = [];
    
    for (const [id, localChange] of this.pendingChanges) {
      if (this.changesConflict(localChange, remoteChange)) {
        conflicts.push({
          local: localChange,
          remote: remoteChange,
          type: this.getConflictType(localChange, remoteChange),
        });
      }
    }
    
    return conflicts;
  }
  
  private resolveConflicts(conflicts: Conflict[], remoteChange: ProjectChange) {
    for (const conflict of conflicts) {
      const resolution = this.conflictResolver.resolve(conflict);
      
      switch (resolution.strategy) {
        case 'accept-remote':
          this.revertLocalChange(conflict.local);
          this.applyChange(remoteChange);
          break;
          
        case 'accept-local':
          // Keep local change, ignore remote
          break;
          
        case 'merge':
          const merged = this.mergeChanges(conflict.local, remoteChange);
          this.revertLocalChange(conflict.local);
          this.applyChange(merged);
          break;
          
        case 'manual':
          this.showConflictDialog(conflict);
          break;
      }
    }
  }
}
```

### 5.3 Performance Optimization Patterns

```typescript
// Virtualized drag-and-drop for large lists
class VirtualizedDragList {
  private visibleItems = new Map<number, HTMLElement>();
  private draggedIndex: number | null = null;
  
  render() {
    const { items, startIndex, endIndex } = this.props;
    const visibleItems = items.slice(startIndex, endIndex);
    
    return (
      <div className="virtual-list" ref={this.containerRef}>
        {visibleItems.map((item, index) => {
          const absoluteIndex = startIndex + index;
          
          return (
            <VirtualListItem
              key={item.id}
              item={item}
              index={absoluteIndex}
              isDragged={this.draggedIndex === absoluteIndex}
              onDragStart={this.handleDragStart}
              onDragEnd={this.handleDragEnd}
              style={{
                transform: `translateY(${absoluteIndex * this.itemHeight}px)`,
              }}
            />
          );
        })}
        
        {/* Render drag placeholder */}
        {this.draggedIndex !== null && (
          <div
            className="drag-placeholder"
            style={{
              transform: `translateY(${this.draggedIndex * this.itemHeight}px)`,
              height: this.itemHeight,
            }}
          />
        )}
      </div>
    );
  }
  
  private handleDragStart = (index: number, event: DragEvent) => {
    this.draggedIndex = index;
    
    // Create drag image from the actual element
    const element = this.visibleItems.get(index);
    if (element) {
      event.dataTransfer.setDragImage(element, 0, 0);
    }
    
    // Enable auto-scrolling for virtual list
    this.startAutoScroll(event);
  };
  
  private startAutoScroll = (event: DragEvent) => {
    const autoScroll = () => {
      if (this.draggedIndex === null) return;
      
      const containerRect = this.containerRef.current.getBoundingClientRect();
      const scrollThreshold = 50;
      
      if (event.clientY < containerRect.top + scrollThreshold) {
        // Scroll up
        this.props.onScroll(this.props.scrollTop - this.itemHeight);
      } else if (event.clientY > containerRect.bottom - scrollThreshold) {
        // Scroll down
        this.props.onScroll(this.props.scrollTop + this.itemHeight);
      }
      
      requestAnimationFrame(autoScroll);
    };
    
    requestAnimationFrame(autoScroll);
  };
}

// Debounced save with conflict detection
class SmartAutoSave {
  private saveQueue = new Queue<SaveOperation>();
  private isProcessing = false;
  
  constructor(private projectId: string) {
    this.processSaveQueue();
  }
  
  queueSave(changes: ProjectChange[]) {
    const operation: SaveOperation = {
      id: generateId(),
      changes,
      timestamp: Date.now(),
      retries: 0,
    };
    
    this.saveQueue.enqueue(operation);
    this.debouncedProcess();
  }
  
  private debouncedProcess = debounce(() => {
    if (!this.isProcessing) {
      this.processSaveQueue();
    }
  }, 2000);
  
  private async processSaveQueue() {
    if (this.saveQueue.isEmpty() || this.isProcessing) return;
    
    this.isProcessing = true;
    
    while (!this.saveQueue.isEmpty()) {
      const operation = this.saveQueue.dequeue();
      
      try {
        await this.executeSave(operation);
      } catch (error) {
        if (operation.retries < 3) {
          operation.retries++;
          this.saveQueue.enqueue(operation);
        } else {
          this.handleSaveFailure(operation, error);
        }
      }
    }
    
    this.isProcessing = false;
  }
  
  private async executeSave(operation: SaveOperation) {
    const response = await fetch(`/api/projects/${this.projectId}/save`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'If-Match': this.currentEtag, // Optimistic concurrency control
      },
      body: JSON.stringify({
        changes: operation.changes,
        timestamp: operation.timestamp,
      }),
    });
    
    if (response.status === 409) {
      // Conflict detected
      const conflictData = await response.json();
      throw new ConflictError(conflictData);
    }
    
    if (!response.ok) {
      throw new Error(`Save failed: ${response.statusText}`);
    }
    
    this.currentEtag = response.headers.get('ETag');
  }
}
```

---

## Summary

Plasmic's drag-and-drop system represents a sophisticated implementation combining:

1. **Intelligent Layout Detection**: Automatic recognition of flex, grid, and absolute layouts
2. **Real-time Visual Feedback**: Rich visual indicators for insertion points and container types  
3. **Performance Optimization**: Virtualization, debouncing, and efficient change tracking
4. **Enterprise Data Management**: Bundle-based storage, versioning, and conflict resolution
5. **Multi-format Export**: React codegen, JSON bundles, and headless API support

The architecture successfully balances real-time performance with data consistency, making it suitable for both individual and collaborative design workflows.

For Next.js implementations, the key patterns to adopt are:
- Zustand/Redux Toolkit for state management
- Smart insertion detection algorithms
- Debounced auto-save with conflict resolution
- Multi-format export capabilities
- Real-time synchronization with WebSockets

This analysis provides a foundation for building similar visual builder systems with modern web technologies.