# ArchiMate Shapes for PowerPoint

This repository contains ArchiMate 3.1 element and relationship shapes as Windows EMF (Enhanced Metafile) files, optimized for use in Microsoft PowerPoint.

## Contents

### 1. Element Icons (`emf_icons/`)
Contains 34 ArchiMate element and relationship shapes with:
- **Thick borders** matching PowerPoint standards
- **Four-sided connection anchors** (top, bottom, left, right) for snapping connectors
- Ring-and-dot guides at edge midpoints for precise alignment

#### Business Layer Elements
- `Business_Actor.emf` - Stick figure icon for business actors
- `Business_Role.emf` - Rounded rectangle for roles
- `Business_Process.emf` - Rounded rectangle with arrow
- `Business_Service.emf` - Rounded pill shape
- `Business_Object.emf` - Rectangle with fold

#### Application Layer Elements
- `Application_Component.emf` - Rectangle
- `Application_Function.emf` - Rounded rectangle
- `Application_Process.emf` - Rounded rectangle with arrow  
- `Application_Service.emf` - Rounded pill shape
- `Application_Interface.emf` - Circle with line
- `Data_Object.emf` - Rectangle with fold

#### Technology Layer Elements
- `Technology.emf` - Rectangle
- `Technology_Node.emf` - 3D cube
- `Technology_Interface.emf` - Circle with line

#### Motivation Elements
- `Goal.emf` - Rounded rectangle
- `Requirement.emf` - Rounded rectangle
- `Constraint.emf` - Rounded rectangle with wavy sides
- `Gap.emf` - Document shape

#### Implementation & Migration
- `Work_Package.emf` - Rounded rectangle
- `Location.emf` - Pin/marker icon
- `Representation.emf` - Document icon

### 2. Relationship Arrows (`emf_icons/Rel_*.emf`)
All 13 ArchiMate relationship types with proper arrow heads:

- `Rel_composition.emf` - Filled diamond (whole-part)
- `Rel_aggregation.emf` - Open diamond (grouping)
- `Rel_assignment.emf` - Solid line with filled circle
- `Rel_realization.emf` - Dashed line with open triangle
- `Rel_serving.emf` - Solid line with open arrow
- `Rel_access.emf` - Dashed line with open arrow
- `Rel_influence.emf` - Dashed line with open arrow
- `Rel_triggering.emf` - Solid line with open arrow
- `Rel_flow.emf` - Dashed line with open arrow
- `Rel_specialization.emf` - Solid line with open triangle
- `Rel_association.emf` - Solid line (no arrow)
- `Rel_association_directed.emf` - Solid line with arrow
- `Rel_junction.emf` - Junction connector (AND/OR)

### 3. Canonical ArchiMate Relations (`emf_archimate_relations/`)
Minimal, standard ArchiMate 3 relationship connectors as defined in the specification.
These are lightweight versions (1-1.2KB each) for reference or when simpler connectors are needed.

### 4. Element Shapes for Keynote (`svg_shapes/`)
Contains 17 SVG versions of core ArchiMate element shapes for Apple Keynote and universal use.
These work in Keynote, PowerPoint, Google Slides, Figma, Sketch, web browsers, and more.

Features:
- **Small file sizes** (2-4KB each)
- **Universal vector format** (SVG)
- **Same thick borders** as EMF versions (3pt)
- **Decorative icons** in top-right corner
- **Connection point guides** (visual only, no embedded anchors)

See [KEYNOTE_GUIDE.md](KEYNOTE_GUIDE.md) for detailed usage instructions.

### 5. PowerPoint Reference Exports (`emf_exact_from_powerpoint/`)
Contains 123 EMF files exported directly from the PowerPoint decks, organized by slide (S01-S10).
These serve as reference implementations showing shapes in context.

## How to Use in PowerPoint

### Adding Shapes to Your Deck

1. **Insert from File:**
   - Go to Insert → Pictures → This Device
   - Navigate to the `emf_icons/` folder
   - Select the desired EMF file(s)
   - Click Insert

2. **Using Connection Anchors:**
   - Each element shape has **4 connection points** (top, bottom, left, right)
   - When you draw a connector near an element, PowerPoint will automatically snap to these anchor points
   - The visible ring-and-dot guides show exactly where connectors will attach

3. **Creating Relationships:**
   - Use the relationship arrow EMF files (`Rel_*.emf`) to connect elements
   - Or use PowerPoint's native connector tools - they will snap to the anchor points
   - Match the relationship type to ArchiMate semantics (see table above)

### Building a Reusable Stencil

To create a custom PowerPoint stencil with these shapes:

1. Create a new blank presentation
2. Insert all desired EMF shapes onto slides
3. Group related shapes (Business, Application, etc.) on separate slides
4. Save as PowerPoint template (.potx)
5. Shapes will be available via Insert → Shapes in future presentations

## Technical Details

### Line Widths
All element shapes use thick borders (38100 EMUs / ~1mm) per ArchiMate notation best practices.
Relationship connectors use slightly thinner lines (28575 EMUs / ~0.75mm) for visual hierarchy.

### Connection Anchors
Connection anchors are embedded in the EMF files as part of the shape geometry.
They appear as ring-and-dot guides when shapes are selected in PowerPoint.
Coordinates are positioned at the exact midpoint of each edge.

### File Formats
- **EMF (Enhanced Metafile):** Vector format native to Windows, fully editable in PowerPoint
- **Compatibility:** Works in PowerPoint 2010 and later (Windows/Mac/Web)

## Repository Structure

```
├── emf_icons/                          # Main stencil shapes (34 files)
├── emf_archimate_relations/            # Canonical connectors (13 files)  
├── emf_exact_from_powerpoint/          # Reference exports (123 files)
├── Archimate_blank.pptx                # Blank template deck
├── EA_Archimate_Examples.pptx          # Examples with sample diagrams
└── README.md                           # This file
```

## Version History

- **2026-04-16** - Initial release with 29 element/relationship shapes
- **2026-04-16** - Added four-sided connection anchors to all shapes
- **2026-04-16** - Refreshed with thicker outlines per ArchiMate practice
- **2026-04-16** - Updated Business Actor to stick figure icon, enhanced borders

## License

See LICENSE file for details.

## Contributing

Shapes were generated using Microsoft PowerPoint's native drawing tools and exported as EMF.
To modify shapes, edit them in PowerPoint and re-export as EMF.

Made with Cursor.
