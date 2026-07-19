Airshow — OpenGL Graphical Simulation
A 3D graphical simulation of an airshow built using C and OpenGL (GLUT). 
Multiple planes fly in formation over a landscape with a bridge, clouds, 
and colored smoke trails.
Features
- Real-time 3D rendering with OpenGL/GLUT
- Multiple animated aircraft with colored smoke trails
- Interactive camera and plane movement controls
- Menu system with Help and Introduction screens
Controls
- **Left click** — start rotational animation
- **Right click** — stop rotational animation
- **U** — move up
- **D** — move down
- **P** — pause
- **S** — start
- **R** — reset
- **Q** — quit
Requirements
- macOS: Xcode Command Line Tools (`xcode-select --install`)
- Windows/Linux: freeglut / OpenGL development libraries
 Build & Run (macOS)
\`\`\`bash
clang -Wno-deprecated-declarations air.cpp -o airshow -framework GLUT -framework OpenGL
./airshow
\`\`\`
Author
Deepthi
