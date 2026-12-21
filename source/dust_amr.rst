Dust on Refined Meshes
======================

On a mesh with :doc:`smr` or :doc:`amr`, the dust particles of :doc:`dust` become
*refinable clouds*: each particle has a hat-shaped (piecewise linear) mass profile whose
width is the cell size of its level. On a uniform mesh a cloud deposits exactly as a TSC
particle.

.. code-block:: text

   <dust>
   amr_pic        = refinable_cloud   # refinable_cloud (default) or instant_switch
   refinable_mode = default           # default, careful_merge or split_only

``amr_pic = instant_switch`` keeps point particles instead, whose TSC kernel takes the
cell size of the MeshBlock that owns them; it needs no further keys (with AMR in 2D it
runs on one MPI rank only).

Split, merge and resample
-------------------------

- **Split (S).** A cloud that enters a finer region is split into up to 3 children per
  direction (9 in 2D, 27 in 3D) whose sum is exactly the parent. Children inherit the
  parent's velocity, so the deposited mass and momentum do not change.
- **Merge (G).** Where the mesh is coarse again, groups of fine clouds are merged into
  clouds of the coarser level. A group is merged only if the velocity error moves the
  merged cloud by less than ``cloud_merge_alpha`` cells within a stopping time (at most
  :math:`1/\Omega`), and the
  change of the deposited density in one pass stays below ``cloud_merge_budget``.
- **Resample (R).** Where many clouds pile up (dense clumps, fine clouds left in a coarse
  region), the clouds of a small patch are replaced by fewer clouds with the same mass,
  momentum and deposited density, each at most ``cloud_resample_eta`` times the nominal
  cloud mass of its level.

G and R run on a schedule; ``refinable_mode`` selects which stages are active:

.. list-table::
   :header-rows: 1
   :widths: 20 30 50

   * - ``refinable_mode``
     - Stages
     - Use
   * - ``default``
     - S + G + R
     - Nonlinear runs on adaptive meshes.
   * - ``careful_merge``
     - S + G + R with quiet-state protections, plus the exact re-merge of unmoved
       families (not in a 3D shearing box)
     - Linear tests and quiet states.
   * - ``split_only``
     - S only
     - Clouds that mostly move into finer regions (e.g. a collapsing sphere).

.. note::

   ``default`` can disturb weak linear modes; use ``careful_merge`` or ``split_only``
   for linear tests.

Refinement on dust density
--------------------------

With ``refinement = adaptive`` and ``<amr_criterion0>/method = user``, MeshBlocks are
refined where the dust density exceeds a threshold:

.. code-block:: text

   <dust>
   amr_density_trigger  = true
   amr_rho_units        = code   # thresholds in code units
   amr_rho_refine       = 64     # refine a level-l block where rho_d >= 64 * 4^l
   amr_rho_level_factor = 4
   amr_rho_derefine     = 32     # coarsen a level-l block below 32 * 4^(l-1)
   amr_rho_buffer       = 2      # buffer cells around the dense cells

Static meshes use the usual ``<refined_regionN>`` blocks.

Parameters
----------

All in ``<dust>``. The values marked (P) are presets of ``refinable_mode``; a key given
explicitly overrides the preset, and the resolved set is printed at start-up.

