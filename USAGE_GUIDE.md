# Quick Start: Using Connection Anchors

## What Are Connection Anchors?

Each ArchiMate element shape has **4 connection points** strategically positioned at:
- **Top center** - for vertical connections above
- **Bottom center** - for vertical connections below  
- **Left center** - for horizontal connections to the left
- **Right center** - for horizontal connections to the right

These anchor points appear as **ring-and-dot guides** when you select a shape in PowerPoint.

## How to Connect Shapes

### Method 1: Using Relationship Arrow EMF Files

1. Insert your element shapes (e.g., `Business_Process.emf`, `Application_Component.emf`)
2. Insert a relationship arrow (e.g., `Rel_serving.emf`, `Rel_assignment.emf`)
3. Position the arrow between the shapes
4. The arrow will automatically snap to the nearest anchor point when you get close

### Method 2: Using PowerPoint's Built-in Connectors

1. Insert your element shapes
2. Click **Insert → Shapes → Connectors** (choose arrow style)
3. Click near any edge of the source shape - the connector will snap to the nearest anchor
4. Drag to the target shape - it will snap to an anchor there too
5. The connection remains attached even when you move the shapes!

## Connection Anchor Behavior

### Automatic Snapping
- PowerPoint detects when you're within ~10 pixels of an anchor point
- The cursor changes to show the connection is locked
- Once connected, moving shapes maintains the relationship

### Visual Guides
When a shape is selected, you'll see:
```
        ●  ← Top anchor (ring-and-dot)
        |
   ●----+----●  ← Left and Right anchors
        |
        ●  ← Bottom anchor
```

### Best Practices

1. **Horizontal relationships:** Use left/right anchors
   ```
   [Process] →→→ [Service]
      right        left
   ```

2. **Vertical relationships:** Use top/bottom anchors
   ```
      [Component]
         bottom
           ↓
          top
      [Function]
   ```

3. **Mixed layouts:** PowerPoint chooses the nearest anchor automatically

## Thick Lines

All element shapes use **thick borders (38100 EMUs ≈ 1mm)** matching PowerPoint standards:
- Makes shapes highly visible in presentations
- Matches typical PowerPoint drawing conventions
- Consistent with ArchiMate notation practices

Relationship arrows use **medium thickness (28575 EMUs ≈ 0.75mm)**:
- Creates visual hierarchy (elements are primary, relations secondary)
- Arrows remain clear but don't compete with element outlines

## Verifying Anchors Work

To test the anchor system:

1. Insert two element shapes (e.g., `Business_Role.emf` and `Business_Process.emf`)
2. Use Insert → Shapes → Connectors → Arrow
3. Hover near the right edge of the first shape - you should see a **red circle** appear when over the anchor
4. Click to start the connector
5. Drag to the left edge of the second shape - another **red circle** should appear
6. Click to finish the connector
7. **Test:** Move either shape - the connector should move with it and stay attached!

If the connector doesn't snap or stays attached when you move shapes, the anchors are working correctly.

## Common Issues

**Connector doesn't snap:**
- Make sure you're hovering directly over the ring-and-dot guide
- Try zooming in for more precision
- Check that you're using connector tools, not line tools

**Connector detaches when moving shapes:**
- You may have used a regular line instead of a connector
- Delete and redraw using Insert → Shapes → Connectors

**Can't see the anchor guides:**
- They only appear when the shape is selected
- Try clicking the shape to select it
- Make sure you're not in slideshow mode

## Example Workflow

Creating a simple ArchiMate diagram:

1. **Insert elements:**
   - `Business_Actor.emf` (left)
   - `Business_Process.emf` (center)
   - `Application_Component.emf` (right)

2. **Connect them:**
   - Insert `Rel_assignment.emf` from Actor to Process
   - Insert `Rel_serving.emf` from Component to Process

3. **Arrange:**
   - Move shapes around - connections stay attached!
   - Adjust connector routing if needed
   - Add labels using text boxes

4. **Style:**
   - All shapes already have thick, consistent borders
   - Use PowerPoint's format tools to add colors
   - Maintain visual consistency across the diagram

That's it! The thick borders and anchor system make it easy to create professional ArchiMate diagrams in PowerPoint.
