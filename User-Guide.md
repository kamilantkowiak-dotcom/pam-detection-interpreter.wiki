<html>
<body>
<!--StartFragment--><h1><span>User Guide</span></h1><h2><span>1. Getting started</span></h2><p><span>PAM Detection Interpreter is an interactive simulator that allows PAM operators to reproduce acoustic detection patterns observed in PAMGuard, explore hypothetical animal movement and generate written detection summaries.</span></p><p><span>The application can also be used to create synthetic detections for training purposes and to explore how different parameters affect movement scenarios.</span></p><p><a href="https://kamilantkowiak-dotcom.github.io/pam-detection-interpreter/"><span>Launch PAM Detection Interpreter</span></a></p><p><a href="https://github.com/kamilantkowiak-dotcom/pam-detection-interpreter/blob/main/index.html"><span>Download for offline use</span></a></p><p><span>To use the application offline, select </span><strong><span>Download raw file</span></strong><span>, save the HTML file and open it in your web browser. No installation is required.</span></p><h2><span>2. Vessel and airgun settings</span></h2><p><span>Enter the operational parameters:</span></p><ul><li><p><strong><span>Vessel Speed</span></strong><span> – vessel speed in knots.</span></p></li><li><p><strong><span>Shot Interval</span></strong><span> – time between airgun shots in seconds.</span></p></li><li><p><strong><span>First shot</span></strong><span> – position of the first shot on the time axis.</span></p></li></ul><p><span>Shot spacing and vessel displacement are calculated automatically.</span></p><p><span>Background detections and interference can be adjusted to reproduce the general appearance of the PAMGuard display.</span></p><h2><span>3. Bearing/Time</span></h2><p><span>Select a representative click train in PAMGuard.</span></p><p><span>Choose a similar pattern from the pattern library or create your own by dragging the five orange control points.</span></p><p><span>Adjust:</span></p><ul><li><p><span>Time scale</span></p></li><li><p><span>Click Train Duration</span></p></li><li><p><span>Bearing spread</span></p></li><li><p><span>Click dot density</span></p></li></ul><p><span>The bearing is measured relative to the tow axis:</span></p>
Bearing | Direction
-- | --
0° | Ahead
90° | Abeam
180° | Astern

