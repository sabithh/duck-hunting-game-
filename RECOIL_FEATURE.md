# Recoil/Screen Shake Effect

## Feature Added
Implemented a screen shake effect that triggers when the player shoots, simulating gun recoil for a more satisfying and impactful shooting experience.

## Implementation Details

### 1. Shake State Variables
Added to game object:
```javascript
shakeX: 0,
shakeY: 0,
shakeIntensity: 0,
```

### 2. Trigger on Shoot
When the player shoots, a shake is triggered:
```javascript
shoot() {
    // ... existing code ...
    
    // Trigger recoil shake effect
    this.shakeIntensity = 15; // Strong shake on shoot
    this.shakeX = (Math.random() - 0.5) * this.shakeIntensity;
    this.shakeY = (Math.random() - 0.5) * this.shakeIntensity;
}
```

### 3. Smooth Decay Animation
The shake gradually reduces over time in the update loop:
```javascript
update() {
    // ... existing code ...
    
    // Update recoil shake effect (decay over time)
    if (this.shakeIntensity > 0) {
        this.shakeIntensity *= 0.85; // Decay shake (15% reduction per frame)
        this.shakeX = (Math.random() - 0.5) * this.shakeIntensity;
        this.shakeY = (Math.random() - 0.5) * this.shakeIntensity;
        
        // Stop shaking when intensity is very low
        if (this.shakeIntensity < 0.5) {
            this.shakeIntensity = 0;
            this.shakeX = 0;
            this.shakeY = 0;
        }
    }
}
```

### 4. Apply Shake to Canvas
The shake is applied to all game rendering using canvas translation:
```javascript
draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // Apply recoil shake effect
    ctx.save();
    ctx.translate(this.shakeX, this.shakeY);
    
    // ... draw all game elements (clouds, grass, ducks, effects, crosshair) ...
    
    // Restore canvas after shake effect
    ctx.restore();
}
```

## How It Works

1. **Shoot trigger**: When player closes fist and shoots, `shakeIntensity` is set to 15
2. **Random offset**: Screen shakes in random x/y directions within the intensity range
3. **Smooth decay**: Each frame, intensity reduces by 15% (multiplied by 0.85)
4. **Visual effect**: Canvas is translated, making everything on screen shake
5. **Auto-stop**: When intensity drops below 0.5, shake stops completely

## Visual Impact

- **Initial shake**: Strong 15-pixel radius shake
- **Duration**: ~200-300ms (decays naturally)
- **Feel**: Quick, punchy recoil that feels satisfying
- **Direction**: Random each frame for realistic shake effect

## Benefits

✅ **More satisfying** - Shooting feels impactful with visual feedback  
✅ **Arcade feel** - Classic game feel with screen shake  
✅ **Natural decay** - Smooth animation that doesn't feel jarring  
✅ **Performant** - Simple canvas translation, no performance cost  
✅ **Universal** - Affects all game elements uniformly

## Tuning Parameters

You can adjust these values in the code:

- **Initial intensity**: `this.shakeIntensity = 15;` (higher = stronger shake)
- **Decay rate**: `this.shakeIntensity *= 0.85;` (lower = longer shake)
- **Stop threshold**: `if (this.shakeIntensity < 0.5)` (higher = longer minimum shake)

Current settings provide a quick, punchy recoil perfect for arcade shooting!
