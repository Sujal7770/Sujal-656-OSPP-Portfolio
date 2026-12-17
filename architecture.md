# First Fit Memory Allocation Lab — Architecture & Design

## Architecture

This is a static, single-page educational simulator served by a small Node HTTP server. The browser owns all state: editable memory blocks, ordered processes, First Fit allocation, trace generation, memory-use bars, tabs, and the draggable CSS 3D stage. No server, database, authentication, or external API is needed.

The supplied simulator remains the behavioral source of truth. The project adds a managed runtime wrapper, route manifest, student identity panel, and a cohesive visual system around the existing interaction model.

## Design

**Design Movement:** Midnight Memory Console — a technical visualization language with dark navy surfaces, luminous cyan signals, compact panels, and precise grid lines.

**Core Principles:**
- Make the algorithm legible before making it decorative.
- Treat every allocation as a visible state change.
- Use contrast and spacing to separate inputs, results, and explanation.
- Keep student identity present but subordinate to the learning task.

**Color Philosophy:** Deep navy and graphite surfaces reduce visual noise around the 3D stage. Cyan marks the active algorithm path and successful allocation; amber highlights waiting or attention states; muted blue-gray supports explanatory copy without competing with data.

**Layout Paradigm:** A console-like vertical workspace: an identity header establishes context, tabs switch between a short learning section and the hands-on simulator, and the simulator progresses from inputs to results to animated inspection.

**Signature Elements:** Thin cyan scan lines, small uppercase metadata labels, and block/process chips that echo memory addresses and terminal diagnostics.

**Interaction Philosophy:** Inputs feel like controls on a lab instrument. Buttons use clear action verbs. The 3D stage rewards exploration but remains optional; every important outcome is also available in the table, bars, and trace.

**Animation:** Keep motion purposeful: panels enter with a short lift, result bars grow from zero, successful blocks flash cyan, waiting blocks pulse amber, and the 3D cubes drop only after the allocation scan. Respect reduced-motion preferences.

**Typography System:** Space Grotesk for headlines and UI labels, with system monospace for numeric values and memory identifiers. Headings are compact and slightly tracked; supporting text is comfortable and high-contrast.

**Brand Essence:** A calm, interactive operating-systems lab for students who want to see First Fit—not just read it. Personality: precise, exploratory, encouraging.

**Brand Voice:** Direct, practical, and classroom-ready. Example lines: “Run the allocation pass.” and “Watch the search stop at the first block that fits.”

**Wordmark & Logo:** A compact wireframe memory cube paired with a cyan slash, representing a block boundary and the first-fit scan.

**Signature Brand Color:** `#19C3D1` — a luminous cyan reserved for active algorithm signals and the lab’s key affordances.
