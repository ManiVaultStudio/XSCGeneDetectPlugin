# XSCGeneDetectPlugin

A ManiVault view for cross-species gene-expression analysis driven by a cell selection. It compares expression in selected and unselected cells, ranks genes, summarizes species/hierarchy context, and creates derived point, cluster, and tree-oriented data for linked exploration.

## Inputs and workflow

The view is designed around a main expression `Points` dataset, an embedding `Points` dataset, a species `Cluster` dataset, hierarchy/cell-type cluster data, and a reference `XSCTree`. Dataset relationships and naming/ordering must be compatible: in particular, the selected hierarchy and species memberships need to refer to the same underlying cells, and species labels must correspond to the tree leaves. The precise checks and outputs are implemented in the analysis/data/tree code linked below.

## Follow the implementation

- [`src/XSCGeneDetectPlugin.cpp`](src/XSCGeneDetectPlugin.cpp): plugin registration and view integration.
- [`src/SettingsAction.Ui.inl`](src/SettingsAction.Ui.inl): action setup and UI wiring.
- [`src/SettingsAction.Analysis.inl`](src/SettingsAction.Analysis.inl): selection-driven expression calculations and gene ranking.
- [`src/SettingsAction.Data.inl`](src/SettingsAction.Data.inl): derived datasets, tables, and data preparation.
- [`src/SettingsAction.Tree.inl`](src/SettingsAction.Tree.inl): tooltip, species-count, and tree-distance helpers.
- [`src/SettingsAction.Serialization.inl`](src/SettingsAction.Serialization.inl): saved action state.
- [`CMakeLists.txt`](CMakeLists.txt): Qt/ManiVault and tree data dependencies.

## Build

Build with CMake 3.22+ in a ManiVault development environment with Qt 6 Widgets, WebEngineWidgets, and Concurrent; ManiVault Core, PointData, and ClusterData; and both `XSCTreeData` and `XSCTreeMetaData` available at build and runtime. The plugin target requests C++17; ManiVault targets may raise the effective standard to C++20. `MV_CSCTD_INSTALL_DIR` and `MV_CSCTMD_INSTALL_DIR` can identify their installations, while `XSCTREEDATA_LINK_LIBRARY` and `XSCTREEMETADATA_LINK_LIBRARY` can override the library paths.

```powershell
cmake -S . -B build -DManiVault_INSTALL_DIR="C:/Path/To/ManiVault"
cmake --build build --config Release
```
