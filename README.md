# Awesome Floor Plan and CAD

A curated list of awesome floor plan and CAD software, libraries, tools, file formats, and resources.

## Table of Contents

- [Desktop CAD Applications](#desktop-cad-applications)
  - [Open Source](#open-source)
  - [Commercial](#commercial)
- [Web-Based Floor Plan Editors](#web-based-floor-plan-editors)
- [Mobile Apps](#mobile-apps)
- [Libraries & SDKs](#libraries--sdks)
  - [Python](#python)
  - [JavaScript / TypeScript](#javascript--typescript)
  - [C / C++](#c--c)
  - [Geometry Engines & Constraint Solvers](#geometry-engines--constraint-solvers)
- [File Formats](#file-formats)
  - [2D Exchange](#2d-exchange)
  - [3D Exchange](#3d-exchange)
  - [BIM](#bim)
- [Communities & Resources](#communities--resources)
- [Related Awesome Lists](#related-awesome-lists)

---

## Desktop CAD Applications

### Open Source

| Name | URL | License | Key Features | Platforms |
|------|-----|---------|-------------|-----------|
| [FreeCAD](https://www.freecad.org/) | https://www.freecad.org/ | LGPL-2.1 | Parametric 3D CAD, Arch Workbench for BIM (walls, doors, windows), IFC import/export, Python scripting | Linux, macOS, Windows |
| [LibreCAD](https://librecad.org/) | https://librecad.org/ | GPL-2.0 | 2D CAD, reads DWG/DXF, writes DXF/SVG/PDF, spline/circle/ellipse/polyline entities | Linux, macOS, Windows |
| [QCAD](https://www.qcad.org/) | https://www.qcad.org/ | GPL-3.0 (CE) / Commercial (Pro) | DWG R11–R32, DXF, 68+ hatch patterns, NURBS splines, ECMAScript scripting, CLI tools (`dwg2pdf`, `dwg2svg`) | Linux, macOS, Windows |
| [SolveSpace](https://solvespace.com/) | https://solvespace.com/ | GPLv3 | Parametric 2D/3D, constraint-based sketching, Boolean operations, exports STEP/DXF/SVG | Linux, macOS, Windows |
| [OpenSCAD](https://openscad.org/) | https://openscad.org/ | GPL-2.0 | Script-only 3D CAD, CSG modeling, exports STL/DXF/SVG | Linux, macOS, Windows |
| [BRL-CAD](https://brlcad.org/) | https://brlcad.org/ | LGPL | Ray-tracing-based solid modeling, CSG, military-grade precision | Linux, macOS, Windows |
| [Structural CAD Analyzer](https://github.com/serhanapak/pafta_araci) | https://serhanapak.github.io/pafta_araci/ | MIT | Reviews columns, beams, wall candidates and grids in structural floor plans (DXF, DWG with reader) | Windows, Linux, macOS (Apple Silicon) |

### Commercial

| Name | URL | Price | Key Features | Platforms |
|------|-----|-------|-------------|-----------|
| [AutoCAD](https://www.autodesk.com/products/autocad) | https://www.autodesk.com/products/autocad | ~$260/mo or ~$1,975/yr | Industry-standard 2D/3D drafting, extensible via plugins/APIs, DWG native | Windows, macOS, Web |
| [AutoCAD Architecture](https://www.autodesk.com/products/autocad-architecture) | https://www.autodesk.com/products/autocad-architecture | Included with AutoCAD | Architecture-specific objects (walls, doors, roofs), room schedules, Xref management | Windows, macOS |
| [Revit](https://www.autodesk.com/products/revit) | https://www.autodesk.com/products/revit | Subscription | BIM authoring, coordinated plans/sections/schedules, Dynamo automation, cloud worksharing | Windows |
| [ArchiCAD](https://graphisoft.com/) | https://graphisoft.com/ | From ~$201/mo | Full BIM, parametric components, real-time collaboration (BIMcloud), rendering | Windows, macOS |
| [BricsCAD](https://www.bricsys.com/) | https://www.bricsys.com/ | From ~$314/yr (Lite) | BIM with AI-assisted data extraction, full DWG compatibility, 2D/3D | Windows, macOS, Linux |
| [SketchUp](https://www.sketchup.com/) | https://www.sketchup.com/ | From ~$129/yr (Go) | Push/Pull 3D modeling, 3D Warehouse library, Layout for 2D sheets | Windows, macOS, Web |
| [DraftSight](https://www.draftsight.com/) | https://www.draftsight.com/ | From ~$299/yr (Pro) | 2D drafting, basic 3D, cloud collaboration, macro scripting | Windows, macOS, Linux |
| [ZWCAD](https://www.zwsoft.com/) | https://www.zwsoft.com/ | ~$899 (Lifetime) | Native DWG/DXF, point cloud support, multi-core optimization | Windows, Linux |
| [NanoCAD](https://nanocad.com/) | https://nanocad.com/ | Free (entry) / From ~$289/yr | Native DWG, 2D/3D, third-party add-ins | Windows |

---

## Web-Based Floor Plan Editors

| Name | URL | Price Model | Key Features |
|------|-----|-------------|-------------|
| [Floorplanner](https://floorplanner.com/) | https://floorplanner.com/ | Free tier + paid | Drag-and-drop 2D with instant 3D, auto-furnish, web sharing |
| [Planner 5D](https://planner5d.com/) | https://planner5d.com/ | Free + premium | AI plan recognition, 1-click 3D/VR/walkthroughs, cloud sync |
| [RoomSketcher](https://www.roomsketcher.com/) | https://www.roomsketcher.com/ | Free + paid plans | 2D/3D, Live 3D walkthroughs, 360° photos, next-day redraw service |
| [HomeByMe](https://www.homebyme.com/) | https://www.homebyme.com/ | Free + premium | Instant 2D-to-3D, photorealistic renders, guided design workflow |
| [Homestyler](https://www.homestyler.com/) | https://www.homestyler.com/ | Free + premium | Drag-and-drop planner, one-click 3D preview, large furniture catalog |
| [Cedreo](https://www.cedreo.com/) | https://www.cedreo.com/ | Paid (pro-focused) | Simultaneous 2D/3D, site/elevation/roof planning, fast renders |
| [Space Designer 3D](https://www.spacedesigner3d.com/) | https://www.spacedesigner3d.com/ | Tiered plans | 2D sketch to 3D, multi-story design, DXF export, blueprint tracing |
| [Sweet Home 3D Online](http://www.sweethome3d.com/SweetHome3dJSOnline/) | http://www.sweethome3d.com/ | Free (GPL-2.0) | 2D drafting with instant 3D, importable furniture libraries |
| [Roomle](https://www.roomle.com/) | https://www.roomle.com/ | Enterprise | Real-time 3D, product configurators, web embed + AR viewer |

---

## Mobile Apps

| App | URL | Platforms | Price | Key Features |
|-----|-----|-----------|-------|-------------|
| [magicplan](https://www.magicplan.app/) | https://www.magicplan.app/ | iOS, Android | Free + IAP | AR-based floor plan generation via camera, exports DXF/PDF/JPG/JSON |
| [Floor Plan Creator](https://www.floorplancreator.net/) | https://www.floorplancreator.net/ | Android | Free + Pro | 2D floor plan drawing, DXF export, 3D view, standalone (no cloud needed) |
| [Planner 5D](https://planner5d.com/) | https://planner5d.com/ | iOS, Android | Free + premium | AI recognition, 2D/3D switching, item catalog, cloud sync |
| [RoomSketcher](https://www.roomsketcher.com/) | https://www.roomsketcher.com/ | iOS, Android | Free + paid | Live 3D, 3D Photos, measurement tools, web account required |
| [Live Home 3D](https://www.livehome3d.com/) | https://www.livehome3d.com/ | macOS, Windows, iOS | Paid | 2D drafting with automatic 3D, AR walkthrough on iOS, 360° panoramas |
| [Shapr3D](https://www.shapr3d.com/) | https://www.shapr3d.com/ | iPad, Windows, macOS | Free + Professional | Parametric 3D modeling, Apple Pencil support, Parasolid kernel |
| [CAD Reader](https://www.cadreader.com/) | https://www.cadreader.com/ | iOS, Android | Free + Pro | DWG/DXF viewer with measurement and markup, supports up to DWG 2023 |
| [DWG FastView](https://www.gstarcad.net/dwgfastview/) | https://www.gstarcad.net/dwgfastview/ | iOS, Android | Free + Pro | DWG/DXF viewer and editor, cloud storage sync (by Gstarsoft) |

---

## Libraries & SDKs

### Python

| Library | URL | License | Description |
|---------|-----|---------|-------------|
| [ezdxf](https://github.com/mozman/ezdxf) | https://github.com/mozman/ezdxf | MIT | Create/read/modify DXF (AC1009 through AC1032). Pure Python with Cython optimizations. |
| [CadQuery](https://github.com/CadQuery/cadquery) | https://github.com/CadQuery/cadquery | Apache-2.0 | Parametric 3D CAD on OpenCASCADE. Exports STEP, DXF, STL, SVG. |
| [Build123d](https://github.com/gumyr/build123d) | https://github.com/gumyr/build123d | BSD-2-Clause | Parametric CAD on OpenCASCADE. Sketching, part modeling, assemblies. |
| [IfcOpenShell-Python](https://github.com/IfcOpenShell/IfcOpenShell) | https://github.com/IfcOpenShell/IfcOpenShell | LGPL | IFC parsing, geometry extraction, model creation. Built on OpenCASCADE. |
| [pythonOCC](https://github.com/tpaviot/pythonocc-core) | https://github.com/tpaviot/pythonocc-core | LGPL-3.0 | Python bindings for OpenCASCADE. B-Rep modeling, STEP/IGES import/export. |
| [Shapely](https://shapely.readthedocs.io/) | https://shapely.readthedocs.io/ | BSD-3-Clause | Planar geometry (points, lines, polygons) manipulation. Based on GEOS. |
| [dxfgrabber](https://github.com/mozman/dxfgrabber) | https://github.com/mozman/dxfgrabber | MIT | DXF reader library. Reads entities, layers, blocks, header variables. |
| [Trimesh](https://github.com/mikedh/trimesh) | https://github.com/mikedh/trimesh | MIT | Load and analyze triangular meshes. STL, OBJ, OFF, PLY, glTF support. |
| [PyVista](https://github.com/pyvista/pyvista) | https://github.com/pyvista/pyvista | MIT | 3D visualization and mesh analysis built on VTK. |
| [occwl](https://github.com/benny-137/occwl) | https://github.com/benny-137/occwl | MIT | OpenCASCADE wrapper with NumPy integration. Fluent API for CAD operations. |

### JavaScript / TypeScript

| Library | URL | License | Description |
|---------|-----|---------|-------------|
| [maker.js](https://github.com/microsoft/maker.js) | https://github.com/microsoft/maker.js | MIT | 2D line drawings for CNC/laser cutting. Exports DXF and SVG. Node.js + browser. |
| [dxf-parser](https://github.com/gdsestimating/dxf-parser) | https://github.com/gdsestimating/dxf-parser | MIT | JavaScript DXF file parser. Outputs JSON compatible with three-dxf. |
| [three-dxf](https://github.com/gdsestimating/three-dxf) | https://github.com/gdsestimating/three-dxf | MIT | Renders DXF files in the browser using Three.js. |
| [three-cad-viewer](https://github.com/bernhard-42/three-cad-viewer) | https://github.com/bernhard-42/three-cad-viewer | MIT | CAD viewer for tessellated geometry. Supports STEP, STL, BREP, glTF. |
| [OpenJSCAD](https://github.com/jscad/OpenJSCAD.org) | https://github.com/jscad/OpenJSCAD.org | MIT | OpenSCAD-like modeling in JavaScript. CSG-based. Runs in browser and Node.js. |
| [xeokit SDK](https://github.com/xeokit/xeokit-sdk) | https://github.com/xeokit/xeokit-sdk | Apache-2.0 | WebGL BIM viewer. Loads IFC, glTF, 3D Tiles. Section planes, object picking. |
| [homeRoughEditor](https://github.com/ekymo/homeRoughEditor) | https://github.com/ekymo/homeRoughEditor | — | SVG-based floorplan editor for the web. |

### C / C++

| Library | URL | License | Description |
|---------|-----|---------|-------------|
| [OpenCASCADE (OCCT)](https://github.com/Open-Cascade-SAS/OCCT) | https://github.com/Open-Cascade-SAS/OCCT | LGPL-2.1 | C++ CAD/CAM/CAE library. 3D surfaces/solids, STEP/IGES/BREP/STL, visualization, Boolean ops. |
| [CGAL](https://github.com/CGAL/cgal) | https://github.com/CGAL/cgal | GPL/LGPL dual | Computational geometry: 2D/3D Boolean ops, triangulation, mesh generation, Voronoi, convex hulls. |
| [LibreDWG](https://www.gnu.org/software/libredwg/) | https://www.gnu.org/software/libredwg/ | GPL-3.0 | C library for reading/writing DWG (R11 through R2018). CLI tools: `dwgread`, `dwgwrite`, `dwg2SVG`. |
| [dxflib](https://www.qcad.org/en/dxflib) | https://www.qcad.org/en/dxflib | GPL-2.0 / Commercial | C++ DXF read/write library. Used by QCAD and LibreCAD. DXF R12 through R2000. |
| [libdxfrw](https://github.com/LibreCAD/libdxfrw) | https://github.com/LibreCAD/libdxfrw | GPL-2.0 | C++ DXF library. Maintained by LibreCAD project. |
| [ODA Platform (Teigha)](https://www.opendesign.com/) | https://www.opendesign.com/ | Proprietary | Commercial SDK for DWG/DXF/BIM. Used by non-Autodesk CAD vendors. 600+ member companies. |

### Geometry Engines & Constraint Solvers

| Name | URL | License | Description |
|------|-----|---------|-------------|
| [D-Cubed 2D DCM](https://www.siemens.com/en-us/products/plm-components/d-cubed/2d-dcm/) | https://www.siemens.com/ | Proprietary | Commercial 2D constraint manager by Siemens. Used by SolidWorks, Autodesk, and others. |
| [pygeosolve](https://github.com/SeanDS/pygeosolve) | https://github.com/SeanDS/pygeosolve | MIT | Geometric constraint solver using SciPy optimization. |

---

## File Formats

### 2D Exchange

| Format | Extension | Type | Notes |
|--------|-----------|------|-------|
| [DWG](https://en.wikipedia.org/wiki/.dwg) | `.dwg` | Binary/ASCII | Native AutoCAD format. Versions R11–R32 (2023). Proprietary (Autodesk). |
| [DXF](https://en.wikipedia.org/wiki/AutoCAD_DXF) | `.dxf` | ASCII/Binary | Drawing Interchange Format. Widest CAD interoperability support. |
| [SVG](https://www.w3.org/TR/SVG/) | `.svg` | XML | 2D vector graphics. Browser-native. Commonly used for floor plan display. |
| [PDF](https://en.wikipedia.org/wiki/PDF) | `.pdf` | Binary | Scaled drawing output. Many CAD tools support vector PDF import. |

### 3D Exchange

| Format | Extension | Type | Notes |
|--------|-----------|------|-------|
| [STEP](https://en.wikipedia.org/wiki/ISO_10303) | `.step`, `.stp` | ASCII | ISO 10303 (AP203, AP214, AP242). Widest 3D CAD interoperability. |
| [IGES](https://en.wikipedia.org/wiki/IGES) | `.iges`, `.igs` | ASCII | Older format, largely superseded by STEP. |
| [STL](https://en.wikipedia.org/wiki/STL_(file_format)) | `.stl` | ASCII/Binary | Triangular mesh only. No color/metadata. 3D printing standard. |
| [OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file) | `.obj` + `.mtl` | ASCII | Geometry + materials + UV textures. Visualization/rendering. |
| [glTF](https://www.khronos.org/gltf/) | `.gltf`, `.glb` | JSON/Binary | 3D asset exchange. PBR materials, animations, metadata. |
| [3MF](https://3mf.io/) | `.3mf` | XML (ZIP) | Color, material, multi-object. Modern 3D printing format. |

### BIM

| Format | Extension | Type | Notes |
|--------|-----------|------|-------|
| [IFC](https://technical.buildingsmart.org/standards/ifc/) | `.ifc`, `.ifcXML` | ASCII/XML | Open (buildingSMART, ISO 16739). Walls, slabs, doors, windows, property sets. |
| [DGN](https://en.wikipedia.org/wiki/DGN) | `.dgn` | Binary/ASCII | Bentley MicroStation native. V7/V8. Infrastructure and civil engineering. |
| [RVT](https://en.wikipedia.org/wiki/Autodesk_Revit) | `.rvt` | Binary | Revit native BIM format. Requires Revit or conversion tools. |
| [IDS](https://ids.buildingsmart.org/) | `.ids` | XML | Information Delivery Specification. IFC model validation. |
| [CityGML](https://www.ogc.org/standards/citygml) | `.gml` | XML | OGC standard. 3D city and building models. Urban planning and GIS. |

---

## Communities & Resources

- [FreeCAD Forum](https://forum.freecad.org/) — Active community with 100K+ posts
- [FreeCAD Discord](https://discord.gg/6DJpngzN7b) — Real-time chat for FreeCAD users
- [/r/Floorplan](https://www.reddit.com/r/floorplan/) — Reddit community (100K+ members)
- [/r/cad](https://www.reddit.com/r/cad/) — General CAD discussion
- [/r/blenderbim](https://www.reddit.com/r/blenderbim/) — Blender + BIM community
- [GrabCAD Library](https://grabcad.com/library) — 400K+ free CAD models
- [buildingSMART International](https://www.buildingsmart.org/) — IFC/openBIM standards body
- [OpenDesign Alliance](https://www.opendesign.com/) — 600+ member companies for DWG/DXF interoperability

## Related Awesome Lists

- [awesome-cad](https://github.com/Grsmto/awesome-cad) — Curated list of CAD resources, libraries, and tools
- [awesome-architecture](https://github.com/maleck13/awesome-architecture) — Resources for architects, including CAD and BIM tools
- [awesome-interior-design](https://github.com/mrspartak/awesome-interior-design) — Interior design resources, space planning, furniture layout tools
