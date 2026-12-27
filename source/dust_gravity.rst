Dust and Gas Self-Gravity
=========================

The ``<gravity>`` block with ``enabled = true`` switches on the self-gravity of the dust,
of the gas, or of both. The Poisson equation is solved with a multigrid method that works
on uniform and refined meshes (SMR and AMR), in the (stratified) shearing box and with
MPI.

.. code-block:: text

   <gravity>
   enabled     = true
   source      = dust       # dust, gas or both
   four_pi_G   = 0.05
   vertical_bc = isolated   # periodic, or isolated in x3

The dust mass is deposited with the same particle shapes as the drag; the acceleration is
gathered at the particles and applied as a kick–drift–kick around the step.

Parameters
----------

.. list-table::
   :header-rows: 1
   :widths: 26 20 54

   * - Key
     - Default
     - Meaning
   * - ``enabled``
     - ``false``
     - Switch.
   * - ``four_pi_G``
     - (required)
     - :math:`4\pi G` in code units.
   * - ``source``
     - ``dust`` with dust, else ``gas``
     - Matter that sources the field: ``dust``, ``gas`` or ``both``.
   * - ``kick``
     - = ``source``
     - Matter that feels the field: ``dust``, ``gas`` or ``both``.
   * - ``vertical_bc``
     - ``periodic``
     - ``isolated``: open (vacuum) boundary of the potential in x3; 3D only.
   * - ``solver``
     - ``multigrid``
     - The only solver at present.
   * - ``rtol``
     - ``1e-10``
     - Relative tolerance of the solve.
   * - ``max_iterations``
     - ``150``
     - Iteration limit of the solve.
   * - ``cfl``
     - ``0.25``
     - Safety factor of the time-step limits from the acceleration and the free-fall
       time.
   * - ``gmres_restart``, ``coarse_phase_quantum``, ``phase_pattern_padding``
     - ``24``, ``1``, ``2``
     - Solver constants (Krylov restart length; rounding of the shear phase on the
       coarse levels; spare entries per matrix row for shear updates).

Notes
-----

- Dust as a source or in ``kick`` requires 3D; gas-only gravity also runs in 2D.
- The active MeshBlock dimensions must be powers of two (at least 8 with
  ``vertical_bc = isolated``). Non-periodic x3 boundaries of the gas require
  ``vertical_bc = isolated``.
- The root grid can have any number of MeshBlocks in each direction. For best performance,
  root cell numbers that are powers of two or :math:`3\times2^k` are strongly recommended;
  :math:`5\times2^k` works but is somewhat slower. Keep the largest common power-of-two
  factor of the three numbers large (at least 32 or 64): a small one adds many cells to the
  vacuum zones above and below the box.
- An ideal gas as a source is supported only on a single level, in a box periodic in
  every direction without shear, with ``rk1``, ``rk2`` or ``rk3``; production runs are
  isothermal.
- ``variable = gravity`` writes the potential and the acceleration (``gravity_phi``,
  ``gravity_g1..3``).
- ``<dust>/amr_rho_units = roche`` gives the refinement thresholds of :doc:`dust_amr` in
  units of the Roche density.
- This solver is separate from the multigrid gravity selected by
  ``<hydro_srcterms>/self_gravity = true`` or ``<mhd_srcterms>/self_gravity = true``.
  Only one of the two can be used in a run; enabling both stops with a fatal error.

Switching self-gravity on at a restart
--------------------------------------

Self-gravity can be added when a run is restarted, by giving the new blocks in a small
input file together with the restart file (excerpt):

.. code-block:: bash

   ./athena -r rst/st.00014.rst -i si3d_strat_amr1280_selfgrav_restart.athinput

.. code-block:: text

   <gravity>
   enabled     = true
   source      = dust
   four_pi_G   = 0.05
   vertical_bc = isolated

   <mesh_refinement>
   num_levels   = 4                       # one more level for the collapse
   ncycle_check = 50                      # cycles between refinement checks

   <dust>
   amr_rho_refine_levels = 64 256 5120

Only the keys given change; everything else comes from the restart file. The full file,
``inputs/dust_amr/si3d_strat_amr1280_selfgrav_restart.athinput``, also changes the output
intervals and the resampling schedule; it continues
``inputs/dust_amr/si3d_strat_amr1280.athinput``.

Examples
--------

- ``inputs/dust_amr/dust_jeans_u128.athinput``: linear Jeans mode of gas and dust coupled
  by drag.
- ``inputs/dust_amr/dust_freefall_amr.athinput``: collapse of a cold dust sphere with AMR.
- ``inputs/dust_amr/dust_sg_shwave_u64.athinput``: self-gravitating shearing wave of dust
  (Johansen et al. 2007).
- ``inputs/hydro/self_gravity_shear_amr.athinput``: self-gravitating shearing wave of gas
  with AMR.
