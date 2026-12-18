tag: v2.3.0
name: v2.3.0
published_at: 2026-11-21T02:46:19Z
prerelease: False

PhysicsNeMo General Release v2.3.0

### Added

- Unified external aero recipe: adds AB-UPT surface, volume, and joint
  configurations calling the library model directly, configurable independent
  point-set sampling in `DomainMeshReader`, and grouped tensor outputs for
  unequal surface/volume point counts.

- The unified external aerodynamics recipe adds experimental SMART surface and volume templates.
- The unified external aerodynamics recipe adds experimental ISLA configs on
  DrivAerML (`isla_surface`, `isla_volume` and `isla_volume_joint`) and a
  `scheduler` config group. Each ISLA config reads the whole flow-domain
  boundary and fits one 80 GB GPU at its defaults.
- Adds the `FlipBoundaryOrientation` and `BoundaryCellsToPoints` mesh
  transforms to `physicsnemo.datapipes`. The first reverses the cell winding
  and stored normals of named boundaries, and the second adds a point-cloud
  boundary at drawn cells of another boundary, with those cells' fields and
  measures.
- Adds `physicsnemo.experimental.models.ab_upt.ABUPT`, an independent
  implementation with interacting surface/volume anchors, reusable query
  contexts, input scaling and chunked forward decoding, and a finite-difference
  vorticity helper that undoes coordinate and velocity scaling.

- `physicsnemo.mesh.sampling.sample_cells_systematic` draws a fixed number of
  a mesh's cells with probability proportional to their measure, with
  Horvitz-Thompson weights for unbiased sums. The sample is spread over the
  mesh, the same in every pose, bitwise the same from run to run on CPU and
  on CUDA, and compiles to one graph.
- `KNNScorer` and `DensityScorer` provide reusable out-of-distribution (OOD)
  scoring under `experimental.uq.ood`, with optional geometry descriptors.
  The examples keep scoring decisions in the application. Both scorers support
  weights-only tensor persistence. The k-nearest neighbors (kNN) scorer uses
  bounded distance blocks and leave-one-out reference scoring. The density
  scorer supports held-out calibration.
- `Mean` and `Variance` now support opt-in tensor-aware streaming with detached
  state, state combination, and `ShardTensor` reductions over declared
  observation axes.
  Existing metric constructors retain their behavior. Public `TensorAccumulator`
  and `StatisticRule` support custom statistics through `summarize`, `merge`, and
  `result` hooks, with built-in `MeanRule` and `VarianceRule`. `SumReduction`
  defines the type of the completed-reduction callback, including its `keepdim`
  argument. Fresh summaries transfer ownership to the accumulator. Variance
  merging reuses scratch storage while preserving both input states and rollback
  after failed updates. The examples cover weighted means, Gaussian process (GP)
  mixtures, Concrete Dropout, observables, and conformal calibration.
- Groups experimental scalar and field GP heads under `experimental.uq.gp`.
  Both this namespace and `experimental.uq` expose the heads without `gpytorch`;
  constructing a head raises an installation error if it is missing.
- Adds `GeoTransolver.forward_with_geometry_features` for predictions and detached
  geometry tokens in one pass, preserving the existing `forward` API.
- Strata depthwise conditioning convolutions automatically size vmap chunks
  to the 32-bit indexing limit via `DepthwiseConv(chunk_size="auto")`.
- `MeshDataset(cache_host=True)` reads each sample once and serves repeats from
  memory, for fitting runs on a few samples. `DomainMeshReader` gains
  `interior_n_points_range` to draw the interior point count for each sample,
  and `CenterMesh` gains `store_center_as` to keep the subtracted center in
  `global_data`.
- Adds a Rotor37 compressor blade example with GeoTransolver
  (`examples/cfd/rotor37_geotransolver`)
- Adds an experimental, independently implemented SMART operator with sampled
  geometry encoding, reusable latent contexts, and chunked field decoding.
