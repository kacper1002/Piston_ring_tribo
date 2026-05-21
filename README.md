# Simplified Piston Ring Tribology Model Using Public MAN B&W Two-Stroke Engine Data

This project develops a simplified crank-angle-based Python model of piston ring and cylinder liner interaction for a representative large two-stroke marine engine.

The model uses public Everllence / MAN B&W G60ME-C10.5 project-guide data for basic engine scale, including bore class, stroke, speed range, mean effective pressure, and power rating. Detailed piston-ring dynamics, measured cylinder pressure traces, oil film thickness, and wear data are not publicly available in the project guide, so simplified educational assumptions are used.

The goal is not to create a validated industrial piston-ring design tool. The goal is to demonstrate how piston motion, cylinder pressure, ring loading, lubrication regime, friction power, and relative wear-risk trends can be connected in a transparent engineering model.

---

## Project motivation

Piston rings are critical combustion chamber components in large marine diesel engines. They help seal combustion gases, transfer heat from the piston to the cylinder liner, control oil film behaviour, and withstand severe sliding, pressure, thermal, and wear conditions.

Their behaviour is strongly coupled:

```text
cylinder pressure → ring normal load → lubrication regime → friction → heat generation → wear risk
```

This project builds a simplified first-principles model around that chain.

The project is intended as a small engineering portfolio study relevant to:

- marine engine component simulation
- combustion chamber parts
- tribology and lubrication
- friction and wear-risk analysis
- Python-based engineering modelling
- transparent assumption-based simulation

---

## Reference engine

The reference engine is the:

**Everllence B&W G60ME-C10.5**

Public project-guide values used in the model include:

| Parameter | Value |
|---|---:|
| Bore class | 600 mm |
| Stroke | 2790 mm |
| Speed range | 72–103 rpm |
| Selected model speed | 103 rpm |
| L1 mean effective pressure | 21.0 bar |
| L1 power per cylinder | 2840 kW/cyl |
| Example 6-cylinder L1 power | 17,040 kW |

Only public project-guide data is used. No proprietary MAN / Everllence data is included.

---

## Model overview

The model evaluates one full two-stroke engine cycle:

```text
0–360 degrees crank angle
```

The calculation sequence is:

1. Define reference engine geometry and operating point
2. Calculate piston position and velocity using crank-slider kinematics
3. Create a synthetic cylinder pressure curve
4. Estimate piston ring normal load
5. Compute a simplified Stribeck-style lubrication parameter
6. Classify lubrication regime
7. Estimate friction coefficient, friction force, and friction power
8. Calculate a relative wear-risk index

---

## Main outputs

The project produces the following outputs:

| Output | Description |
|---|---|
| Piston position | Displacement from TDC over one two-stroke cycle |
| Piston velocity | Ring/liner sliding velocity input |
| Synthetic cylinder pressure | Assumed crank-angle pressure profile |
| Ring normal force | Estimated load pressing the ring against the liner |
| Lubrication parameter | Simplified Stribeck-style indicator |
| Lubrication regime | Boundary / mixed / hydrodynamic classification |
| Friction force | Friction load based on normal force and regime |
| Friction power | Simplified heat-generation indicator |
| Wear-risk index | Relative crank-angle severity indicator |

---

## Example result

The combined crank-angle plot summarizes the main model behaviour:

![Combined tribology indicators](figures/combined_tribology_indicators.png)

The plot shows how pressure, sliding speed, lubrication support, and relative wear risk vary over one engine cycle.

A key observation is that the highest wear-risk region occurs near top dead centre, where high combustion pressure can coincide with low or recovering piston speed. This creates a physically meaningful region of increased ring-liner contact severity.

---

## Selected figures

### Piston kinematics

![Piston position](figures/piston_position.png)

![Piston velocity](figures/piston_velocity.png)

The piston velocity becomes zero at TDC, BDC, and TDC again. These reversal regions are important because hydrodynamic lubrication support decreases when sliding speed is low.

---

### Synthetic cylinder pressure

![Synthetic cylinder pressure](figures/synthetic_cylinder_pressure.png)

The pressure curve is synthetic and is not measured engine data. It is used as a physically reasonable input for the ring loading model.

The public project guide provides L1 MEP, but MEP is not the same as instantaneous cylinder pressure. Therefore, the crank-angle pressure profile is created as a transparent modelling assumption.

---

### Ring normal force

![Ring normal force](figures/ring_normal_force.png)

The ring normal force increases near combustion because a simplified fraction of cylinder pressure is assumed to contribute to outward ring loading.

---

### Lubrication parameter

![Lubrication parameter](figures/lubrication_parameter_labelled.png)

The lubrication parameter is based on a simplified Stribeck-style relationship:

```text
S ∝ oil viscosity × sliding speed / normal pressure
```

Low values indicate weaker oil-film support and a higher tendency toward boundary or mixed lubrication.

---

### Lubrication regime classification

![Lubrication regime](figures/lubrication_regime.png)

The lubrication regime is classified from the normalized lubrication parameter using simplified thresholds.

| Normalized lubrication parameter | Regime |
|---:|---|
| S < 0.15 | Boundary |
| 0.15 ≤ S < 0.45 | Mixed |
| S ≥ 0.45 | Hydrodynamic |

---

### Friction force and friction power

![Friction force](figures/friction_force.png)

![Friction power](figures/friction_power.png)

Friction power is used as a simplified heat-generation indicator at the ring-liner interface.

