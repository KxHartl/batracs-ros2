# batracs-ros2

Selected source code of the robotic charging station from the master's thesis
*Razvoj i validacija robotskog sustava za autonomno spajanje priključaka za punjenje
baterijskih vlakova* (Krešimir Hartl, Faculty of Mechanical Engineering and Naval
Architecture, University of Zagreb, 2026), Appendix I.

Odabrani izvorni kod robotske stanice iz diplomskog rada, Prilog I.

## Contents

- `sim/src` - ROS 2 packages. The robot's sequence of operations starts in
  `phases.py` in the `batracs_pipeline` package.
- `sim/tools/calib` - the laboratory procedure, driven by `autonomy_demo.py`.
- `sim/tools/vision` - image processing.
- `mock_station.py` - a simplified station shown in RViz, to follow the sequence of
  operations without a robot controller.

The original vehicle models and the laboratory equipment settings are omitted, so the
simulation and experimental results of the thesis cannot be reproduced from this code.

> The code is being added to this repository. Until then it is available as the
> electronic appendix `batracs-ros2.bundle` (`git clone batracs-ros2.bundle batracs-ros2`).
