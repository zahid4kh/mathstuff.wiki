# Release Notes

## Version 1.1.0

Released: May 2025

### New Features

#### Physics Package
- Added dynamics calculations:
    - Force, weight, and frictional force
    - Momentum and impulse
    - Centripetal force and gravitational force
    - Escape velocity

- Added kinematics calculations:
    - Velocity, displacement, and acceleration
    - Projectile motion (time of flight, max height, range)
    - Angular motion

- Added work, energy, and power calculations:
    - Work done
    - Kinetic and potential energy
    - Power
    - Total mechanical energy

#### Rectangle Package
- Added golden rectangle functions:
    - `isGoldenRect`: Check if a rectangle has golden ratio proportions
    - `makeRectGolden`: Calculate the other side length to create a golden rectangle

### Improvements
- Refined documentation with KDoc comments
- Package reorganization for better structure
- Downgraded minimum Kotlin version to 2.1.0 for improved compatibility

## Versions before 1.1.0

Core functionality:

- Basic arithmetic functions (mean, median, mode)
- 2D shapes (circle, rectangle, square, triangle)
- 3D shapes (cube, cuboid, sphere, cylinder, cone)
- Coordinate geometry (distance, midpoint, line equations)
- Vector operations (addition, subtraction, dot/cross product)