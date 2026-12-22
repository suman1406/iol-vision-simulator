# IOL Vision Simulator — Research Prototype

An experimental interactive visualization exploring Fourier-optics approaches to approximate differences between intraocular lens (IOL) model scenarios. The repository demonstrates optical computation, image rendering, controls and an explanatory methodology. It is a software research prototype, not an approved clinical tool or a substitute for professional assessment.

## Implementation

- Next.js, React, TypeScript and Tailwind CSS user interface.
- `src/lib/optics/`: Fourier/FFT computation and rendering modules.
- `src/lib/data/`: model profiles, defocus curves, environmental scenes and reference data.
- `src/components/`: simulator view, controls, scorecard, curve chart and methodology drawer.
- `legacy/iol-sim/`: earlier implementation and associated technical notes.
- [Optics methodology and specification](./OPTICS_METHODOLOGY_AND_SPECIFICATION.md): engineering assumptions, formulation and reference material.

## Run locally

```bash
npm install
npm run dev
```

Open the URL printed by Next.js. Validation commands declared in the manifest:

```bash
npm run type-check
npm test
npm run build
# or
npm run check
```

These are repository verification commands, not clinical validation evidence. Review the methodology and test source before interpreting numerical output.

## Important limitations

Approximate optical simulations cannot predict an individual patient's visual outcome, clinical suitability, postoperative acuity or treatment result. Model assumptions, input data, viewing conditions and implementation limitations can substantially affect the displayed result. This work is unfinished and requires independent technical and clinical validation before any patient-facing or clinical use. Do not use it to choose a lens, diagnose a condition, recommend treatment or communicate expected patient-specific outcomes. Consult qualified professionals and applicable device requirements.
