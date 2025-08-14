# Interactive Fidget Photo

An interactive photo viewer with physics-based animations that behaves like a digital fidget spinner. The photo is elastically tethered to the center of the screen and responds to touch, mouse, and device motion interactions.

---

## ✨ Features

### Core Interactions
- **Elastic Tethering** – Photo springs back to center when released
- **Fidget Spinner Physics** – Spin the photo with circular swipe gestures
- **Smooth Animations** – 60fps physics simulation with realistic momentum
- **Device Shake Detection** – Shake your phone to make the photo bounce and spin

### Viewing Modes
- **Interactive Mode** – Drag, spin, and play with the photo
- **Lightbox Mode** – View full-size image with download option  
  - **Double-tap** anywhere on the photo (mobile/desktop)  
  - **Two-finger tap** on mobile devices  
  - **Double-click** on desktop

### Visual Effects
- **Gradient Background** – Animated oil-on-water effect with blur
- **Dark/Light Mode** – Automatic theme based on system preferences
- **Smooth Transitions** – Elegant fade-in on load with initial tilt animation

---

## 🎮 Controls

### Desktop
- **Click & Drag** – Move the photo around
- **Circular Motion** – Create spin while dragging
- **Double-click** – Open full-size view
- **ESC or Click Outside** – Close lightbox

### Mobile
- **Touch & Drag** – Move the photo
- **Swipe in Circles** – Spin like a fidget spinner
- **Quick Flick** – Amplified spin velocity
- **Double-tap** – Open full-size view
- **Two-finger tap** – Alternative way to open lightbox
- **Shake Device** – Random physics impulse

---

## 🚀 Quick Start

1. Clone or download the HTML file.
2. Replace the placeholder image URLs with your own:
   ```html
   <img src="your-image-url.jpg" alt="Interactive photo" />
   ```
3. Open in any modern web browser.  
   _No dependencies or build process required!_

---

## 🛠️ Technical Details

### Physics Engine
- **Spring Constant:** `0.05` (elastic force)
- **Linear Damping:** `0.93` (movement friction)
- **Rotational Damping:** `0.985` (spin friction)
- **Shake Threshold:** `15` (accelerometer sensitivity)

### Browser Support
✅ Chrome/Edge (Desktop & Mobile)  
✅ Firefox (Desktop & Mobile)  
✅ Safari (Desktop & Mobile)  
✅ iOS Safari (with motion permission prompt)

### Features Used
- CSS Custom Properties for theming
- CSS Grid & Flexbox for layout
- Touch Events API for mobile interaction
- DeviceMotion API for shake detection
- `requestAnimationFrame` for smooth animation
- CSS `backdrop-filter` for blur effects

---

## 📝 Customization

### Adjust Physics
Modify these constants in the JavaScript section:
```javascript
const SPRING = 0.05;        // Elastic strength (higher = snappier)
const DAMPING = 0.93;       // Movement friction (lower = more slidey)
const ROT_DAMPING = 0.985;  // Spin friction (higher = longer spins)
```

### Change Colors
Update CSS custom properties in `:root`:
```css
--gold: 212 175 55;
--maroon: 128 0 32;
--purple: 128 0 128;
--navy: 44 54 78;
```

### Image Aspect Ratio
Modify the `.photo-wrap` aspect ratio:
```css
aspect-ratio: 4 / 3; /* Change to match your image */
```

---

## 📱 Mobile Considerations
- **iOS 13+**: Automatically requests motion permission for shake detection
- **Touch-action**: Disabled to prevent scrolling conflicts
- **Viewport**: Locked to prevent zooming during interaction
- **Performance**: Hardware-accelerated transforms for smooth 60fps

---

## 🎨 Design Philosophy
This project combines playful interaction with practical functionality. The photo behaves like a physical object with weight and momentum, creating a satisfying tactile experience even on touchscreens. The elastic tethering ensures the photo always returns home, while the spin mechanics reward experimentation with different gestures.

---

## 📄 License
Free to use and modify for personal and commercial projects.

---

## 🤝 Contributing
Feel free to fork, modify, and submit pull requests. Some ideas for enhancement:
- Multiple photos in a gallery  
- Adjustable physics settings UI  
- Sound effects for interactions  
- Particle effects on shake  
- Pinch-to-zoom in lightbox mode  
- Social sharing buttons

---

## 🐛 Known Issues
- On some Android devices, the shake detection may need calibration
- iOS requires user interaction before shake detection can be enabled
- Very rapid spinning may occasionally cause the photo to “stick” (refresh to reset)

---

## 💡 Tips
- Try quick flick gestures for maximum spin  
- Combine drag and spin for complex movements  
- Shake intensity affects bounce magnitude  
- The photo has a slight “resting tilt” for visual interest  
- Double-tap works anywhere on the photo, not just the center

---

Made with ❤️ and physics
