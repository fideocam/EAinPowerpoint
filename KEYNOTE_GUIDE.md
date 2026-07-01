# ArchiMate Shapes for Apple Keynote

SVG versions of ArchiMate 3.1 element shapes, optimized for use in Apple Keynote and other vector-capable applications.

## Quick Start for Keynote

### Method 1: Drag and Drop
1. Open Finder and navigate to the `svg_shapes/` folder
2. Open your Keynote presentation
3. Simply **drag any SVG file** directly onto your slide
4. The shape appears as a fully editable vector graphic
5. Resize, rotate, and style as needed

### Method 2: Insert → Choose
1. In Keynote: **Insert → Choose...**
2. Navigate to `svg_shapes/` folder
3. Select one or more SVG files
4. Click **Insert**

### Method 3: Copy-Paste
1. Open an SVG file in Preview or Safari
2. Select and copy (⌘C)
3. Paste into Keynote (⌘V)

## Creating a Reusable Shape Library

### Option A: Media Browser
1. Create a folder in `~/Pictures/` called "ArchiMate Shapes"
2. Copy all SVG files into this folder
3. In Keynote: **View → Show Media Browser**
4. Navigate to Photos → ArchiMate Shapes
5. Drag shapes directly from Media Browser onto slides

### Option B: Custom Keynote Template
1. Create a new Keynote presentation
2. Insert all desired shapes onto a slide (as a "palette")
3. Save as: **File → Save as Template...**
4. Name it "ArchiMate Stencil"
5. Future presentations: **File → New → My Templates → ArchiMate Stencil**

### Option C: Master Slides
1. Open Keynote preferences → General → Enable "Show object placeholders"
2. **View → Edit Master Slides**
3. Insert SVG shapes onto master slides
4. Save as template
5. Shapes are now available in every slide based on that master

## Connection Lines in Keynote

Unlike PowerPoint, Keynote has a simpler connector system:

### Drawing Connectors
1. **Insert → Line**
2. Choose from:
   - **Line** (straight)
   - **Connection Line** (smart routing)
   - **Curved Line**
   - **Arrow** (various styles)

### Creating ArchiMate Relationships
Match Keynote line styles to ArchiMate semantics:

| ArchiMate Relationship | Keynote Line Style |
|------------------------|-------------------|
| Composition | Solid line + custom diamond endpoint |
| Aggregation | Solid line + custom diamond endpoint |
| Assignment | Solid line + filled circle endpoint |
| Realization | Dashed line + open arrow |
| Serving | Solid line + open arrow |
| Access | Dashed line + open arrow |
| Influence | Dashed line + open arrow |
| Triggering | Solid line + open arrow |
| Flow | Dashed line + open arrow |
| Specialization | Solid line + open triangle |
| Association | Solid line (no arrow) |

### Customizing Line Endpoints
1. Select a line
2. **Format → Style** (right sidebar)
3. Under **Endpoints**: Choose arrow styles
4. Adjust **Line thickness** to ~3pt to match shape borders

### Smart Connections (Stay Attached When Moving)
1. Draw a **Connection Line** (not regular Line)
2. Drag endpoint near shape edge until it "sticks" (turns green)
3. Release to attach
4. Move shape → line stays connected and reroutes automatically!

## Shape Features

### Thick Borders
All element shapes use 3pt stroke width:
- Matches professional diagram standards
- Highly visible in presentations
- Consistent with ArchiMate notation

### Visual Icons
Each shape includes a small decorative icon in the **top-right corner** (except Artifact, which has fold in top-left):
- Quick visual identification
- Matches official ArchiMate visual language
- Icons don't interfere with text labels

### Connection Points
Red guide circles show suggested connection points:
- **Top center** - for vertical relationships
- **Bottom center** - for vertical relationships
- **Left center** - for horizontal relationships
- **Right center** - for horizontal relationships

