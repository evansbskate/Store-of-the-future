# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

3D Wireframe Footwear Retail Store Visualization - An interactive Three.js-based visualization demonstrating a modern footwear store layout with AI-powered camera tracking systems.

## Architecture

### Single-File Application Structure
The entire application is contained in `index.html` with inline CSS and JavaScript for simplicity and portability.

### Key Components

1. **3D Scene Construction** (Three.js)
   - Scene uses isometric perspective with camera positioned at (25, 20, 25)
   - Store dimensions: 16x12x4 units (main floor) + 6x12x4 units (stock room)
   - Floor positioned at y = -2 (storeHeight/2)
   - All elements must be grounded to floor level

2. **Camera Systems**
   - **Entrance cameras**: 2 units at knee height monitoring person tracking
   - **Ceiling cameras**: 4 in main area (2x2 grid), 2 in stock room
   - **Tracking visualization**: Dashed lines from cameras to person (head, torso, feet)

3. **Display Elements**
   - Wall displays: Long side against wall (0.6 x 2 x 1.5 for left wall)
   - Center islands: 4 shaded displays with grey fill (opacity 0.3)
   - All displays use `createShadedDisplay()` for consistent styling

4. **Interactive Labels**
   - Labels created once at startup, positions updated per frame
   - Tooltip system for ENTRANCE label with AI analytics information
   - Labels must not be recreated during animation to preserve event listeners

## Common Development Tasks

### Running the Application
```bash
# Open in default browser
open index.html

# Or use a local server for better performance
python3 -m http.server 8000
# Then navigate to http://localhost:8000
```

### Testing with Playwright MCP
The project is configured to work with Playwright MCP for automated testing:
- Navigate: `mcp__playwright__browser_navigate` with file:// URLs
- Screenshots: `mcp__playwright__browser_take_screenshot`
- Permissions configured in `.claude/settings.local.json`

## Important Implementation Details

### Person Positioning
- Person height: ~1.75m (scaled to store height of 4m)
- Ground position: `y = -storeHeight/2 + 0.43` to stand on floor
- Must include pelvis/hip connection between torso and legs

### Material System
- `lineMaterial`: Black lines for main structures
- `thinLineMaterial`: Grey lines (#333333) for secondary elements
- `shadedMaterial`: Light grey fill (#f0f0f0, opacity 0.3) for displays
- `dashedMaterial`: Dotted grey lines for camera tracking

### Label Positioning Formula
```javascript
const vector = position.clone();
vector.project(camera);
const x = (vector.x * 0.5 + 0.5) * window.innerWidth;
const y = (-(vector.y * 0.5) + 0.5) * window.innerHeight;
```

### Wall-Door Creation Pattern
Use `createWallWithDoor()` for walls with openings - creates proper door cutouts rather than overlapping frames.

## Troubleshooting

### Labels not updating position
- Ensure labels are created once with `createLabels()` 
- Only update positions in `updateLabels()` during animation loop

### Elements floating or below floor
- Check y-position calculation: should be relative to `-storeHeight/2`
- Displays: y = -1.5 (half height above floor)
- Person: y = -storeHeight/2 + 0.43

### Tooltip stays visible
- Labels must not be recreated each frame
- Include `tooltip.innerHTML = ''` in mouseleave handler