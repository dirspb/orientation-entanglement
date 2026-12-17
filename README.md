# Orientation Entanglement

**Live Interactive Demo:** [https://dirspb.github.io/orientation-entanglement/](https://dirspb.github.io/orientation-entanglement/)

## What Is Orientation Entanglement?

**Orientation entanglement** (also known as the **Dirac belt trick**, **plate trick**, or **string trick**) is the counterintuitive 3D topological phenomenon that allows a tethered object to **rotate continuously in the same direction forever without its connecting ribbons or cords ever tangling irreversibly or breaking**.

- **After 360° (2π):** A cube attached by flexible belts to its surroundings returns to its exact starting orientation in 3D space ($SO(3)$), yet the belts are visibly twisted and entangled ($q = -1$ in $SU(2)$). No movement of the belts alone—while keeping the cube and outer ends fixed—can untwist them.
- **After 720° (4π):** Continuing to rotate the cube **another 360° in the same direction** allows the belts to loop around the cube and smoothly untangle completely back to their untwisted initial state ($q = +1$ in $SU(2)$), without ever intersecting one another or detaching.

Mathematically, this works because the group of 3D rotations $SO(3)$ is doubly covered by the unit quaternions $SU(2) \cong S^3$. A $360^\circ$ rotation traces a non-contractible loop from $+1$ to $-1$, while a $720^\circ$ rotation closes a contractible loop back to $+1$. Because every concentric spherical shell around the cube rotates rigidly by a continuous quaternion path $q(s) \in SU(2)$ anchored at $+1$ on the outer boundary, the ribbons never self-intersect—even when spinning infinitely.

## Interactive Features

- **Belt & Multi-Cube Configurations:** 6 Ribbons, 3 Axes (XYZ), 2 Belts, 1 Dirac Strip, as well as interconnected **2 Cubes**, **4 Cubes (2×2)**, and **8 Cubes (2×2×2)** lattices where neighboring anchors meet and connect.
- **Auto-Cycle (0°–720°):** Play/pause or scrub the continuous $4\pi$ homotopy around `Diag`, `Z`, `Y`, or `X`, with live **SU(2) Spinor State** dial and quaternion readouts.
- **Manual Room Axes (X / Y / Z):** Manually spin the cube around any of the three fixed room axes using the drag bars, `−90° / +90° / +180°` step buttons, or by holding `X` / `Y` / `Z` while dragging on the canvas, using continuous $S^3$ elastic curve relaxation.

## Further Reading

- Wikipedia: [Plate trick (Orientation entanglement)](https://en.wikipedia.org/wiki/Plate_trick)
- Wikipedia: [Rotation group SO(3) — Topology](https://en.wikipedia.org/wiki/Rotation_group_SO(3)#Topology)
- Wikipedia: [Spinor](https://en.wikipedia.org/wiki/Spinor)
- Live App: [https://dirspb.github.io/orientation-entanglement/](https://dirspb.github.io/orientation-entanglement/)