These are visual guides only (SVG doesn't have Keynote-specific anchors).
Use **Connection Lines** and snap to shape edges for best results.

## Editing Shapes in Keynote

### Adding Text
1. Double-click any shape
2. Type your label
3. Format: **⌘T** to open Format panel
4. Recommended: Center-aligned, 14-16pt font

### Changing Colors
1. Select shape
2. **Format → Style** (right sidebar)
3. **Fill**: Choose color, or None for outline-only
4. **Border**: Keep at 3pt for consistency

### Grouping Elements
1. Select multiple shapes (⌘-click or drag-select)
2. **Arrange → Group** (⌘⌥G)
3. Move/resize group as one unit
4. Ungroup: **⌘⌥⇧G**

### Duplicating Shapes
- **⌘D** to duplicate selected shape
- **⌥-drag** to drag-duplicate
- Tip: Create one styled shape, then duplicate for consistency

## Available Shapes (16 Total)

### Business Layer
- `Business_Actor.svg` - Rectangle with stick figure icon
- `Business_Role.svg` - Rounded rectangle with badge
- `Business_Process.svg` - Rounded rectangle with arrow
- `Business_Service.svg` - Rounded rectangle with pill
- `Business_Object.svg` - Rectangle with folded corner

### Application Layer
- `Application_Component.svg` - Rectangle with plug icon
- `Application_Function.svg` - Rounded rectangle with bookmark
- `Data_Object.svg` - Rectangle with folded corner

### Technology Layer
- `Technology.svg` - Rectangle with overlapping circles
- `Node.svg` - Rectangle with 3D cube
- `Location.svg` - Rectangle with location pin

### Motivation Elements
- `Goal.svg` - Octagon with filled circle
- `Requirement.svg` - Pentagon with parallelogram icon
- `Constraint.svg` - Octagon (plain)
- `Gap.svg` - Rectangle with wavy bottom

### Implementation
- `Work_Package.svg` - Plain rounded rectangle
- `Artifact.svg` - Rectangle with fold in top-left

## Tips for Professional Diagrams

### Consistency
- Use the same font throughout (SF Pro or Helvetica recommended)
- Maintain uniform spacing between elements
- Align shapes using Keynote's alignment guides (⌘⇧L to show)

### Layout
- **Horizontal relationships**: Left-to-right flow
- **Vertical relationships**: Top-to-bottom hierarchy
- **Mixed layouts**: Use consistent spacing (40-60pt between shapes)

### Color Coding by Layer
ArchiMate recommends color-coding by layer:
- **Business**: Yellow/beige (#FFF4C1)
- **Application**: Light blue (#C9E7F2)
- **Technology**: Green (#C4E7C0)
- **Motivation**: Purple/violet (#E8D3E8)

To apply:
1. Select shape → Format → Style
2. Set Fill to layer color
3. Keep Border at black, 3pt

### Exporting Diagrams
- **PDF**: File → Export To → PDF (vector, best for printing)
- **PNG**: File → Export To → Images (raster, for web/docs)
  - Set resolution to 2x or 3x for high quality
- **SVG**: Not directly supported, use PDF instead

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Insert image/shape | ⌘⌥I |
| Duplicate | ⌘D |
| Group | ⌘⌥G |
| Ungroup | ⌘⌥⇧G |
| Align objects | ⌘⇧L |
| Send to back | ⌘⇧B |
| Bring to front | ⌘⌥⇧F |
| Format panel | ⌘⌥F |

## Compatibility

### Keynote Versions
- **Keynote 11+** (macOS 11+): Full support
- **Keynote for iOS/iPadOS**: Full support via Files app
- **Keynote for iCloud**: Upload and use in browser

### Other Applications
These SVG files also work in:
- **PowerPoint** (Mac/Windows): Insert → Pictures
- **Google Slides**: Insert → Image → Upload
- **Figma/Sketch**: Drag and drop
- **Adobe Illustrator**: Open or place
- **Web browsers**: Direct display

## Differences from PowerPoint EMF Version

| Feature | PowerPoint (EMF) | Keynote (SVG) |
|---------|------------------|---------------|
| File format | Enhanced Metafile (Windows) | Scalable Vector Graphics (Universal) |
| Anchor points | Embedded connection sites | Visual guide circles only |
| Smart connectors | Native snap-to-anchors | Connection lines with manual snap |
| Editability | Binary (hard to edit) | Text-based XML (easy to edit) |
| Cross-platform | Windows-optimized | Universal (Mac/Windows/Linux/Web) |
| File size | 8-22KB per shape | 2-4KB per shape |

## Troubleshooting

**Shape looks pixelated:**
- SVG should never pixelate. Try re-inserting the file.
- Check that you dragged the .svg file, not a preview/thumbnail.

**Can't edit shape in Keynote:**
- SVG imports as a grouped object. Select and choose **Arrange → Ungroup** to edit individual elements.

**Connection line won't stay attached:**
- Make sure you're using **Connection Line** (not regular Line)
- Drag endpoint slowly near shape edge until it turns green
- If still issues, draw line first, then position shapes

**Shape is the wrong size:**
- All shapes are 200×120px by default
- Resize proportionally: Hold Shift while dragging corner handle
- Standard size recommendation: 150-200pt width for slides

## Next Steps

1. **Download shapes**: All SVG files are in the `svg_shapes/` folder
2. **Try it**: Drag `Business_Process.svg` into Keynote
3. **Build library**: Set up Media Browser or create a template
4. **Create diagram**: Insert shapes, connect with lines, add labels
5. **Style it**: Apply layer colors and format text

Enjoy creating professional ArchiMate diagrams in Keynote! 🎨
