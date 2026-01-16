# Floor Alignment Tool

A professional React component for aligning 3D floor planes to 2D background images, enabling 2.5D perspective mapping for games and interactive experiences.

![Floor Alignment Tool](https://img.shields.io/badge/Three.js-000000?style=flat&logo=three.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Drei](https://img.shields.io/badge/React_Three_Drei-FF6B6B?style=flat)

## Overview

This tool allows game developers and designers to:
1. **Upload a background image** with perspective
2. **Align a 3D floor plane** to match the perspective in the image
3. **Paint walkable zones** on a mask canvas
4. **Test character movement** with WASD controls
5. **Export configuration** as JSON + PNG mask

Perfect for creating 2.5D games where 3D characters move on planes aligned to 2D backgrounds (think classic isometric or pre-rendered 3D games).

## Features

### 🎨 Background Image Upload
- Full-screen background support
- Maintains aspect ratio
- Any image format (PNG, JPG, WebP, etc.)

### 🔧 Floor Alignment Controls
- **Position Y**: Adjust floor height (-10 to 10)
- **Position Z**: Adjust floor distance (-20 to 20)
- **Rotation X/Y/Z**: Full 3-axis rotation (-π to π)
- **Floor Size**: Adjustable from 5 to 50 units
- **Real-time preview** with grid overlay

### 🖌️ Mask Painting System
- **Paint on 3D floor plane** using raycasting
- **Paint/Erase toggle** for editing walkable zones
- Adjustable brush size (0.5-5.0 world units)
- Visual feedback with texture overlay on floor
- Mask stored as 512x512 texture on floor
- White pixels = walkable, black pixels = blocked

### 🎮 Test Mode
- Spawn a test capsule character
- WASD movement controls
- **Raycasting-based collision detection** (exact same system as painting)
- Capsule spawns on floor in walkable zone
- Real-time walkability validation

### 🔍 Debug Mode
- Toggle with "🔍 Debug Mode" button
- **UV Grid Overlay**: Shows coordinate mapping on floor
- **Visual Collision Markers**: 
  - Green spheres = walkable collision points
  - Red spheres = blocked collision points
- **Console Logging**: Detailed coordinate transformation data
- Helps diagnose painting vs. collision mismatches

### 💾 Export Functionality
Exports three files with matching timestamp:
1. **YYYYMMDD_HHMMSS_floor-config.json** - Floor transform data
2. **YYYYMMDD_HHMMSS_floor-mask.png** - Walkable zone mask (512x512)
3. **YYYYMMDD_HHMMSS_background.jpg/.png** - Original background image

## Installation

### Using the JSX Component

```bash
npm install react react-dom three @react-three/fiber @react-three/drei
```

Import the component:
```jsx
import FloorAlignmentTool from './FloorAlignmentTool';

function App() {
  return <FloorAlignmentTool />;
}
```

### Using the Standalone Demo

Simply open `demo.html` in a modern browser. All dependencies are loaded from CDN.

## Usage Workflow

### Step 1: Upload Background
1. Click "Upload Background" button
2. Select an image with perspective (e.g., a room, hallway, outdoor scene)
3. Image becomes the full-screen background

### Step 2: Align Floor Plane
1. Use mouse to rotate the 3D view (OrbitControls)
2. Adjust sliders to position and rotate the floor plane:
   - **Position Y**: Move floor up/down
   - **Position Z**: Move floor forward/back
   - **Rotation X/Y/Z**: Tilt floor to match perspective
3. The blue grid helps visualize the floor plane alignment

### Step 3: Paint Walkable Zones
1. Click "🎨 Paint Mask" button
2. Floor becomes paintable with mask texture visible
3. Use "✏️ Paint" mode to add walkable areas (white)
4. Use "🗑️ Erase" mode to remove areas (black)
5. Click and drag directly on the 3D floor to paint
6. Adjust brush size as needed (world units)
7. Rotate view to paint from different angles

### Step 4: Test Movement
1. Click "🎮 Test WASD" button
2. A red capsule spawns in the scene
3. Use W/A/S/D keys to move
4. Capsule will collide with mask boundaries

### Step 5: Export
1. Click "💾 Export Config + Mask"
2. Downloads 3 files (with timestamp prefix):
   - `YYYYMMDD_HHMMSS_floor-config.json` - Floor transform data
   - `YYYYMMDD_HHMMSS_floor-mask.png` - Walkable zone mask (512x512)
   - `YYYYMMDD_HHMMSS_background.jpg` - Background image

## Exported Data Format

### Filenames
All three files use the same timestamp prefix for easy matching:
- `20250116_143022_floor-config.json`
- `20250116_143022_floor-mask.png`
- `20250116_143022_background.jpg`

### floor-config.json
```json
{
  "floorPosition": [0, 0, 5],
  "floorRotation": [0.5, 0, 0],
  "floorSize": 20,
  "imageSize": {
    "width": 1920,
    "height": 1080
  },
  "maskResolution": 512,
  "timestamp": "2025-01-16T14:30:22.000Z"
}
```

### floor-mask.png
- Binary image (black/white)
- Resolution: 512x512 pixels
- White pixels = walkable
- Black pixels = non-walkable
- UV-mapped to floor plane

### background.jpg/.png
- Original uploaded background image
- Preserved at original resolution
- File extension matches uploaded file (.jpg, .png, .webp, etc.)

## Integration Example

Use exported data in your game:

```javascript
// Load configuration
const config = await fetch('floor-config.json').then(r => r.json());
const maskTexture = new THREE.TextureLoader().load('mask.png');

// Apply floor transform
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(config.floorSize, config.floorSize),
  new THREE.MeshBasicMaterial({ map: backgroundTexture })
);
floor.position.set(...config.floorPosition);
floor.rotation.set(...config.floorRotation);

// Check walkability
function isWalkable(x, z) {
  // Convert world coords to mask UV coords
  const u = (x / config.floorSize + 0.5);
  const v = (z / config.floorSize + 0.5);
  
  // Sample mask texture
  const pixel = maskTexture.image.data[
    Math.floor(v * config.imageSize.height) * config.imageSize.width +
    Math.floor(u * config.imageSize.width)
  ];
  
  return pixel > 128; // White = walkable
}
```

## Technical Details

### Dependencies
- **React 18+**: UI framework
- **Three.js**: 3D rendering engine
- **@react-three/fiber**: React renderer for Three.js
- **@react-three/drei**: Three.js helpers (OrbitControls, Grid)

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Performance Considerations
- Canvas overlay uses native `<canvas>` API for painting
- Mask collision detection samples 5x5 pixel area
- Three.js scene renders at 60 FPS
- OrbitControls uses damping for smooth rotation

## Keyboard Controls

| Key | Action |
|-----|--------|
| W | Move forward (Test Mode) |
| A | Move left (Test Mode) |
| S | Move backward (Test Mode) |
| D | Move right (Test Mode) |
| Mouse Drag | Rotate 3D view (when not painting) or Paint on floor (Paint Mode) |
| Mouse Scroll | Zoom in/out |
| Left Click | Paint/Erase on floor (Paint Mode) |

## UI Controls

### Control Panel (Right Side)
- **Upload Background**: File input for background image
- **Position Y**: Slider for floor height
- **Position Z**: Slider for floor distance
- **Rotation X/Y/Z**: Sliders for 3-axis rotation
- **Floor Size**: Slider for floor plane size
- **Paint Mask**: Toggle paint mode
- **Test WASD**: Toggle test mode with capsule
- **Brush Size**: Adjust paint brush (when painting)
- **Export**: Download config + mask

### Visual Feedback
- Blue grid overlay shows floor plane
- Semi-transparent blue plane shows floor surface
- Red capsule in test mode
- Crosshair cursor in paint mode
- Real-time slider values

## Customization

### Changing Colors
Edit the style variables in the component:

```jsx
// Floor color
<meshBasicMaterial color="#4a9eff" />

// Capsule color
<meshStandardMaterial color="#ff6b6b" />

// UI accent color
const accentColor = '#4a9eff';
```

### Adjusting Grid
Modify Grid component props:

```jsx
<Grid
  cellSize={1}        // Cell size
  sectionSize={5}     // Section size
  cellColor="#ffffff" // Cell lines
  sectionColor="#4a9eff" // Section lines
/>
```

### Custom Capsule Geometry
Replace the capsule with any mesh:

```jsx
// Current capsule
<capsuleGeometry args={[0.3, 1, 8, 16]} />

// Custom character mesh
<primitive object={characterModel} />
```

## Troubleshooting

### Issue: Floor not visible
- Check that image is uploaded
- Adjust Position Y and Z sliders
- Try rotating the view with mouse

### Issue: Paint mode not working
- Ensure Paint Mask button is active (blue)
- Check that image is uploaded first
- Try adjusting brush size

### Issue: Test capsule falling through
- Paint more walkable zones (white areas)
- Check mask export to verify painted areas
- Adjust floor position to match painted zones

### Issue: WASD not moving capsule
- Ensure Test Mode is active (blue button)
- Click on the 3D viewport to focus
- Check browser console for errors

### Issue: Capsule can't move in painted walkable areas
- **Enable "Debug Collision Detection"** checkbox in test controls
- Watch for collision markers:
  - **Green spheres** = walkable zones detected correctly
  - **Red spheres** = blocked zones (should not appear in painted white areas)
- If markers don't match painted areas:
  - Don't adjust floor after painting (paint AFTER aligning)
  - Repaint walkable zones
  - See detailed guide below
- Check browser console for UV coordinate logs

**📖 For comprehensive collision detection troubleshooting, see [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)**

## Roadmap

Future enhancements:
- [ ] Multi-floor support (multiple planes)
- [ ] Undo/redo for mask painting
- [ ] Import existing mask
- [ ] 3D character preview (instead of capsule)
- [ ] Advanced collision shapes
- [ ] Animated sprite billboard support
- [ ] Shadow map alignment
- [ ] Perspective camera matching
- [ ] Multi-layer mask (elevation zones)

## License

MIT License - See LICENSE file for details

## Credits

Built with:
- [Three.js](https://threejs.org/) - 3D library
- [React Three Fiber](https://docs.pmnd.rs/react-three-fiber) - React renderer for Three.js
- [Drei](https://github.com/pmndrs/drei) - Three.js helpers
- [React](https://react.dev/) - UI framework

## Support

For issues, questions, or contributions:
- Open an issue on [GitHub](https://github.com/MushroomFleet/FloorAligner-JSX/issues)
- Submit a pull request
- Star the repo if you find it useful!

---

**Happy Mapping! 🎮🎨**

## 📚 Citation
### Academic Citation
If you use this codebase in your research or project, please cite:
```bibtex
@software{floor_aligner_jsx,
  title = {FloorAligner-JSX: 2.5D Perspective Floor Alignment Tool},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/FloorAligner-JSX},
  version = {2.0.0}
}
```
### Donate:
[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