.. list-table::
   :header-rows: 1
   :widths: 34 22 44

   * - Key
     - Default
     - Meaning
   * - ``amr_rho_units``
     - ``code``
     - Thresholds in code units, in units of the mean dust density (``mean``), or of the
       Roche density :math:`9\Omega^2/4\pi G` (``roche``; needs
       ``<shearing_box>/omega0`` and ``<gravity>/four_pi_G``).
   * - ``amr_rho_refine``, ``amr_rho_derefine``
     - (required)
     - Refine a level-:math:`l` block at ``refine`` :math:`\times f^l`, coarsen it below
       ``derefine`` :math:`\times f^{l-1}`, with :math:`f` = ``amr_rho_level_factor``.
   * - ``amr_rho_level_factor``
     - ``1``
     - Growth of the thresholds per level.
   * - ``amr_rho_refine_levels``
     - (none)
     - Explicit, increasing refinement thresholds, one per refined level (e.g.
       ``64 256 5120``), instead of the factor; starts with ``amr_rho_refine``. A block
       coarsens below ``derefine/refine`` times the threshold of the level below.
   * - ``amr_rho_buffer``
     - ``2``
     - Buffer cells around dense cells.
   * - ``cloud_split_max_level``
     - (no limit)
     - Clouds split up to this level only; on finer levels they keep their mass and
       follow the cell size of the mesh.
   * - ``cloud_merge`` (P)
     - on
     - Stage G (off in ``split_only``).
   * - ``cloud_merge_alpha`` (P)
     - ``0.05`` (2D), ``0.2`` (3D)
     - G velocity tolerance, in cells moved within one stopping time.
   * - ``cloud_merge_budget`` (P)
     - ``0.3``
     - Limit on the change of the deposited density in a G pass (``-1``: no limit).
   * - ``cloud_merge_budget_kappa`` (P)
     - ``0``
     - Makes the G budget relative to the local structure (``1`` in ``careful_merge``).
   * - ``cloud_merge_stencil`` (P)
     - off
     - Exact re-merge of complete, unmoved families (on in ``careful_merge``; not
       available in a 3D shearing box).
   * - ``cloud_merge_dt_omega`` or ``cloud_merge_interval`` (P)
     - ``0.25`` or ``10``
     - G every ``dt_omega``:math:`/\Omega` (the default in a shearing box) or every N
       cycles (the default otherwise). Giving one of the two selects that mode.
   * - ``cloud_resample`` (P)
     - on
     - Stage R (off in ``split_only``).
   * - ``cloud_resample_eta`` (P)
     - ``1.5``
     - R mass cap, in units of the nominal cloud mass of the level.
   * - ``cloud_resample_eta_levels``
     - (none)
     - ``auto`` (a cap that grows with the level) or a list of caps per level, e.g.
       ``2 2.83 4 4``.
   * - ``cloud_resample_cold_alpha`` (P)
     - ``0``
     - R leaves cold (single-velocity) patches alone (``0.05`` in ``careful_merge``).
   * - ``cloud_resample_dt_omega`` or ``cloud_resample_interval`` (P)
     - ``0.25`` or ``625``
     - R every ``dt_omega``:math:`/\Omega` or every N cycles, as for G.
       ``cloud_resample_dt`` gives the interval in code time instead.
   * - ``cloud_resample_schedule_reset``
     - ``false``
     - ``true`` lets a restart change the R schedule; otherwise the plan stored in the
       restart file stays.

Notes
-----

- The shearing box works with SMR and AMR for hydrodynamics and dust. MHD with
  shear-periodic boundaries runs on a uniform mesh only.
- ``max_nmb_per_rank`` is preallocated: set it close to the number of MeshBlocks the run
  can reach, not far above.
- A continuous size distribution cannot be used with refinable clouds.
- In the dust problem generators, ``<problem>/cloud_root_random = true`` (the default with
  refinable clouds) places ``ppc_N`` parent particles per root cell
  (``root_placement = random`` or ``lattice``), and each parent is split onto the
  MeshBlocks it overlaps. With the same root grid, placement and ``random_seed``, uniform
  and refined runs start from the same samples.

Examples
--------

- ``inputs/dust_amr/ba2d_amr.athinput``: 2D streaming instability, run BA of Bai & Stone
  (2010), with five AMR levels refined on the dust density.
- ``inputs/dust/cloud_imex3d_wave.athinput``: 3D damped dusty wave with ``imex``, uniform
  or with a refined region.
- ``inputs/dust_amr/nsh2d_sched_amr.athinput``: three-species drift equilibrium
  (Nakagawa et al. 1986) with a region that is refined and coarsened.
- ``inputs/shearing_box/hydro_shwave_amr.athinput``: gas-only shearing wave (Johnson &
  Gammie 2005) in a 3D shearing box with AMR.
