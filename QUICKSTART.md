# Quick Start Guide

## 🚀 Get Started in 30 Seconds

### Option 1: Try the Demo (Easiest)
1. Open `demo.html` in your browser
2. Click "Upload Background" and select an image
3. Adjust sliders to align the floor grid
4. Click "Paint Mask" and paint walkable zones
5. Click "Test WASD" to try it out!
6. Click "Export" to download your config + mask

### Option 2: Use in Your React Project
1. Copy `FloorAlignmentTool.jsx` to your project
2. Install dependencies:
   ```bash
   npm install three @react-three/fiber @react-three/drei
   ```
3. Import and use:
   ```jsx
   import FloorAlignmentTool from './FloorAlignmentTool';
   
   function App() {
     return <FloorAlignmentTool />;
   }
   ```

## 📸 Example Workflow

### 1. Upload Background
- Any perspective image works
- Indoor scenes, outdoor scenes, isometric views
- Recommendation: 1920x1080 or higher for best quality

### 2. Align Floor (30 seconds)
- Rotate view with mouse
- Adjust "Position Z" to move floor closer/further
- Adjust "Position Y" to raise/lower floor
- Fine-tune rotation to match perspective lines

### 3. Paint Walkable Zones (1-2 minutes)
- Enable "Paint Mask"
- Click and drag **directly on the 3D floor** to paint
- Use "Paint" mode for walkable areas (white)
- Use "Erase" mode to remove areas (black)
- Adjust brush size (0.5-5.0 units)
- Rotate the view to paint from different angles
- Tip: Paint generously, then erase to refine edges

### 4. Test (30 seconds)
- Enable "Test WASD"
- Capsule spawns on the floor in a walkable zone
- Move around with WASD
- Character should respect painted boundaries
- Adjust mask if needed

### 5. Export
- Downloads 3 files with matching timestamp prefix:
  - `YYYYMMDD_HHMMSS_floor-config.json` (floor transform)
  - `YYYYMMDD_HHMMSS_floor-mask.png` (512x512 walkable zones)
  - `YYYYMMDD_HHMMSS_background.jpg` (original background image)

## 🎮 Use Exported Data in Your Game

See `examples/integration-example.js` for full code, but here's the essence:

```javascript
import { FloorAlignment } from './FloorAlignment';

// Load exported data
const alignment = new FloorAlignment(
  'floor-config.json',
  'mask.png'
);

// Check if position is walkable
if (alignment.isWalkable(x, z)) {
  character.moveTo(x, z);
}

// Clamp movement to walkable areas
const newPos = alignment.clampToWalkable(
  oldX, oldZ,  // previous position
  newX, newZ   // desired position
);
```

## 💡 Pro Tips

### For Best Results:
- Use images with clear perspective lines
- Paint generous walkable zones (20-30px from walls)
- Test frequently during alignment
- Export multiple times as you refine

### Common Use Cases:
- **Isometric games**: Use top-down perspective
- **Side-scrollers with depth**: Align single plane
- **Adventure games**: Multiple rooms = multiple configs
- **Pre-rendered 3D**: Classic Resident Evil style

### Keyboard Shortcuts:
- **Mouse Drag**: Rotate 3D view
- **Mouse Scroll**: Zoom in/out
- **W/A/S/D**: Move test character (in Test Mode)

## 🐛 Troubleshooting

**Can't see the floor?**
- Adjust Position Z slider (move closer)
- Try rotating the view with mouse
- Increase floor size

**Paint mode not working?**
- Upload an image first
- Make sure Paint Mode button is blue/active
- Try clicking multiple times

**Test character can't move in painted areas?**
- Enable "🔍 Debug Mode" to see collision detection
- Green grid shows UV coordinate mapping
- Green spheres = walkable, red spheres = blocked
- Check browser console for coordinate logs
- Verify painted areas (white) match walkable zones
- If mismatch persists, try re-painting the area

**Test character falls through?**
- Paint more walkable zones
- Check mask has white areas
- Verify floor position matches painted zones

**Export downloads blank files?**
- Upload and paint before exporting
- Check browser download permissions

## 📚 Next Steps

1. Read `README.md` for complete documentation
2. Check `examples/integration-example.js` for game integration
3. View `examples/floor-config.json` for export format
4. Experiment with different images and perspectives!
5. Star the repo on [GitHub](https://github.com/MushroomFleet/FloorAligner-JSX) ⭐

## 🎯 Quick Reference

| Feature | Button/Control | Location |
|---------|---------------|----------|
| Upload Image | "Upload Background" | Top of panel |
| Adjust Height | Position Y slider | Control panel |
| Adjust Distance | Position Z slider | Control panel |
| Rotate Floor | Rotation X/Y/Z sliders | Control panel |
| Paint Zones | "🎨 Paint Mask" button | Middle of panel |
| Paint Mode | "✏️ Paint" button | Brush controls |
| Erase Mode | "🗑️ Erase" button | Brush controls |
| Brush Size | Slider (0.5-5.0 units) | Brush controls |
| Test Movement | "🎮 Test WASD" button | Middle of panel |
| Debug Mode | "🔍 Debug Mode" button | Bottom of panel |
| Export Files | "💾 Export" button | Bottom of panel |

---

**Have fun creating 2.5D worlds! 🎨🎮**

Made by [Drift Johnson](https://ko-fi.com/driftjohnson)
