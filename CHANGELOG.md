# Changelog - Floor Alignment Tool v2.0

## Critical Bug Fixes 🐛

### ✅ Raycasting-Based Collision Detection
**Problem:** Player could not move in some painted walkable areas due to coordinate transformation mismatch between painting and collision detection.

**Root Cause:**
- Painting used raycaster UV coordinates directly from mesh intersection
- Collision detection manually calculated UV from matrix transformations
- Floor mesh has -90° X rotation (PlaneGeometry → horizontal plane)
- Manual UV calculation didn't perfectly account for this rotation
- Result: Painted and collision coordinates were slightly misaligned

**Solution:**
- Unified coordinate system: Both painting AND collision now use raycasting
- `isWalkable()` casts ray downward from point → gets intersection.uv
- Guarantees identical UV coordinates for both operations
- Eliminates coordinate transformation errors completely

**Technical Details:**
```javascript
// OLD: Manual coordinate transformation (error-prone)
const localPos = worldPos.applyMatrix4(floorMatrix.invert());
const u = (localPos.x / floorSize) + 0.5;

// NEW: Raycasting (identical to painting)
raycaster.set(rayOrigin, rayDirection);
const intersects = raycaster.intersectObject(floorMesh);
const u = intersects[0].uv.x; // Same UV system as painting!
```

### ✅ Debug Mode
**Added comprehensive debugging tools:**
- UV grid overlay showing coordinate mapping on floor
- Visual collision point markers (green = walkable, red = blocked)
- Console logging for coordinate transformations
- Toggle button: "🔍 Debug Mode"

**Use Cases:**
- Verify painted areas match collision detection
- Diagnose coordinate transformation issues  
- Visual feedback during testing
- Educational tool for understanding UV mapping

### ✅ Test Capsule Spawning
**Problem:** Capsule spawned at world origin (0, 1, 0), floating in space and unable to move.

**Solution:**
- Capsule now spawns **on the floor plane** at a walkable position
- Uses spiral search algorithm to find valid spawn point in mask
- Converts UV coordinates to world position accounting for floor transform
- Falls back to floor center if no walkable zone found
- Positioned at floor Y + 0.8 (capsule base on surface)

### ✅ Complete Export Package
**Problem:** Only exported JSON and mask, missing the background image.

**Solution:**
- Now exports **3 files** with matching timestamp prefix:
  1. `YYYYMMDD_HHMMSS_floor-config.json`
  2. `YYYYMMDD_HHMMSS_floor-mask.png`
  3. `YYYYMMDD_HHMMSS_background.jpg/.png`
- Preserves original image format (.jpg, .png, .webp, etc.)
- All files bundled together for easy scene management
- Export button shows "✓ Exported 3 Files!" confirmation

## Major Updates ✨

### 1. ✏️ Paint/Erase Toggle Mode
- Added **"✏️ Paint"** button to add walkable zones (white)
- Added **"🗑️ Erase"** button to remove walkable zones (black)
- Easy editing workflow: paint broadly, then erase to refine
- Both modes use the same adjustable brush

### 2. 🎯 3D Floor-Based Painting
**COMPLETE REDESIGN** - The mask is now painted directly on the 3D floor plane!

#### Old System (Screen-based):
- ❌ Painted on 2D screen overlay
- ❌ Mask matched screen dimensions
- ❌ Didn't account for floor rotation/position
- ❌ Difficult to align with 3D space

#### New System (Floor-based):
- ✅ Paint directly on 3D floor using raycasting
- ✅ 512x512 texture UV-mapped to floor
- ✅ Fully respects floor rotation and position
- ✅ Click and drag on the actual floor plane
- ✅ Rotate view to paint from any angle
- ✅ True 3D walkable zone definition

### 3. 📦 Timestamp-Prefixed Exports
All exports now use matching timestamp prefixes:
- `20250116_143022_floor-config.json`
- `20250116_143022_floor-mask.png`

This makes it easy to:
- Match configuration with mask files
- Organize multiple scene exports
- Track versions chronologically

### 4. 🎨 Enhanced Brush System
- Brush size now in **world units** (0.5-5.0)
- Scales proportionally with floor size
- More intuitive than pixel-based sizing
- Works consistently at any camera angle

## Technical Improvements

### Spawn Position Algorithm
```javascript
function findWalkableSpawnPosition() {
  // Try center first
  if (isMaskWalkableAtUV(0.5, 0.5)) {
    return uvToWorldPosition(0.5, 0.5);
  }

  // Spiral search outward
  for (let radius = 0.1; radius <= 0.4; radius += 0.05) {
    for (let i = 0; i < 64; i++) {
      const angle = (i / 64) * Math.PI * 2;
      const u = 0.5 + Math.cos(angle) * radius;
      const v = 0.5 + Math.sin(angle) * radius;
      
      if (isMaskWalkableAtUV(u, v)) {
        return uvToWorldPosition(u, v);
      }
    }
  }
  
  return null; // No walkable zone found
}

function uvToWorldPosition(u, v) {
  // Convert UV to floor-local coordinates
  const localX = (u - 0.5) * floorSize;
  const localZ = (v - 0.5) * floorSize;
  
  // Transform to world space using floor matrix
  const worldPos = new THREE.Vector3(localX, 0, localZ);
  worldPos.applyMatrix4(floorMatrix);
  
  return worldPos;
}
```