<p><span>The objective is to reproduce the overall bearing pattern, duration and spread rather than the position of every individual click.</span></p><p><span>Click dot density is used for visualisation only.</span></p><h2><span>4. Amplitude/Time</span></h2><p><span>Amplitude analysis is optional.</span></p><p><span>Enable </span><strong><span>Show Amplitude/Time display</span></strong><span> and </span><strong><span>Analyse amplitude</span></strong><span>.</span></p><p><span>Select an amplitude pattern and adjust the orange control points to reproduce the click amplitudes observed in PAMGuard.</span></p><p><span>Set the upper and lower click amplitude limits. If background detection levels are available, enable the background comparison and enter:</span></p><ul><li><p><span>Typical background level</span></p></li><li><p><span>Upper background limit</span></p></li><li><p><span>Lower background limit</span></p></li></ul><p><span>The application calculates the difference between click amplitudes and the selected background reference levels.</span></p><p><span>Amplitude and bearing have independent time settings and display scales.</span></p><p><span>Amplitude is not used to calculate range or animal movement.</span></p><h2><span>5. Hydrophone and airgun positions</span></h2><p><span>Enter the laybacks measured from the stern of the vessel:</span></p><ul><li><p><span>Hydrophone array centre layback</span></p></li><li><p><span>Airgun array centre layback</span></p></li></ul><p><span>If the tow geometry is unknown, disable </span><strong><span>Hydrophone and airgun laybacks known</span></strong><span>.</span></p><p><span>Enter the mitigation zone radii in metres according to the requirements of the project.</span></p><h2><span>6. Animal range from hydrophones</span></h2><p><span>Two range modes are available.</span></p><h3><span>Unknown range</span></h3><p><span>Use this option when the animal range cannot be reliably estimated.</span></p><p><span>The displayed tracks are schematic. Mitigation zones are hidden, and animal speed is not calculated.</span></p><p><span>Where possible, an initial range estimate under a stationary source assumption is provided for information only.</span></p><h3><span>Approximate initial range</span></h3><p><span>Enter the estimated horizontal range from the hydrophone array to the source at the beginning of the click train.</span></p><p><span>This allows the application to calculate scaled movement scenarios and modelled animal speeds.</span></p><p><span>Mitigation zones are displayed when the tow geometry is also known.</span></p><h2><span>7. Interpreting the detection map</span></h2><p><span>The map illustrates hypothetical movement scenarios consistent with the reconstructed bearing pattern.</span></p><ul><li><p><span>Arrows indicate movement relative to the hydrophones.</span></p></li><li><p><span>The thicker line represents the main example track.</span></p></li><li><p><span>The shaded envelope represents the selected movement scenarios.</span></p></li><li><p><span>Mirrored tracks illustrate the unresolved port/starboard ambiguity.</span></p></li><li><p><span>Red tracks indicate a modelled animal speed exceeding 20 m/s.</span></p></li></ul><p><span>The expanded map provides a legend identifying individual scenarios.</span></p><p><span>The displayed tracks are examples, not confirmed animal trajectories. The shaded envelope is not a statistical confidence interval.</span></p><h2><span>8. Detection summary</span></h2><p><span>The application automatically generates a written summary based on the selected parameters and reconstructed detection.</span></p><p><span>Review the summary and compare it with the original PAMGuard displays.</span></p><p><span>Select </span><strong><span>Copy summary</span></strong><span> to copy the text for use in a PAM report after operator verification.</span></p><h2><span>9. Training and exploration</span></h2><p><span>The simulator can also be used to explore how changes in bearing, detection duration, vessel speed, initial range and amplitude affect the interpretation of acoustic detections.</span></p><p><span>Operators can experiment with different patterns and compare the resulting movement scenarios without requiring acoustic recordings.</span></p><h2><span>10. Important limitations</span></h2><p><span>PAM Detection Interpreter is a supplementary interpretation and training tool.</span></p><p><span>It does not:</span></p><ul><li><p><span>Process acoustic recordings.</span></p></li><li><p><span>Confirm the biological origin of detections.</span></p></li><li><p><span>Identify species or determine the number of animals.</span></p></li><li><p><span>Establish actual animal positions or trajectories.</span></p></li><li><p><span>Confirm animal presence within mitigation zones.</span></p></li><li><p><span>Replace PAMGuard localisation tools or project-specific mitigation procedures.</span></p></li></ul><p><span>The movement models and numerical thresholds are illustrative assumptions and have not been independently validated against measured animal trajectories.</span></p><p><span>Additional information is available in the </span><strong><span>Help</span></strong><span> and </span><strong><span>Scientific References</span></strong><span> sections of the application.</span></p><!--EndFragment-->
</body>
</html># User Guide

## 1. Getting started

PAM Detection Interpreter is an interactive simulator that allows PAM operators to reproduce acoustic detection patterns observed in PAMGuard, explore hypothetical animal movement and generate written detection summaries.

The application can also be used to create synthetic detections for training purposes and to explore how different parameters affect movement scenarios.

