# Selected Code Samples — Spatial Polyurethane Foam 3D Printing

**Project:** Beyond the Layer — Spatial 3D Printing, ETH Zürich

## Purpose
These code samples illustrate how geometric and fabrication constraints were encoded in a computational workflow for spatial robotic printing with reactive polyurethane foam. They are selected, not independently runnable scripts or a complete robotic control package.


## Sample 01 — [Spatial Frame Orientation](./01_spatial_frame_orientation_excerpt.py)

- **Input:** Ordered print points, path segments, initial frames, and orientation constraints.
- **Processing:** Align tool frames to path geometry, enforce downward orientation constraints, and interpolate frame transitions.
- **Output:** Updated tool frames and inserted intermediate print points.
- **Fabrication relevance:** Generates constrained robot orientations and smoother frame transitions for spatial extrusion.

### Key functions

- `align_frames_z_to_segments`: Orient tool Z-axes opposite local path segments; use world-down for near-printbed horizontal segments.
- `orient_frames_down`: Keep tool Z-axes downward and at least a specified angle from the XY plane.
- `interpolate_frames`: Insert intermediate targets when rotation or spacing exceeds thresholds, using quaternion interpolation for orientation.


## Sample 02 — [Geometry-Informed Velocity Assignment](./02_velocity_assignment_excerpt.py)

- **Input:** Ordered print points, movement direction, inclination, layer height, and velocity thresholds.
- **Processing:** Assign direction- and inclination-dependent velocities, then reduce velocity where geometric support is limited.
- **Output:** Per-point velocities stored in the print path.
- **Fabrication relevance:** Converts experimental process observations into predefined velocity rules for polyurethane deposition.

### Key functions

- `assign_velocity_by_movement`: Classify upward, downward, and near-horizontal segments; assign velocities from inclination and configurable ranges.
- `adjust_velocity_by_cantilever`: Reduce printing velocity where no sufficiently close supporting point is found in a preceding layer.
- `_support_distance_xy`:Estimate support by the nearest XY distance to previously deposited points approximately one layer below.

## Scope and attribution
These are **selected class-method excerpts**, not standalone executable scripts or a complete robot controller. They depend on the larger Rhino/Grasshopper–Python workflow, COMPAS geometry, and custom `PrintPath` / `PrintPoint` structures. They do not implement real-time sensing, closed-loop control, structural verification, or full robot collision checking.
The methods shown were developed by Yu-Syuan Li for a jointly authored ETH MAS thesis. Robotic experiments and architectural-scale fabrication were collaborative; material development was led by Sika.
