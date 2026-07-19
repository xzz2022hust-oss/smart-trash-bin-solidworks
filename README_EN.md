# Smart Trash Bin Mechanical Design (SolidWorks)

[中文](README.md) · [CAD guide](docs/CAD_GUIDE.md) · [License](LICENSE)

![License: CERN-OHL-P-2.0](https://img.shields.io/badge/license-CERN--OHL--P--2.0-blue.svg)
![CAD: SolidWorks](https://img.shields.io/badge/CAD-SolidWorks-red.svg)
![Git LFS](https://img.shields.io/badge/storage-Git%20LFS-informational.svg)

This repository contains the mechanical design of a smart trash bin created in SolidWorks with a **top-down assembly workflow**. It includes editable parts, subassemblies, the main assembly, drawings, and neutral STEP/STL exports. A physical prototype has been built; the photos show the aluminum-extrusion frame, planar motion system, servo-driven gates/sorting mechanisms, compression-related parts, and 3D-printed components.

<p align="center">
  <img src="docs/images/prototype-front.jpg" alt="Smart trash bin physical prototype" width="48%">
  <img src="docs/images/prototype-detail.jpg" alt="Prototype mechanism detail" width="48%">
</p>

> The current release covers mechanical design and CAD assets. It does not include a complete vision stack, controller firmware, electrical schematics, or a procurement-ready final BOM. Adapt the electronics and component selection to your own implementation.

## Highlights

- Top-down parametric design organized around the main assembly.
- Adjustable 2020 aluminum-extrusion prototype frame.
- Design assets for linear motion, timing belts/shafts, servo gates, grippers, a rotary stage, telescopic mechanisms, and compression mechanisms.
- SolidWorks source files plus STEP, STL, DWG, and PDF deliverables.
- A physically manufactured and assembled prototype documented with real build photos.

## Getting started

CAD binaries are stored with Git LFS. Install [Git LFS](https://git-lfs.com/) first, then run:

```bash
git lfs install
git clone https://github.com/xzz2022hust-oss/smart-trash-bin-solidworks.git
cd smart-trash-bin-solidworks
git lfs pull
```

Recommended entry points:

1. Open [`垃圾桶设计/垃圾桶/垃圾桶.SLDASM`](垃圾桶设计/垃圾桶/垃圾桶.SLDASM) in SolidWorks.
2. If SolidWorks is unavailable or incompatible, inspect the complete neutral model at [`垃圾桶设计/垃圾桶/垃圾桶.STEP`](垃圾桶设计/垃圾桶/垃圾桶.STEP).
3. Existing printable exports are in [`垃圾桶设计/伸缩支架/stl`](垃圾桶设计/伸缩支架/stl). Verify scale, orientation, material, and tolerances before slicing.
4. If references are missing, point SolidWorks “Find References” at the complete `垃圾桶设计` directory. Avoid moving or renaming CAD files because assembly references may depend on their current locations.

The source-file SolidWorks version is not declared. Use a release capable of opening the files; use the STEP export when native-file compatibility is unavailable.

## Repository map

| Path | Contents |
| --- | --- |
| `垃圾桶设计/垃圾桶/` | Current main assembly, primary parts, and full-machine STEP export |
| `垃圾桶设计/框架/` | Aluminum-extrusion frame and brackets |
| `垃圾桶设计/板件/`, `齿轮/` | Gates, compression plates, gears, and rack components |
| `垃圾桶设计/机械手*/`, `伸缩支架/`, `转台/` | Gripper, telescopic, and rotary subsystems |
| `垃圾桶设计/工程图dwg/`, `工程图sw格式/`, `pdf图纸/` | Selected 2D drawings |
| `垃圾桶设计/2新建文件夹/` | Earlier full-machine iteration retained for reference compatibility and design history |
| `docs/images/` | Prototype and build-process photos |

See the [CAD guide](docs/CAD_GUIDE.md) for a more detailed file-selection guide.

## Manufacturing and safety

- This is a research prototype. Independently verify dimensions, interference, material strength, tolerances, and fasteners before manufacturing.
- Gears, belts, grippers, and compression mechanisms create pinch and crush hazards. Use emergency stops, limit switches, guarding, and lockout procedures.
- Wiring visible in the photos reflects a development-stage prototype and is not an electrical implementation reference.
- Neutral exports may differ slightly from the latest parametric source. Recheck critical parts in SolidWorks before fabrication.

## Contributing

Issues and pull requests covering broken references, dimensional conflicts, manufacturability, and structural improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing CAD files, and include updated neutral exports, previews, and change notes when practical.

## License and third-party assets

Original mechanical design material is released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (`CERN-OHL-P-2.0`). Some motor, servo, bearing, fastener, and other standard-component models may originate from manufacturers, suppliers, or component libraries. No original authorship is claimed for those files, and their original terms continue to apply. See [NOTICE.md](NOTICE.md).