- Adds `physicsnemo.experimental.uq.conformal`: post-hoc conformal prediction
  for spatio-temporal fields with `PointwiseCalibrator`,
  `FunctionalBandCalibrator`, `RiskControlCalibrator`, `ConformalPredictor`,
  `CoverageAccumulator`, `AbsoluteErrorScore`, `NormalizedErrorScore`,
  `QuantileRegressionScore`, and `AuxScale`. Custom scores subclass
  `NonconformityScore` and register with `register_score`; `check_score`
  tests them.
- Adds `physicsnemo.experimental.nn.shell_contact`: shell contact as pure
  functions over tensors (node-to-facet pair search with a Warp BVH broad
  phase and fused Warp narrow phase, crossing-aware signed gaps, edge
  features and tapers, penetration depths and rigid-wall clamp), and
  `physicsnemo.experimental.nn.geodesic_knn` (k-nearest neighbourhoods of a
  mesh along its edges; Euclidean ones use `physicsnemo.nn.functional.knn`).
- Adds `physicsnemo.experimental.models.deformer`: the DeFormer
  network (a GeoTransolver/FLARE backbone with static kNN-attention
  stages and a fused kernel) and its contact-aware corrector (message passing
  on the structural edges and on the contact edges discovered on a predicted
  shape).
- Adds the DeFormer crash surrogate to `examples/structural_mechanics/crash`:
  the time-conditional network and corrector wrappers, the three full-vehicle Yaris
  recipes (`px_yaris_deformer`, `px_yaris_deformer_corrector`,
  `px_yaris_geotransolver`), the body-in-white recipe `biw_yaris_deformer`
  and target-relative penetration metrics.

- Adds standalone FLARE++ attention and model APIs, with input-conditioned
  dynamic routing, plus a ``GALE_FPP`` backend for using the same mixer inside
  GeoTransolver.
- Adds `physicsnemo.datapipes.keys` and routes every config-driven field name
  in `physicsnemo.datapipes` through it, so a `"."` in a YAML field name
  (`"solution.pressure"`) addresses a leaf inside a nested `TensorDict`.
  Nested `Mesh` data no longer needs to be flattened before use.
- `DistributedManager.initialize(timeout=...)` accepts numeric seconds or a
  `timedelta` for the default process-group timeout. Explicit values override
  `PHYSICSNEMO_DIST_TIMEOUT_S`; unset or empty configuration keeps PyTorch's
  backend default. Invalid timeouts are rejected before initialization state
  changes, allowing corrected configuration to be retried.
- `MeshToDomainMesh` in `cell_centroids` mode records each source cell's
  complete effective measure on the interior under the mesh-owned
  `_effective_measure` point-data key, so
  integrals and weighted losses over the query points remain possible after
  the cells are gone.
- Unified external aero recipe: a sample can carry several prediction point
  sets with their own targets (`target_sources`), so branch models
  (`output_groups`) and single-decoder models (`output_sets`) can train on
  volume and surface points jointly; model configs can add such a set to any
  dataset with `extra_task`.
- Unified external aero recipe: `NonDimensionalizeByMetadata` gains
  `scale_geometry` so chained instances scale the geometry once; inference
  re-dimensionalizes with the field maps of every instance.
- Extends the diffusion module to support flow matching. The new API
  surface covers three pieces:
  - New losses in `physicsnemo.diffusion.metrics.losses` train against a
    flow/velocity target: `FlowMatchingLoss`, plus `WeightedFlowMatchingLoss`
    for an element-wise weight such as a binary mask. Their
    `MultiDiffusionFlowMatchingLoss` and
    `MultiDiffusionWeightedFlowMatchingLoss` counterparts provide patch-based
    flow-matching training on large spatial domains. `MultiDiffusionModel2D`
    and `MultiDiffusionPredictor` support both patch-based diffusion and flow
    matching during training and inference.
  - A dedicated `RectifiedFlowNoiseScheduler` in
    `physicsnemo.diffusion.noise_schedulers` provides a rectified-flow
    schedule.
  - Module-wide 