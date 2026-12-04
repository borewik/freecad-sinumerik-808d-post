# FreeCAD Sinumerik 808D (ISO Mode) Postprocessor

Custom FreeCAD CAM/Path postprocessor for CNC mills with a **Siemens Sinumerik 808D** controller running in ISO mode (`G291`). Based on FreeCAD's built-in `fanuc_post.py`.

## Key Changes vs. `fanuc_post.py`
* Switches to ISO mode (`G291`) in the preamble and returns to Siemens mode (`G290`) before `M30`.
* Prefixes all parenthesis comments with a semicolon: `;(...)`.
* Removes the leading `%` character.
* Replaces the Fanuc `#4120` tool length offset macro with:
  ```gcode
  M05
  G28 G91 Z0
  M6 T<n>
  G90
  G0 G54 G43 H<n> Z50
  ```

## Installation
1. Copy `sinumerik808d_post.py` into your FreeCAD user `Macro` directory:
   * **Linux (Flatpak):** `~/.var/app/org.freecad.FreeCAD/data/FreeCAD/Macro/`
   * **Other OS:** Check **Macro → Macros... → User macros location** inside FreeCAD.
2. In FreeCAD, select `sinumerik808d` under **Job → Output → Processor**.

## Disclaimer
**Use at your own risk.** Always simulate generated G-code and perform an air cut before machining. Note that tool changes include a hardcoded `G28 G91 Z0` retract and a rapid move to `Z50` in `G54` — verify clearance for your setup.

## License
Licensed under the **GNU Lesser General Public License v2.1 or later (LGPL-2.1-or-later)** — see the [LICENSE](LICENSE) file for details.
