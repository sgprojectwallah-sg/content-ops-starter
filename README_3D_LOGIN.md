# 3D Animated Login Page

A modern, interactive login page with 3D animation for SGPROJECTWALLAH LIVE SERVERS.

## Features

- **3D Animated Background**: Five rotating cubes with dynamic lighting
- **Glass Morphism Design**: Modern frosted glass effect with backdrop blur
- **Responsive Layout**: Fully responsive on all devices (desktop, tablet, mobile)
- **Interactive Form**: Email and password input with real-time validation
- **Loading Animation**: Smooth loading spinner during authentication
- **Error Handling**: User-friendly error messages
- **Accessibility**: Semantic HTML and proper form labels
- **Performance Optimized**: Efficient Three.js rendering

## Technologies Used

- **React 18+**: UI framework
- **TypeScript**: Type safety
- **Three.js**: 3D graphics and animations
- **CSS3**: Styling with animations and transitions

## Installation

### Prerequisites

```bash
Node.js >= 16.0.0
npm or yarn
```

### Setup

1. Install dependencies:

```bash
npm install three
# or
yarn add three
```

2. If using TypeScript, ensure Three.js types are installed:

```bash
npm install --save-dev @types/three
```

## Usage

### Import and Use

```typescript
import Login3D from './components/Login3D';

function App() {
  return <Login3D />;
}

export default App;
```

### Or Use the Login Page

```typescript
import LoginPage from './pages/LoginPage';

function App() {
  return <LoginPage />;
}

export default App;
```

## Component Structure

### Login3D Component

The main component that handles:
- Three.js scene initialization
- 3D cube animations
- Form state management
- Login submission

**Props**: None (fully self-contained)

**State**:
- `credentials`: User email and password
- `isLoading`: Loading state during submission
- `error`: Error messages

**Methods**:
- `handleInputChange()`: Updates form fields
- `handleSubmit()`: Handles login submission

## Customization

### Change Colors

Edit `Login3D.css` to modify the color scheme:

```css
/* Primary color */
--primary-color: #64c8ff;

/* Background colors */
scene.background = new THREE.Color(0x0a0e27);

/* Card background */
background: rgba(20, 25, 50, 0.85);
```

### Adjust Animation Speed

In `Login3D.tsx`, modify the animation loop:

```typescript
cube.rotation.x += 0.005; // Increase for faster rotation
cube.position.z += Math.sin(...) * 0.005; // Adjust wave movement
```

### Add More Cubes

In `Login3D.tsx`, change the loop count:

```typescript
for (let i = 0; i < 10; i++) { // Increase from 5 to 10
  // Create cube...
}
```

### Change Lighting

Modify the lighting setup in `Login3D.tsx`:

```typescript
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5); // Change intensity
const pointLight = new THREE.PointLight(0xffffff, 1); // Change color/intensity
```

## Performance Optimization

### Mobile Optimization

The component automatically adjusts:
- Renderer pixel ratio based on device
- Canvas size on window resize
- Animation complexity

### Best Practices

1. **Lazy Loading**: Load Three.js only when component mounts
2. **Cleanup**: Proper disposal of Three.js objects in useEffect cleanup
3. **Responsive**: Dynamic canvas sizing for all screen sizes
4. **Error Boundaries**: Wrap component in Error Boundary for production

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Accessibility

- Semantic form elements
- Proper label associations
- Keyboard navigation support
- Color contrast compliant (WCAG AA)
- Disabled state for buttons during loading

## Future Enhancements

- [ ] Add particle system effects
- [ ] Implement scene transitions
- [ ] Add sound effects
- [ ] Custom shape animations
- [ ] Dark/Light theme toggle
- [ ] Multi-language support
- [ ] Two-factor authentication UI
- [ ] Social login buttons

## Troubleshooting

### Three.js Not Rendering

Ensure WebGL is supported:
```typescript
const canvas = document.createElement('canvas');
const gl = canvas.getContext('webgl');
if (!gl) console.error('WebGL not supported');
```

### Performance Issues

- Reduce cube count
- Lower animation frame rate
- Disable shadows
- Use lower quality textures

### Responsive Layout Issues

Ensure container has proper height:
```css
html, body {
  width: 100%;
  height: 100%;
  margin: 0;
  padding: 0;
}
```

## License

MIT License - See LICENSE file for details

## Support

For issues or feature requests, please open an issue on GitHub.

---

**Created for SGPROJECTWALLAH LIVE SERVERS**