### Background Image Export
```javascript
// Store file extension on upload
const ext = file.name.substring(file.name.lastIndexOf('.') + 1);
state.backgroundFileExtension = ext;

// Export with original format
fetch(state.backgroundImage)
  .then(res => res.blob())
  .then(blob => {
    downloadFile(blob, `${timestamp}_background.${ext}`);
  });
```

### Raycasting System
```javascript
// Mouse intersects with 3D floor plane
raycaster.setFromCamera(mouse, camera);
const intersects = raycaster.intersectObject(floorMesh);

// Paint at intersection UV coordinates
const uv = intersects[0].uv;
const x = uv.x * maskCanvas.width;
const y = (1 - uv.y) * maskCanvas.height;
```

### UV-Based Collision Detection
```javascript
// Convert world position to floor-local UV coordinates
const localPoint = worldPoint.applyMatrix4(floorMatrix.invert());
const u = (localPoint.x / floorSize) + 0.5;
const v = (localPoint.z / floorSize) + 0.5;

// Sample mask texture at UV position
const pixel = maskContext.getImageData(u * 512, v * 512, 1, 1);
const isWalkable = pixel.data[0] > 128;
```

### Floor Texture
- Mask displayed directly on floor as texture
- 512x512 resolution (configurable)
- CanvasTexture updates in real-time
- Opacity: 0.8 for visibility while editing

## Workflow Changes

### Before (v1.0):
1. Upload background
2. Align floor
3. Paint on screen overlay
4. Export

### After (v2.0):
1. Upload background
2. Align floor
3. **Toggle Paint/Erase modes**
4. **Paint directly on 3D floor**
5. **Rotate view to paint from different angles**
6. Export with **timestamp prefixes**

## Files Updated

- ✅ `demo-standalone.html` - Complete rewrite with 3D painting
- ✅ `README.md` - Updated documentation
- ✅ `QUICKSTART.md` - Updated workflow guide
- ✅ `examples/integration-example.js` - UV-based collision detection
- ✅ `examples/floor-config.json` - Added maskResolution field

## Benefits

### For Testing:
- ✅ Test capsule spawns correctly on floor
- ✅ Immediate playable testing experience
- ✅ No manual repositioning needed
- ✅ Spawns in valid walkable zones automatically

### For Workflow:
- 📦 Complete export package (3 files)
- 🎯 All assets bundled with matching timestamp
- 🗂️ Easy project organization
- 🔄 No need to keep track of background separately

### For Artists/Designers:
- 🎨 Natural 3D painting workflow
- ✏️ Easy to edit and refine zones
- 👁️ Visual feedback on actual floor
- 🔄 Can rotate to paint hard-to-reach areas

### For Developers:
- 📐 True 3D space collision detection
- 🎯 Proper UV mapping to floor plane
- 🔧 Easy to integrate (UV-based system)
- 📦 Organized exports with timestamps

### For Game Projects:
- 🎮 Accurate walkable zones in 3D
- 🏃 Character movement respects floor transform
- 🗺️ Multiple scenes with version control
- ⚡ Efficient 512x512 mask lookup

## Migration Guide

If you were using v1.0, here's what changed:

### Old Export Format:
```json
{
  "imageSize": { "width": 1920, "height": 1080 }
  // mask.png was 1920x1080
}
```

### New Export Format:
```json
{
  "imageSize": { "width": 1920, "height": 1080 },
  "maskResolution": 512
  // YYYYMMDD_HHMMSS_floor-mask.png is 512x512
}
```

### Updated Collision Detection:
Replace screen-space projection with UV-based checking:
```javascript
// OLD: Screen-space (deprecated)
const screenX = centerX + worldX * scale;
const screenY = centerY + worldZ * scale;

// NEW: UV-space (recommended)
const floorLocal = worldPos.applyMatrix4(floorMatrix.invert());
const u = (floorLocal.x / floorSize) + 0.5;
const v = (floorLocal.z / floorSize) + 0.5;
```

## What's Next?

Planned features for future versions:
- [ ] Multi-floor support (stacked floors)
- [ ] Elevation zones (different walkable heights)
- [ ] Import existing mask files
- [ ] Higher resolution mask options (1024x1024, 2048x2048)
- [ ] Gradient masks (speed zones, damage areas)
- [ ] Brush presets (circle, square, line)
- [ ] Undo/redo stack

---

**Version 2.0 is a complete overhaul of the mask system!** 🎉

The new 3D floor-based painting makes this tool production-ready for real 2.5D game development.
