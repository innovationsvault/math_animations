# Math Animations

Interactive visualizations for mathematical concepts.

## Matrix Multiplication Visualizer

Open `index.html` in a browser to see an interactive step-by-step animation of 4x4 matrix multiplication.

### Features

- **Step-by-step animation**: See exactly how each result cell is calculated
- **Forward/backward navigation**: Move through the animation at your own pace
- **Auto-play**: Let the animation run automatically with adjustable speed
- **Visual highlighting**: Color-coded elements show which values are being multiplied
- **Live formula display**: See the mathematical formula update in real-time

### Usage

1. Open `index.html` in any modern browser
2. Click "Next" to step forward through the animation
3. Click "Previous" to step backward
4. Click "Play" for automatic animation
5. Use the speed slider to adjust animation speed
6. Click "Reset" to generate new random matrices

### Modularization

The `MatrixAnimator` class is self-contained and can be extracted for reuse:

```javascript
// Import or include the MatrixAnimator class
const animator = new MatrixAnimator({
    size: 4,                    // Matrix dimensions (NxN)
    matrixA: [[1,2,3,4], ...],  // Optional: provide custom matrix A
    matrixB: [[5,6,7,8], ...]   // Optional: provide custom matrix B
});
```

To create additional math animations, follow the same pattern:
1. Create a new HTML file
2. Implement an animator class with `init()`, `nextStep()`, `prevStep()`, `reset()` methods
3. Use consistent CSS variables for theming
