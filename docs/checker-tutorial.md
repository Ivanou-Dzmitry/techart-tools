---
layout: default
title: TechArt Tools — Checker for Beginners
---

<p>
<a href="{{ site.baseurl }}/">Guide</a> · <a href="{{ site.baseurl }}/tutorial">Tutorial</a> · <a href="{{ site.baseurl }}/checker-tutorial">Checker</a>
<span style="float:right"><b style="background:#159957;color:#fff;padding:2px 10px;border-radius:4px">ENG</b> | <a href="{{ site.baseurl }}/checker-tutorial.ru">RU</a></span>
</p>

# Checker for beginners: what every check means and how to do the same by hand

The **Checker** is a 13-point checklist that verifies a model before it goes for review or export. It lives in **TechArt Tools → Checker** (3D Viewport, **Object Mode**).

> **Note:** the Checker applies a typical game-art standard. Some checks depend on your pipeline and on what the model is for, so look at the situation before you press **Fix**.

## How to use it

1. Select one or more meshes.
2. Press **Run Check**. The top shows "N / 13 checks passed".
3. Each check has an icon: a checkmark means fine, orange or red means it needs attention, a blue "i" is informational only.
4. Where a **Fix** button exists, press it. The fix is safe and automatic, and the check reruns by itself.
5. **Open Log** writes the full report with a timestamp to a text called `TechArt_Checker_Log` (open a Text Editor and pick it).

Before checking, it helps to press **Preparation → Prepare Mesh** and **Prepare Scene**: they fix most common problems at once (see the last section).

---

## All 13 checks

### 1. System units

**Checks:** the scene is Metric with a unit scale of 1.0 (meters). Otherwise sizes and texel density come out wrong.

**Fix:** sets Metric and scale 1.0.

**By hand:** *Properties → Scene → Units* → Unit System = **Metric**, Unit Scale = **1.0**.

### 2. File, object and material names

**Checks:** no default names (Cube, Sphere, Material.001…), and names relate to the file name.

**Fix:** none, manual only.

**By hand:** double-click the name in the Outliner (or `F2`) and type a meaningful name such as `crate_01`. Rename the material in *Properties → Material*.

### 3. Pivot at the world origin [0,0,0]

**Checks:** the object's origin is at the world center.

**Fix:** moves the origin to 0,0,0 without moving the geometry.

**By hand:** *Object → Set Origin → Origin to 3D Cursor* with the cursor at the world center (`Shift+C` resets it).

**It depends:** the world origin is right for modular pieces and props that are placed in the engine by a pivot, but not always. A door should pivot at its hinge, a character or prop at its feet or base, a pickup in its center. If your pipeline wants a specific pivot, set it by hand and ignore this check.

### 4. Pivot inside the bounding box

**Checks:** the origin lies inside the object's bounds instead of far away.

**Fix:** moves the origin to the center of the bounds.

**By hand:** *Object → Set Origin → Origin to Geometry* (Bounds center).

**It depends:** a pivot at the edge or hinge is sometimes intended (a door, a lid), and can lie outside the bounds on purpose. Do not Fix it blindly.

### 5. No hidden objects or collections

**Checks:** no hidden objects or collections that could be exported or forgotten.

**Fix:** unhides everything.

**By hand:** `Alt+H` in Object Mode shows hidden objects. For collections, turn on the eye in the Outliner.

### 6. Backface culling is on

**Checks:** every material has backface culling on, as in most game engines.

**Fix:** turns it on for all materials.

**By hand:** *Properties → Material → Settings* → tick **Backface Culling**.

### 7. No rotation or scale

**Checks:** Rotation is 0 and Scale is 1. Otherwise export and texturing surprise you.

**Fix:** applies rotation and scale.

**By hand:** `Ctrl+A` → **Rotation & Scale** (leave location alone).

### 8. Correct polygons

**Checks:** no n-gons (more than 4 corners), non-planar or non-convex quads, which triangulate badly.

**Fix:** n-gons only; it triangulates them (topology changes).

**By hand:** *Edit Mode → Select → Select All by Trait → Faces by Sides* (Greater Than 4), then `Ctrl+T` to triangulate or clean up with the Knife.

### 9. Correct materials in the scene

**Checks:** no unused materials and no objects without a material.

**Fix:** assigns a default material where one is missing.

**By hand:** *Properties → Material → New* for objects without one. Remove unused ones with *File → Clean Up → Purge Unused Data*.

### 10. UV shells inside [0,1]

**Checks:** all UVs lie in the 0–1 tile. Anything outside it will not land on the texture (unless you use UDIM).

**Fix:** none, manual only.

**By hand:** in the UV Editor select the islands that stick out and move them back (`G`, or **Move UV**). Automatically: **Auto UV → Unwrap**.

### 11. Number of UV maps

**Checks (info):** how many UV maps the object has. A simple model normally has one.

**By hand:** *Properties → Object Data → UV Maps*. Remove extras with the "−" button.

### 12. UV utilization

**Checks:** how much of the 0–1 tile the islands cover. Below 50% is a warning, 75% is good. It is measured in pixels, so overlapping islands are not counted twice.

**Fix:** none.

**By hand:** pack islands tighter (*UV → Pack Islands*) or use **Auto UV**. Less empty space means more effective texture resolution.

### 13. Material slots per object

**Checks (info):** a simple model usually has a single slot.

**By hand:** *Properties → Material* → the slot list, remove extras with "−".

---

## Prepare Mesh and Prepare Scene — what they fix at once

**Prepare Mesh** (selected objects): unhides the object and hidden vertices/edges/faces, clears the selection lock, applies rotation and scale, adds a `<name>_mat` material if missing, and turns on Backface Culling.

**Prepare Scene** (whole scene): Metric and scale 1.0, unhides all objects and collections, makes texture paths relative.

Together they replace checks 1, 5, 6, 7 and 9 in two clicks.

## What to do about "Manual"

Checks 2, 10, 11, 12 and 13 are not fixed automatically because they are the artist's call. A typical order: **Prepare Mesh + Prepare Scene → Run Check → Fix where offered → handle the rest by hand → Run Check again**.
