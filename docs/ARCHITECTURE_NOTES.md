# Architecture Notes

Quick notes on how I approached this scheduler project and key decisions made along the way.

## Initial Thoughts

When I first saw the requirements, the main challenges were clear:
1. Need to handle 1000+ rows smoothly (performance is critical)
2. Lots of interactivity (drag-drop, collapse, sort) - can't have lag
3. Complex grid with dynamic columns
4. State needs to persist (user expectations)

## Data Structure Decisions

### Teacher Model
I went with denormalization here - storing `courseName` and `courseGroup` directly in assignments instead of just IDs. Why?
- Avoids expensive lookups during render
- Grid needs to render fast, and doing dictionary lookups for 1000 rows × 20 columns would kill performance
- Trade-off: If course names change, we need to update assignments (but that's rare)

### CPT vs Preps Confusion
Initially misunderstood the terms:
- **CPT (Common Planning Time)** = doesn't count toward load (like prep periods)
- **Preps** = number of distinct subjects taught (measures variety of workload)

Fixed this by adding `isCPT: boolean` flag on assignments. CPT courses show up in the grid but don't count toward `totalLoad` calculation.

### Course Summary Metadata
Added `CourseColumnMetadata` to support the 6-row summary section:
- Total Sections, Periods Per Cycle, Students Per Section, etc.
- Some values are hardcoded patterns (as per requirements), others calculated
- Colocated with CourseGroup for easy access

## State Management Approach

**No Redux!** Here's why:
- TanStack Table already manages sorting, column visibility, etc.
- Data flow is simple: API → Component State → UI
- Only need localStorage for UI preferences (collapse state, sort)
- Custom hooks (`usePersistedSchedulerState`, `useLocalStorage`) handle everything

Considered Zustand briefly but decided even that was overkill. Sometimes the simplest solution is best.

### Where State Lives:
- **Server data** (teachers, courses): `useState` in page component, passed down via props
- **Table state** (sorting): TanStack Table internal state
- **UI preferences** (collapsed groups, threshold): localStorage via custom hook
- **Transient UI** (drag overlay, modals): Local component state

## Performance Strategy

### Virtual Scrolling (The Big Win)
Using TanStack Virtual to only render visible rows. Without this, 1000 rows would kill the browser.

Setup was straightforward:
```typescript
const rowVirtualizer = useVirtualizer({
  count: teachers.length,
  estimateSize: () => 60,  // row height in px
  overscan: 10,            // render extra rows for smooth scrolling
});
```

Result: Only ~20-30 rows in DOM at any time, even with 1000 teachers. Smooth 60fps scrolling.

### Memoization Everywhere
Used `useMemo` liberally to prevent unnecessary recalculations:
- Column definitions (expensive to regenerate)
- Filtered teachers (when divisions are collapsed)
- Summary totals (course-wise aggregations)

### Optimistic UI
Drag-drop and inline edits update UI immediately, then sync to API in background. Makes the app feel instant even on slow connections.

## Component Architecture

Kept it pretty standard React:

```
Page
└── SchedulerGrid (main container)
    ├── Header Components (multi-row, specialized)
    │   ├── CourseHeaderRow
    │   ├── SummaryMetricsRows
    │   └── StaticHeadersRow
    ├── Table Body (virtualized)
    │   └── AssignmentCell (draggable)
    └── TotalsRow
```

**Key decision:** Split header into separate components instead of one monolithic header. Each row has different logic (course grouping, metrics, sorting), so separation made sense.

## Drag & Drop Implementation

Chose **dnd-kit** over react-beautiful-dnd:
- react-beautiful-dnd is deprecated
- dnd-kit has better TypeScript support
- Works better with virtualization

### Validation Rules:
1. Can only move within same course group (no moving CCW6 to CCW7)
2. Target teacher can't exceed maxLoad
3. CPT courses move but don't add to load

I added visual feedback (green/red highlights) because users need to know WHY a drop is invalid.

## Multi-Row Header Challenge

This was tricky. Requirements showed 8 header rows:
- Row 1: Course group headers (with collapse buttons)
- Rows 2-7: Summary metrics (Total Students, Total Sections, etc.)
- Row 8: Sortable column headers (Teacher, Division, etc.)

TanStack Table doesn't have built-in support for this, so I built custom components:
- `CourseHeaderRow.tsx` - handles course groups
- `SummaryMetricsRows.tsx` - renders 6 metric rows
- `StaticHeadersRow.tsx` - sortable headers

First 7-8 columns are static (Teacher, Division, etc.), rest are dynamic course columns.

## Collapse/Expand Logic

### Horizontal (Course Groups):
Store array of collapsed group IDs in localStorage:
```json
{ "collapsedCourseGroups": ["CCW6", "CCW7"] }
```

When rendering columns, filter out collapsed groups. Simple and works great.

### Vertical (Divisions):
Filter teachers array based on collapsed divisions:
```typescript
const visibleTeachers = teachers.filter(
  t => !state.collapsedDivisions.includes(t.division)
);
```

Affects totals row too - only counts visible teachers.

## Calculations

### Available Periods:
```typescript
totalLoad = sum of all assignment.load where isCPT = false
availablePeriods = maxLoad - totalLoad
```

Color-coded:
- Green: availablePeriods > 0 (teacher has capacity)
- Yellow: availablePeriods = 0 (at capacity)
- Red: availablePeriods < 0 (overloaded - should prevent this)

### Preps Threshold:
Configurable (default: 3). If teacher has > threshold preps, cell turns red.
User can adjust threshold via UI input.

## Validation

Added validation in two places:

1. **TeacherFormDialog** - prevents saving if totalLoad > maxLoad
2. **Drag & Drop** - prevents drop if it would exceed maxLoad

Both use the same `calculateTotalLoad` utility function for consistency.

## Tech Stack Rationale

- **Next.js 14**: App Router is stable now, good dev experience
- **TypeScript**: Non-negotiable for a project this complex
- **TanStack Table v8**: Best headless table library, great TypeScript support
- **TanStack Virtual**: Essential for 1000+ rows
- **dnd-kit**: Modern drag-drop library
- **Tailwind**: Fast styling, small bundle
- **JSON Server**: Quick mock API for development

Avoided:
- ~~Material-UI~~ (too heavy, requirements said no)
- ~~AG Grid~~ (expensive, overkill, huge bundle)
- ~~Redux~~ (not needed)
- ~~React Query~~ (nice to have, but not critical for this scope)

## Things I'd Change With More Time

1. **Backend**: Replace JSON Server with real API (Node.js + PostgreSQL)
2. **Testing**: Add proper unit tests and E2E tests (Playwright)
3. **Accessibility**: Full keyboard navigation, ARIA labels
4. **Undo/Redo**: Would be nice for drag-drop mistakes
5. **Column virtualization**: If we had 50+ course columns
6. **Real-time collaboration**: WebSockets for multi-user editing
7. **Export**: Excel/CSV export functionality
8. **Mobile**: Responsive layout (currently desktop-focused)

## Challenges & Solutions

### Challenge: Multi-row header with TanStack Table
**Solution:** Built custom header components, bypassed TanStack's header rendering

### Challenge: Course summary calculations with collapsed groups
**Solution:** Created `useSummaryCalculations` hook that filters based on collapsed state

### Challenge: Drag validation with CPT courses
**Solution:** Separate `isCPT` flag, validation logic checks both courseGroup match AND maxLoad constraint

### Challenge: Inline editing Max Load without full form
**Solution:** Created `InlineEditableNumber` component with debounced API calls

### Challenge: Parsing course names from column IDs
**Solution:** Utility function `parseCourseNameFromColumnId` - handles different formats (CCW6, CCW(E)6, etc.)

## Files to Look At

Key implementation files:
- `components/scheduler/SchedulerGrid.tsx` - Main grid logic (~400 lines)
- `hooks/usePersistedSchedulerState.ts` - State management
- `components/scheduler/header/` - Header components
- `lib/calculations.ts` - Business logic
- `types/scheduler.ts` - TypeScript interfaces

## Random Notes

- Initially tried column virtualization but removed it - not needed for ~20 columns
- Spent time on color scheme - needed distinct colors for 8+ course groups
- Added "Other Subjects" special group for TOK, Advisory, etc.
- localStorage key is `scheduler-ui-state` - could add versioning if schema changes
- TanStack Table's `flexRender` pattern is elegant but took time to understand
- Drag overlay positioning was finicky - used `DragOverlay` from dnd-kit instead of custom

## Performance Notes

Tested with 1000 teachers on my laptop:
- Initial load: ~1.5s (acceptable)
- Scrolling: Smooth 60fps
- Drag-drop: Near-instant response
- Sorting: ~200ms (TanStack Table is fast)

Key optimizations:
- Virtual scrolling (biggest impact)
- Memoization (prevents re-renders)
- Denormalized data (avoids lookups)
- Debounced API calls (reduces server load)

## Conclusion

Overall pretty happy with the architecture. It's clean, performant, and handles all the requirements. The virtual scrolling was absolutely critical - without it, this would be unusable with 1000 rows.

Main lesson: Sometimes NOT using popular tools (Redux, Material-UI) is the right call. Keep it simple, use the right tool for the job.