[[Launch PAM Detection Interpreter](https://kamilantkowiak-dotcom.github.io/pam-detection-interpreter/)](https://kamilantkowiak-dotcom.github.io/pam-detection-interpreter/)

[[Download for offline use](https://github.com/kamilantkowiak-dotcom/pam-detection-interpreter/blob/main/index.html)](https://github.com/kamilantkowiak-dotcom/pam-detection-interpreter/blob/main/index.html)

To use the application offline, select **Download raw file**, save the HTML file and open it in your web browser. No installation is required.

## 2. Vessel and airgun settings

Enter the operational parameters:

- **Vessel Speed** – vessel speed in knots.
- **Shot Interval** – time between airgun shots in seconds.
- **First shot** – position of the first shot on the time axis.

Shot spacing and vessel displacement are calculated automatically.

Background detections and interference can be adjusted to reproduce the general appearance of the PAMGuard display.

## 3. Bearing/Time

Select a representative click train in PAMGuard.

Choose a similar pattern from the pattern library or create your own by dragging the five orange control points.

Adjust:

- Time scale
- Click Train Duration
- Bearing spread
- Click dot density

The bearing is measured relative to the tow axis:

| Bearing | Direction |
|---|---|
| 0° | Ahead |
| 90° | Abeam |
| 180° | Astern |

The objective is to reproduce the overall bearing pattern, duration and spread rather than the position of every individual click.

Click dot density is used for visualisation only.

## 4. Amplitude/Time

Amplitude analysis is optional.

Enable **Show Amplitude/Time display** and **Analyse amplitude**.

Select an amplitude pattern and adjust the orange control points to reproduce the click amplitudes observed in PAMGuard.

Set the upper and lower click amplitude limits. If background detection levels are available, enable the background comparison and enter:

- Typical background level
- Upper background limit
- Lower background limit

The application calculates the difference between click amplitudes and the selected background reference levels.

Amplitude and bearing have independent time settings and display scales.

Amplitude is not used to calculate range or animal movement.

## 5. Hydrophone and airgun positions

Enter the laybacks measured from the stern of the vessel:

- Hydrophone array centre layback
- Airgun array centre layback

If the tow geometry is unknown, disable **Hydrophone and airgun laybacks known**.

Enter the mitigation zone radii in metres according to the requirements of the project.

## 6. Animal range from hydrophones

Two range modes are available.

### Unknown range

Use this option when the animal range cannot be reliably estimated.

The displayed tracks are schematic. Mitigation zones are hidden, and animal speed is not calculated.

Where possible, an initial range estimate under a stationary source assumption is provided for information only.

### Approximate initial range

Enter the estimated horizontal range from the hydrophone array to the source at the beginning of the click train.

This allows the application to calculate scaled movement scenarios and modelled animal speeds.

Mitigation zones are displayed when the tow geometry is also known.

## 7. Interpreting the detection map

The map illustrates hypothetical movement scenarios consistent with the reconstructed bearing pattern.

- Arrows indicate movement relative to the hydrophones.
- The thicker line represents the main example track.
- The shaded envelope represents the selected movement scenarios.
- Mirrored tracks illustrate the unresolved port/starboard ambiguity.
- Red tracks indicate a modelled animal speed exceeding 20 m/s.

The expanded map provides a legend identifying individual scenarios.

The displayed tracks are examples, not confirmed animal trajectories. The shaded envelope is not a statistical confidence interval.

## 8. Detection summary

The application automatically generates a written summary based on the selected parameters and reconstructed detection.

Review the summary and compare it with the original PAMGuard displays.

Select **Copy summary** to copy the text for use in a PAM report after operator verification.

## 9. Training and exploration

The simulator can also be used to explore how changes in bearing, detection duration, vessel speed, initial range and amplitude affect the interpretation of acoustic detections.

Operators can experiment with different patterns and compare the resulting movement scenarios without requiring acoustic recordings.

## 10. Important limitations

PAM Detection Interpreter is a supplementary interpretation and training tool.

It does not:

- Process acoustic recordings.
- Confirm the biological origin of detections.
- Identify species or determine the number of animals.
- Establish actual animal positions or trajectories.
- Confirm animal presence within mitigation zones.
- Replace PAMGuard localisation tools or project-specific mitigation procedures.

The movement models and numerical thresholds are illustrative assumptions and have not been independently validated against measured animal trajectories.

Additional information is available in the **Help** and **Scientific References** sections of the application.