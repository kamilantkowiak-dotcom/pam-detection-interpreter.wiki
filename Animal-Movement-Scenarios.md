# Animal Movement Scenarios

## Concept

The simulator generates hypothetical animal movement scenarios based on changes in acoustic bearing over time.

A single bearing pattern may correspond to several different animal trajectories. The purpose of the simulator is to illustrate these possibilities rather than identify the actual movement of an animal.

## Movement models

The application considers several relative movement models:

- **Parallel track** – movement parallel to the tow axis.
- **Perpendicular track** – movement across the tow axis.
- **Oblique track** – movement at an angle to the tow axis.
- **Curved track** – non-linear movement.
- **Straight track with variable speed** – movement along a straight line with changes in relative speed.
- **Constant range hypothesis** – movement maintaining a constant range from the hydrophones.

The number of displayed scenarios depends on their agreement with the reconstructed bearing pattern and, where range is available, the calculated animal speed.

## Relative movement

The displayed trajectories represent animal movement relative to the hydrophone array.

Relative movement does not necessarily indicate the actual swimming direction of an animal. For example, a stationary animal may appear to move astern as the vessel and hydrophones pass its position.

Vessel speed is taken into account when calculating modelled animal speeds.

## Unknown range

When the initial range is unknown, movement scenarios are displayed schematically.

Reversing an identical bearing pattern produces equivalent schematic trajectories with opposite directions of relative movement.

Animal speed is not calculated, and mitigation zones are not displayed.

## Approximate initial range

When an approximate initial range is provided, movement scenarios are scaled using that range.

The application calculates animal speeds consistent with each movement model, taking into account vessel speed and click train duration.

Red tracks indicate a calculated animal speed exceeding 20 m/s. This is a model-specific warning threshold, not a universal biological limit.

## Scenario envelope

The shaded envelope illustrates the spatial extent of the selected movement scenarios.

It does not represent a statistical confidence interval, probability distribution or the complete area in which an animal may be located.

## Port/starboard ambiguity

A linear hydrophone array generally cannot resolve the port/starboard ambiguity from bearing measurements alone.

Mirrored trajectories illustrate the corresponding movement possibilities on the opposite side of the tow axis.

## Practical application

PAM operators can explore how changes in bearing, initial range, vessel speed and click train duration affect hypothetical animal movement.

This provides a visual aid for detection interpretation, training and professional discussion.

All displayed trajectories remain hypothetical and must not be interpreted as confirmed animal tracks.