# City Wind Visualization System

UE5-based urban wind-field visualization system for large-scale CFD data, developed as an NTUST CSIE capstone project in collaboration with Architecture and Building Research Institute, Ministry of the Interior.

## Project Snapshot

This project turns large-scale urban CFD data into an interactive visualization workflow in Unreal Engine 5. The system combines octree-based data optimization, metadata-driven asset retrieval, GPU-based streamline rendering, and ArcGIS geospatial alignment for real-time exploration of city wind fields.

### Portfolio Summary

- Built an interactive urban wind visualization system in UE5 for large-scale structured CFD datasets.
- Implemented an octree-based data organization pipeline to reduce latency when handling datasets beyond the practical range of conventional workflows.
- Integrated Compute Shader, fourth-order Runge-Kutta streamline tracing, and ArcGIS coordinate alignment with WGS84 and TWD97.

## Cover

![Project cover](docs/images/cover.png)

## Demo

[Demo Video (MP4)](docs/videos/demo.mp4)

![Demo preview](docs/images/demo-preview.gif)

## Overview

This project focuses on interactive visualization of city-scale wind simulation data under two practical constraints:

- volumetric data is too large for naive desktop workflows
- analysis must remain spatially aligned with real-world map context

The system combines:

- structured-grid data optimization with an octree-based organization
- GPU rendering in Unreal Engine 5
- ArcGIS-based geospatial integration
- multiple visualization modes for streamline and sectional analysis

## Key Results

- Targets datasets larger than the previous practical workflow by more than 15x, based on the project report.
- Reduces runtime overhead by combining octree-based data reorganization with metadata-driven retrieval.
- Enables interactive 3D flow inspection in UE5 through GPU-accelerated rendering.
- Connects simulation data with real-world map context through ArcGIS, WGS84, and TWD97 coordinate handling.

## Problem Statement

Traditional software pipelines become slow once the wind-field dataset grows beyond the practical scale of standard tooling. According to the project report, the system targets data volumes exceeding the previous manageable workload by more than 15x.

The main bottlenecks are:

- large 3D structured-grid storage cost
- slow region-based retrieval and scene switching
- limited interactivity during flow exploration
- lack of direct integration between CFD data and GIS context

## Core Contributions

### 1. Data Optimization for Large-Scale 3D Grids

The project reorganizes 3D structured-grid data using an octree-based method described in the report as a complete octree Euler method.

Design goals:

- reduce redundant data footprint
- improve spatial lookup efficiency
- support selective loading instead of full-volume loading
- keep the dataset usable for interactive rendering

This allows the runtime to work on subsets of the simulation space rather than treating the full dataset as a monolithic asset.

### 2. Metadata Framework

The report explicitly introduces a metadata framework to improve data management and lookup efficiency.

The metadata layer is used to:

- register simulation assets and packaged resources such as `.Pak`
- index data by scenario, region, and visualization context
- reduce manual dataset handling overhead
- support flexible retrieval at runtime

In practice, this means the visualization pipeline can resolve only the required data block for the current user action, instead of scanning the entire dataset each time.

Example metadata fields:

- `dataset_id`
- `region_id`
- `coordinate_system`
- `time_step`
- `variable_name`
- `grid_resolution`
- `resource_path`
- `visualization_mode`

### 3. GPU-Accelerated Rendering in UE5

The rendering pipeline is built on Unreal Engine 5 and uses GPU acceleration for 3D flow visualization.

The report highlights:

- UE5 GPU-based rendering
- Compute Shader integration
- time-step-controlled flow visualization
- fourth-order Runge-Kutta integration for streamline tracing

This design moves flow-field evaluation closer to the GPU and improves responsiveness when the user explores the scene interactively.

## Rendering Pipeline

### Static Streamlines

Static streamlines are used to inspect the global flow structure in a fixed state.

Pipeline summary:

1. load the requested wind-field subset
2. sample the local vector field
3. integrate streamline paths from seed points
4. render the resulting 3D geometry in UE5

### Dynamic Streamlines

Dynamic streamlines extend the same idea with adjustable time-step control.

The report states that streamline integration uses:

- Compute Shader
- time-step updates
- fourth-order Runge-Kutta

This is the core technical improvement for interactive flow exploration because it avoids a purely CPU-side integration loop for dense 3D visualization workloads.

### Sectional Scalar Visualization

The system also supports sectional visualization for scalar analysis.

Based on the report, the implementation uses:

- UE5 material custom nodes
- HLSL logic
- interpolated sampling over 3D data

Conceptually, the slice pipeline works as follows:

1. define a section plane in world space
2. map the sample position into the simulation grid
3. interpolate scalar values from neighboring samples
4. color-map the result for contour-style inspection

## Geospatial Integration

The system integrates ArcGIS Maps SDK for Unreal Engine to place CFD data in a real urban map context.

The report specifically mentions:

- ArcGIS integration
- WGS84
- TWD97

This part of the pipeline handles coordinate conversion between the global geospatial reference and Taiwan's local engineering coordinate standard, which is necessary for aligning simulation data with administrative regions and city models.

## System Architecture

```text
Wind Simulation Data
  -> Structured Grid Parsing
  -> Octree-Based Data Reorganization
  -> Metadata Registration
  -> Region / Scenario Retrieval
  -> GPU Sampling and Integration
  -> UE5 Rendering
  -> ArcGIS Geospatial Alignment
```

## Architecture Diagram

![System architecture](docs/images/architecture.png)

## Visualization Showcase

### Static Streamlines

![Static streamlines](docs/images/static-streamlines.png)

### Dynamic Streamlines

![Dynamic streamlines](docs/images/dynamic-streamlines.png)

### Sectional Visualization

![Sectional visualization](docs/images/sectional-view.png)

## Technical Highlights

- Handles urban wind-field datasets at a scale beyond traditional desktop workflows, with the report targeting more than 15x the previously manageable data volume.
- Uses an octree-based structured-grid optimization method to reduce retrieval and loading overhead.
- Introduces a metadata framework for flexible indexing and asset management.
- Implements GPU-accelerated flow visualization in Unreal Engine 5.
- Uses fourth-order Runge-Kutta for more stable streamline integration.
- Integrates ArcGIS Maps SDK for Unreal Engine with WGS84 and TWD97 coordinate handling.
- Supports static streamlines, dynamic streamlines, and sectional slice visualization.

## Repository Scope

This repository documents the system design and technical approach of the project. Depending on academic-industry disclosure constraints, the public version may exclude:

- proprietary wind datasets
- packaged runtime assets such as `.Pak`
- confidential project-specific source code
- full deployment resources from the industry collaboration

If parts of the implementation cannot be released, the repository can still serve as a technical portfolio through:

- architecture diagrams
- algorithm descriptions
- pseudocode
- demo videos
- screenshots of the visualization modes

## Tech Stack

- Unreal Engine 5
- Compute Shader
- HLSL
- ArcGIS Maps SDK for Unreal Engine
- 3D structured-grid data pipeline

## Author

Tung-Yen Chuang  
Department of Computer Science and Information Engineering  
National Taiwan University of Science and Technology
