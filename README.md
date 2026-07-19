# Azulito Hero 3D

A volumetric 3D hero component built with React Three Fiber, created for a personal portfolio site's landing section — replacing a static illustration with a real, lit, rotating 3D scene.

## What it is

A stylized 3D scene assembled from primitives (spheres, cones, cylinders) rather than an imported model — a low-poly bird sitting on a branch, with floating gold coins, particle sparkles, contact shadows, and a soft bloom post-processing pass for the glow. The camera auto-rotates gently around the scene.

Built as a drop-in component: mount it inside any container with a defined height and it fills the available space.

## Tech stack

- React Three Fiber (`@react-three/fiber`) — React renderer for Three.js
- `@react-three/drei` — `Float`, `Sparkles`, `ContactShadows`, `OrbitControls` helpers
- `@react-three/postprocessing` — bloom + vignette effects
- Three.js primitives and `meshStandardMaterial` for physically-based shading (no baked textures)

## Setup

```bash
npm install three @react-three/fiber @react-three/drei @react-three/postprocessing
```

```tsx
import AzulitoHero3D from "@/components/AzulitoHero3D";

<div style={{ width: "100%", height: "600px" }}>
  <AzulitoHero3D />
</div>
```

## Design notes

- Deliberately avoids any component that fetches assets over the network at runtime (e.g. HDRI environment maps) — the scene is fully self-contained and renders the same regardless of network conditions, which also keeps first-load time predictable.
- Lighting is a manual three-point setup (ambient + directional + a colored point light) tuned by hand rather than relying on an environment preset, for full control over the color grading of the scene.
