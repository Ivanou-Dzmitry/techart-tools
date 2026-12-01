---
layout: default
title: TechArt Tools — Beginner Tutorial
---

<p>
<a href="{{ site.baseurl }}/">Guide</a> · <a href="{{ site.baseurl }}/tutorial">Tutorial</a> · <a href="{{ site.baseurl }}/checker-tutorial">Checker</a>
<span style="float:right"><b style="background:#159957;color:#fff;padding:2px 10px;border-radius:4px">ENG</b> | <a href="{{ site.baseurl }}/tutorial.ru">RU</a></span>
</p>

# Beginner tutorial: from a raw model to a checked, texture-ready asset

This walkthrough takes one mesh (for example a stock or AI-generated model) through the typical TechArt Tools workflow. Every step is optional — use what you need. Full details of each button are in the [Guide]({{ site.baseurl }}/).

## 0. Install

1. Download `techart_tools.zip` from the [latest release](https://github.com/Ivanou-Dzmitry/techart-tools/releases/latest).
2. In Blender 5.2+: **Edit → Preferences → Get Extensions** → dropdown (top right) → **Install from Disk…** → pick the zip. Do not unzip it.
3. Press `N` in the **3D Viewport** or the **UV Editor** and open the **TechArt Tools** tab. All sections start collapsed — expand only what you need.

**Save your .blend file first.** Anything that writes files (export, bake, textures) puts them next to the saved .blend.

## 1. Clean up the mesh (3D Viewport)

1. Select the object. Open **Preparation** → **Prepare Mesh**. It unhides everything, applies rotation and scale, makes sure there is a material, and turns on backface culling.
2. Open **Checker** → **Run Check**. Green means fine; orange or red shows what to fix. Where a **Fix** button exists, press it.

![3D Viewport panel: Preparation, Statistics and Checker results]({{ site.baseurl }}/images/techarttools03.jpg)

## 2. Unwrap (UV Editor)

1. Enter **Edit Mode** and open the **UV Editor**.
2. **UV Manipulation → Auto UV**: set **Margin** (0.03 is a good start) and press **Unwrap**. It cube-projects and packs the islands without rotating them, so "up" stays up. **Last run** shows the shell count.
3. Fine-tune with **Rotate**, **Scale**, **Move UV**, **Flip** and **Align**. For a bent strip of quads use **Straighten**; to even out stretching use **Relax**.

## 3. Look at the UVs on the model

1. Open **Checkers** and click a checker thumbnail (Standard is the usual one). Squares that are stretched or squashed point to bad UVs.
2. Pick a **Texture Size** to simulate a resolution. The model and the UV Editor both update.
3. **Remove Checker** brings back your original material.

![UV Editor panel: UV Manipulation and Checkers]({{ site.baseurl }}/images/techarttools01.jpg)

## 4. Check texel density

1. Open **Texel**. Press **Check** under **UV Utilization** to see how much of the 0–1 tile is used.
2. Choose a **Map size**, select some faces and press **Get Texel**. Enter your target in **Desired texel (px/m)** and press **Set Texel** to scale UVs to it.
3. **Check Texel Density** colors faces: green is in range, pink stretched, blue compressed.

![Texel panel: Get, Set and Check Texel Density, with a Tips message]({{ site.baseurl }}/images/techarttools02.jpg)

## 5. Many identical parts? Stack them

1. Select nothing (whole mesh) or the parts, then **Stack Similar → To Stack**. Similar-sized islands are overlapped and the result is arranged in rows.
2. To split a stack into groups, select it, press **Element Count**, set **Divide to**, then **Divide**. This is handy to vary the texture and avoid visible tiling.

## 6. Make textures (3D Viewport → Material)

- **Bake AO** — bakes ambient occlusion of the object onto itself to `<name>_ao.png`. Needs UVs.
- **Base Texture Set** — creates `_am` (albedo), `_maor` (metal / AO / roughness) and `_nm` (flat normal) files. Turn on **Get Current Maps** to reuse what the material already has.
- **Gloss / Matte / NM** — quick materials to inspect shape and normals.

## 7. Export

**Tools → Export FBX** or **Export OBJ** writes next to your .blend. Use **Render Preview** for a quick picture and **Auto LOD** to build LOD0–LOD3. In the UV Editor, **Tools → Export UV** saves the UV layout as a PNG for painting.

## Tips

- The **Tips** panel explains what the last action did.
- Most UV tools need Edit Mode; the Checker and exports need Object Mode.
- Undo (`Ctrl+Z`) works for every action.
