# Range and Mitigation Zones

## Range from the hydrophone array

The application provides two range modes.

### Unknown range

When the initial range is unknown, movement scenarios are displayed schematically.

Animal speed is not calculated, and mitigation zones are hidden on both maps.

Where the bearing pattern permits, the application provides an estimated initial range under a stationary source assumption. This estimate is displayed for information only.

### Approximate initial range

Enter the approximate horizontal range from the hydrophone array to the acoustic source at the beginning of the click train.

The application uses this value to scale the hypothetical movement scenarios and calculate modelled animal speeds.

The initial range may be obtained from PAMGuard localisation tools or other available observations, subject to their limitations.

## Tow geometry

The application uses two independently adjustable parameters:

- Hydrophone array centre layback from the stern.
- Airgun array centre layback from the stern.

Changing these parameters affects the position of the movement scenarios relative to the vessel and airgun array, but does not change their geometry relative to the hydrophones.

The model assumes constant laybacks along a common tow axis.

## Range from the airgun array

When the initial hydrophone range and tow geometry are available, the application calculates the approximate initial horizontal range from the centre of the airgun array.

An illustrative range interval is also calculated using the initial bearing spread.

This interval is not a statistical confidence interval and does not account for all sources of measurement uncertainty.

## Mitigation zones

The application supports three configurable mitigation zones centred on the airgun array.

Zone dimensions are entered as **radii in metres**, consistent with PAMGuard terminology.

For example, a mitigation radius of 500 m represents a circular zone with a diameter of 1,000 m.

Mitigation zones are displayed only when:

- An approximate initial range is provided.
- Hydrophone and airgun laybacks are known.
- The corresponding zone is enabled.

## Operational limitations

The displayed movement scenarios and mitigation zones provide a visual aid for interpreting acoustic detections.

They do not establish whether an animal is actually inside or outside a mitigation zone.

Operational decisions must follow the applicable project-specific mitigation procedures and be based on verified observations, PAMGuard data and professional operator judgement.

## Related documentation

- [[Mathematical Foundations]]
- [[Animal Movement Scenarios]]
- [[User Guide]]

Official PAMGuard documentation:

https://www.pamguard.org/