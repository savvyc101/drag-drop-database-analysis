# 🔧 Technical Overview of Frappe Builder: Drag & Drop and Data Persistence

## Table of Contents
- [1. Drag & Drop Engine](#1-drag--drop-engine)
- [2. Database & Export System](#2-database--export-system)
- [3. Next.js Implementation Guide](#3-nextjs-implementation-guide)

---

## 1. Drag & Drop Engine

### Overview
Every page element is a **block** with hierarchical relationships. The system provides intelligent drag-and-drop with visual feedback and smart placement algorithms.

### Core Implementation

#### A. Smart Drop Detection & Layout Intelligence
```typescript
// useCanvasDropZone.ts - Layout detection algorithm
const getLayoutDirection = (element: HTMLElement): LayoutDirection => {
    const style = window.getComputedStyle(element);
    if (style.display.includes("flex")) {
        return style.flexDirection.includes("row") ? "row" : "column";
    }
    return "column";
};

// Precise insertion point calculation
const findDropIndex = (ev: DragEvent, parentElement: HTMLElement, layoutDirection: LayoutDirection): number => {
    const childElements = Array.from(parentElement.querySelectorAll(":scope > .__builder_component__"));
    const mousePos = layoutDirection === "row" ? ev.clientX : ev.clientY;
    
    const childPositions = childElements.map((child, idx) => {
        const rect = child.getBoundingClientRect();
        const midPoint = layoutDirection === "row" ? rect.left + rect.width / 2 : rect.top + rect.height / 2;
        return { midPoint, idx };
    });
    
    // Return insertion index based on mouse position
    return mousePos <= childPositions[closestIndex].midPoint ? closestIndex : closestIndex + 1;
};
```

#### B. File Upload Integration
```typescript
// Direct file drag-and-drop with automatic block creation
const handleFileDrop = (files: File[], ev: DragEvent) => {
    uploadImage(files[0]).then((fileDoc) => {
        if (fileDoc.fileName.match(/\.(mp4|webm|ogg|mov)$/)) {
            parentBlock.addChild(getVideoBlock(fileDoc.fileURL), index);
        } else if (ev.shiftKey && parentBlock.isContainer()) {
            parentBlock.setStyle("background", `url(${fileDoc.fileURL})`);
        } else {
            parentBlock.addChild(getImageBlock(fileDoc.fileURL, fileDoc.fileName), index);
        }
    });
};
```

### Next.js Equivalent Implementation

**Next.js + React Implementation:**
```tsx
// hooks/useDragAndDrop.ts
import { useCallback, useRef } from 'react';
import { useDrop, useDrag } from 'react-dnd';

interface DragDropHookProps {
    block: Block;
    onMove: (dragIndex: number, dropIndex: number) => void;
}

export const useDragAndDrop = ({ block, onMove }: DragDropHookProps) => {
    const ref = useRef<HTMLDivElement>(null);
    
    const [{ isDragging }, drag] = useDrag({
        type: 'BLOCK',
        item: { id: block.id, index: block.index },
        collect: (monitor) => ({
            isDragging: monitor.isDragging(),
        }),
    });

    const [{ isOver }, drop] = useDrop({
        accept: 'BLOCK',
        hover: (draggedItem: { id: string; index: number }) => {
            if (!ref.current) return;
            
            const dragIndex = draggedItem.index;
            const hoverIndex = block.index;
            
            if (dragIndex === hoverIndex) return;
            
            // Smart insertion logic
            const hoverBoundingRect = ref.current.getBoundingClientRect();
            const hoverMiddleY = (hoverBoundingRect.bottom - hoverBoundingRect.top) / 2;
            const clientOffset = monitor.getClientOffset();
            const hoverClientY = clientOffset!.y - hoverBoundingRect.top;
            
            if (dragIndex < hoverIndex && hoverClientY < hoverMiddleY) return;
            if (dragIndex > hoverIndex && hoverClientY > hoverMiddleY) return;
            
            onMove(dragIndex, hoverIndex);
            draggedItem.index = hoverIndex;
        },
        collect: (monitor) => ({
            isOver: monitor.isOver(),
        }),
    });

    drag(drop(ref));
    return { ref, isDragging, isOver };
};

// components/DraggableBlock.tsx
const DraggableBlock: React.FC<{ block: Block }> = ({ block }) => {
    const { ref, isDragging, isOver } = useDragAndDrop({ 
        block, 
        onMove: handleBlockMove 
    });

    return (
        <div
            ref={ref}
            className={`
                draggable-block
                ${isDragging ? 'opacity-50' : ''}
                ${isOver ? 'border-blue-500 border-2' : ''}
            `}
        >
            {/* Block content */}
        </div>
    );
};
```

**File Upload with Next.js:**
```tsx
// hooks/useFileUpload.ts
import { useCallback } from 'react';
import { useDropzone } from 'react-dropzone';

export const useFileUpload = (onFileUpload: (file: File) => void) => {
    const onDrop = useCallback((acceptedFiles: File[]) => {
        acceptedFiles.forEach(file => {
            const fileType = file.type.split('/')[0];
            
            if (fileType === 'image') {
                onFileUpload(file);
            } else if (fileType === 'video') {
                onFileUpload(file);
            }
        });
    }, [onFileUpload]);

    const { getRootProps, getInputProps, isDragActive } = useDropzone({
        onDrop,
        accept: {
            'image/*': ['.png', '.jpg', '.jpeg', '.gif', '.webp'],
            'video/*': ['.mp4', '.webm', '.ogg', '.mov']
        }
    });

    return { getRootProps, getInputProps, isDragActive };
};
```

---

## 2. Database & Export System

### Overview
Frappe Builder uses a sophisticated database schema with draft/published states and supports multiple export formats. The system handles real-time saving, publishing workflows, and data serialization.

### Database Architecture

#### A. Builder Page DocType Schema
```json
{
  "doctype": "Builder Page",
  "fields": [
    {"fieldname": "page_name", "fieldtype": "Data", "unique": 1},
    {"fieldname": "route", "fieldtype": "Data", "search_index": 1},
    {"fieldname": "published", "fieldtype": "Check", "default": 0},
    {"fieldname": "blocks", "fieldtype": "JSON", "read_only": 1},
    {"fieldname": "draft_blocks", "fieldtype": "JSON"},
    {"fieldname": "page_data_script", "fieldtype": "Code"},
    {"fieldname": "meta_description", "fieldtype": "Small Text"},
    {"fieldname": "preview", "fieldtype": "Data", "options": "URL"}
  ]
}
```

#### B. Save & Publish Workflow
```typescript
// pageStore.ts - Auto-save with draft state
savePage() {
    const pageData = JSON.stringify(
        canvasStore.getPageBlocks()
            .filter((block): block is Block => block !== undefined)
            .map((block: Block) => getCopyWithoutParent(block))
    );
    
    return webPages.setValue.submit({
        name: this.selectedPage,
        draft_blocks: pageData, // Saves as draft
    });
},

// Publishing workflow
async publishPage() {
    await this.waitTillPageIsSaved();
    return webPages.runDocMethod.submit({
        name: this.selectedPage,
        method: "publish", // Moves draft_blocks to blocks
        route_variables: this.routeVariables,
    });
}
```

### Data Serialization & Export

#### A. Block Tree Serialization
```typescript
// Recursive block serialization removing parent references
const getCopyWithoutParent = (block: Block): BlockData => {
    return {
        blockId: block.blockId,
        element: block.element,
        styles: block.styles,
        attributes: block.attributes,
        children: block.children.map(child => getCopyWithoutParent(child))
    };
};
```

#### B. Export Formats
- **JSON**: Complete block structure with metadata
- **HTML**: Static HTML generation for published pages  
- **Template**: Reusable page templates with block configurations
- **Component**: Individual block components for reuse

---

## 3. Next.js Implementation Guide

### Drag & Drop with @dnd-kit
```tsx
// hooks/useDragAndDrop.ts
import { DndContext, DragEndEvent } from '@dnd-kit/core';
import { arrayMove, SortableContext } from '@dnd-kit/sortable';

const PageBuilder: React.FC = () => {
    const [blocks, setBlocks] = useState<Block[]>([]);
    
    const handleDragEnd = (event: DragEndEvent) => {
        const { active, over } = event;
        if (over && active.id !== over.id) {
            setBlocks((blocks) => {
                const oldIndex = blocks.findIndex(block => block.id === active.id);
                const newIndex = blocks.findIndex(block => block.id === over.id);
                return arrayMove(blocks, oldIndex, newIndex);
            });
        }
    };

    return (
        <DndContext onDragEnd={handleDragEnd}>
            <SortableContext items={blocks}>
                {blocks.map(block => <SortableBlock key={block.id} block={block} />)}
            </SortableContext>
        </DndContext>
    );
};
```

### State Management with Zustand
```typescript
// stores/pageBuilderStore.ts
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface PageBuilderState {
    blocks: Block[];
    selectedBlocks: string[];
    
    addBlock: (block: Block, index?: number) => void;
    moveBlock: (fromIndex: number, toIndex: number) => void;
    saveBlocks: () => Promise<void>;
}

export const usePageBuilderStore = create<PageBuilderState>()(
    immer((set, get) => ({
        blocks: [],
        selectedBlocks: [],
        
        addBlock: (block, index) => set((state) => {
            if (index !== undefined) {
                state.blocks.splice(index, 0, block);
            } else {
                state.blocks.push(block);
            }
        }),
        
        moveBlock: (fromIndex, toIndex) => set((state) => {
            const [block] = state.blocks.splice(fromIndex, 1);
            state.blocks.splice(toIndex, 0, block);
        }),

        saveBlocks: async () => {
            const { blocks } = get();
            await fetch('/api/pages/save', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ blocks: serializeBlocks(blocks) }),
            });
        },
    }))
);
```

### Database Integration
```typescript
// pages/api/pages/save.ts
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
    if (req.method === 'POST') {
        const { blocks, pageId } = req.body;
        
        try {
            // Save as draft
            await prisma.page.update({
                where: { id: pageId },
                data: { 
                    draftBlocks: JSON.stringify(blocks),
                    updatedAt: new Date(),
                },
            });
            
            res.status(200).json({ success: true });
        } catch (error) {
            res.status(500).json({ error: 'Save failed' });
        }
    }
}

// pages/api/pages/publish.ts
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
    const { pageId } = req.body;
    
    const page = await prisma.page.findUnique({ where: { id: pageId } });
    
    // Move draft to published
    await prisma.page.update({
        where: { id: pageId },
        data: { 
            blocks: page.draftBlocks, // Publish draft
            published: true,
            publishedAt: new Date(),
        },
    });
    
    res.status(200).json({ success: true });
}
```

### Implementation Best Practices

#### Performance Optimization
- **React Optimization**: Use `React.memo()`, `useMemo()`, and `useCallback()` for expensive drag operations
- **Code Splitting**: Load editor components on demand to reduce initial bundle size  
- **Virtual Scrolling**: Implement for pages with 50+ blocks
- **Debounced Updates**: Prevent excessive re-renders during drag operations

#### Accessibility Features
- **Screen Reader Support**: Implement ARIA live regions for drag feedback
- **Keyboard Navigation**: Provide keyboard alternatives (Arrow keys, Space, Enter)
- **Focus Management**: Maintain logical focus flow during drag operations
- **High Contrast**: Ensure visual feedback works in high contrast modes

#### Error Handling
```typescript
// Graceful error handling for cross-frame communication
const safeIframeAccess = (iframe: HTMLIFrameElement, callback: (doc: Document) => void) => {
    try {
        const doc = iframe.contentDocument;
        if (doc) {
            callback(doc);
        }
    } catch (error) {
        console.warn('Cross-frame access blocked:', error);
        // Fallback to postMessage API
        iframe.contentWindow?.postMessage({ type: 'theme-change', theme: 'dark' }, '*');
    }
};
```

### Conclusion

This guide demonstrates how to implement Frappe Builder's sophisticated drag-and-drop and preview functionality in Next.js. The key architectural decisions include:

1. **@dnd-kit** for modern, accessible drag-and-drop
2. **Zustand** for lightweight state management
3. **API Routes** for server-side preview rendering
4. **Iframe isolation** for accurate preview rendering
5. **Responsive design** with breakpoint switching

The resulting implementation provides a professional page builder experience with real-time preview capabilities, similar to modern tools like Webflow or Framer.