# unity_mechanics

Unity university prototype (2019) exploring stealth and AI gameplay mechanics, including guard vision cones, state-machine-driven guard and prisoner behaviors, NavMesh navigation, and prohibited zone detection.

## Key Components & Features

- **Guard AI & Field of View**
  - `GuardBehaviour.cs` and state machine classes in `Assets/StateMachines/Guards/` (`BaseState.cs`, `Patrol.cs`, `Hunt.cs`).
  - Sight detection and custom editor visualization under `Assets/Scripts/GuardSightScripts/` (`FieldOfView.cs`, `FieldOfViewEditor.cs`, `Controller.cs`).
- **Prisoner AI**
  - `PrisionerBehaviour.cs` and state machine behaviors in `Assets/StateMachines/Prisioner/` (`Wait.cs`, `WaitBehaviour.cs`, `FightBehaviour.cs`).
- **Player & Prohibited Zones**
  - `PlayerMovement.cs`, `ProhibitedAreaBehaviour.cs`, and `ProhibitedZoneManager.cs`.
- **Navigation**
  - Includes Unity's `NavMeshComponents` (`NavMeshSurface`, `NavMeshLink`, `NavMeshModifier`, `NavMeshModifierVolume`) and corresponding custom editors under `Assets/NavMeshComponents/`.
- **Scenes**
  - `Assets/Scenes/MainScene.unity` and `Assets/Scenes/testing.unity`.

## Project Structure

```text
unity_mechanics/
├── Assets/
│   ├── NavMeshComponents/         # Runtime & Editor NavMesh surface/modifier scripts
│   ├── Scenes/
│   │   ├── MainScene.unity
│   │   └── testing.unity
│   ├── Scripts/
│   │   ├── GuardBehaviour.cs
│   │   ├── GuardSightScripts/     # FieldOfView, FieldOfViewEditor, Controller
│   │   ├── PlayerMovement.cs
│   │   ├── PrisionerBehaviour.cs
│   │   ├── ProhibitedAreaBehaviour.cs
│   │   ├── ProhibitedZoneManager.cs
│   │   └── Testing/Testing.cs
│   └── StateMachines/
│       ├── Guards/                # BaseState, Patrol, Hunt
│       └── Prisioner/             # Wait, WaitBehaviour, FightBehaviour
├── Packages/manifest.json
└── ProjectSettings/
```

## Tech Stack & Requirements

- **Unity:** `2019.2.9f1`
- **Language:** C#
- **Key Unity Packages:** TextMeshPro (`2.0.1`), UGUI (`1.0.0`), Timeline (`1.1.0`), Unity AI / NavMeshComponents, Test Framework (`1.0.13`).

## Getting Started

1. Clone the repository and open the folder in **Unity Hub** using Unity **2019.2.9f1**.
2. Open `Assets/Scenes/MainScene.unity` (or `Assets/Scenes/testing.unity`).
3. Press **Play** to test movement, guard sight cones, patrol/hunt transitions, and prohibited zones.
