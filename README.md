
# MechPy

**MechPy** is an open-source Python toolkit for solving and automating mechanical engineering problems. It provides small, focused modules across core domains so students, educators, and professionals can rapidly prototype and analyze engineering systems.

## ✨ Features

- **Mechanics:** statics, dynamics, strength of materials
- **Fluid Dynamics:** hydrostatics, Bernoulli, pipe flow, turbomachinery
- **Thermodynamics & Heat Transfer:** thermodynamic cycles, conduction, convection, radiation
- **CAD Automation:** FreeCAD macros and automation scripts for parametric modeling and export
- **Numerical Methods:** solvers, optimization utilities, and visualization helpers

## 📂 Repository Structure

Top-level layout (key files and folders):

```
MechPy/
├── mechanics/
│   ├── statics.py
│   ├── dynamics.py
│   └── strength.py
├── fluids/
│   ├── hydrostatics.py
│   ├── pipe_flow.py
│   └── turbomachinery.py
├── thermo_heat/
│   ├── cycles.py
│   ├── heat_transfer.py
│   └── entropy.py
├── cad/
│   ├── freecad_macros/
│   │   ├── cylinder_macro.py
│   │   └── shaft_macro.py
│   └── automation_scripts/
│       └── export_step.py
├── numerics/
│   ├── solvers.py
│   ├── optimization.py
│   └── visualization.py
├── common/
│   ├── constants.py
│   ├── units.py
│   └── utils.py
├── examples/
│   ├── beam_bending.py
│   ├── brayton_cycle.py
│   └── freecad_macro_demo.py
├── docs/
│   ├── tutorials.md
│   └── api_reference.md
├── tests/
├── README.md
├── LICENSE
├── requirements.txt
└── setup.py / pyproject.toml
```

## Getting Started

- Install dependencies: `pip install -r requirements.txt`
- Run examples in `examples/` to see common workflows

If you'd like, I can also:
- add a `pyproject.toml` or `setup.py` example for packaging
- create a CONTRIBUTING guide or initial unit tests