It does not necessarily peak exactly at TDC because piston velocity is zero at the dead centre. Instead, friction power can become high shortly after TDC, when the piston has started moving while ring loading remains elevated.

---

### Relative wear-risk index

![Wear risk index](figures/wear_risk_index.png)

The wear-risk index is a relative indicator, not a validated wear-rate prediction. It increases when normal pressure and friction coefficient are high and lubrication support is low.

---

## Simplified model assumptions

The following assumptions are used in version 1:

| Quantity | Assumption |
|---|---:|
| Bore | 0.600 m |
| Stroke | 2.790 m |
| Engine speed | 103 rpm |
| Connecting rod ratio | 3.5 |
| Peak synthetic cylinder pressure | approx. 160 bar |
| Mechanical ring pressure | 1.5 bar |
| Gas loading factor | 0.10 |
| Ring axial width | 0.015 m |
| Oil kinematic viscosity at 100°C | 20 cSt |
| Oil density | 900 kg/m³ |
| Boundary friction coefficient | 0.12 |
| Mixed friction coefficient | 0.06 |
| Hydrodynamic friction coefficient | 0.015 |

These values are selected for educational modelling and are documented explicitly in the notebook.

---

## Results summary

The notebook exports two small result tables to the `data/` folder:

```text
data/model_summary_results.csv
data/lubrication_regime_summary.csv
```

A typical model summary includes:

| Metric | Meaning |
|---|---|
| Mean piston speed | Basic check of engine kinematics |
| Maximum piston speed | Maximum ring/liner sliding speed |
| Maximum cylinder pressure | Peak of synthetic pressure profile |
| Maximum ring normal force | Highest estimated ring-liner load |
| Maximum friction power | Peak simplified heat-generation indicator |
| Maximum wear-risk angle | Crank angle of highest relative wear-risk index |

The actual numerical values are generated by the notebook so that the README stays consistent with the current model version.

---

## Repository structure

```text
piston-ring-tribology-simulation/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── engine_reference_parameters.csv
│   ├── model_summary_results.csv
│   └── lubrication_regime_summary.csv
│
├── notebooks/
│   └── 01_piston_ring_tribology_model.ipynb
│
├── src/
│   ├── engine_kinematics.py
│   ├── pressure_model.py
│   ├── ring_forces.py
│   ├── tribology_model.py
│   └── plotting.py
│
├── figures/
│   ├── piston_position.png
│   ├── piston_velocity.png
│   ├── synthetic_cylinder_pressure.png
│   ├── ring_normal_force.png
│   ├── lubrication_parameter_labelled.png
│   ├── lubrication_regime.png
│   ├── friction_force.png
│   ├── friction_power.png
│   ├── wear_risk_index.png
│   └── combined_tribology_indicators.png
│
└── report/
    └── short_technical_note.md
```

---

## How to run

Clone the repository:

```bash
git clone https://github.com/your-username/piston-ring-tribology-simulation.git
cd piston-ring-tribology-simulation
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook notebooks/01_piston_ring_tribology_model.ipynb
```

---

## Requirements

```text
numpy
pandas
matplotlib
jupyter
```

---

## Key engineering interpretation

The model shows that piston ring tribology is controlled by the interaction between pressure loading and sliding motion.

Near TDC, piston speed becomes very low while cylinder pressure can be high due to combustion. This reduces hydrodynamic lubrication support and increases relative wear-risk indicators.

Away from dead centres, piston speed increases, improving oil-film support. However, friction power can still become significant when elevated ring load and sliding speed occur together.

The model therefore demonstrates why piston ring / cylinder liner behaviour is a coupled multiphysics problem involving:

```text
gas pressure
mechanical contact
oil lubrication
friction
heat generation
wear tendency
```

---

## Limitations

This project is an educational first-principles model, not a validated industrial piston-ring simulation tool.

The public MAN B&W / Everllence project guide is used only for representative engine geometry and operating range. The cylinder pressure curve, gas loading factor, piston ring dimensions, oil viscosity, friction coefficients, lubrication thresholds, and wear-risk model are simplified assumptions.

The model does not include:

- detailed ring-groove gas dynamics
- ring twist or ring flutter
- liner deformation
- oil film thickness solution from Reynolds equation
- temperature-dependent viscosity
- surface roughness effects
- material-specific wear coefficients
- experimental validation

The purpose is to demonstrate engineering modelling logic and transparent assumptions, not to predict real MAN / Everllence piston-ring wear.

---

## Possible extensions

Future versions could include:

1. Sensitivity analysis of peak pressure, oil viscosity, gas loading factor, and engine speed
2. Multiple operating cases such as low load, medium load, and rated L1 operation
3. A more physics-based pressure model using polytropic compression and expansion
4. Temperature-dependent oil viscosity
5. Refactoring notebook functions into reusable Python modules
6. Basic automated tests for piston kinematics and model sanity checks
7. Comparison of different simplified wear-risk formulations

---

## Portfolio relevance

This project demonstrates:

- Python-based engineering simulation
- crank-slider kinematics
- pressure-based component loading
- simplified tribology modelling
- friction and wear-risk interpretation
- engineering assumptions and limitations
- clear technical documentation
- GitHub-ready project structure

It was developed as a portfolio project for roles related to marine engine R&D, combustion chamber components, mechanical simulation, and engineering analysis.

---

## Disclaimer

This project uses public MAN B&W / Everllence project-guide data only for representative engine geometry and operating range.

The cylinder pressure profile and piston-ring tribology quantities are simplified educational models. They are not proprietary, measured, validated, or official MAN / Everllence simulation data.
