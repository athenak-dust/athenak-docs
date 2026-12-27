Dust
====

Introduction
------------

The dust module evolves Lagrangian dust particles coupled to the gas by drag, with
back-reaction on the gas. The particles are point particles (TSC deposit) on a uniform mesh
and *refinable clouds* on statically or adaptively refined meshes (see :doc:`dust_amr`).
Several species, power-law and continuous size distributions are supported, and the dust
and the gas can be self-gravitating (see :doc:`dust_gravity`).
The dust module is in the ``dust`` branch of
`athenak-dust/athenak <https://github.com/athenak-dust/athenak>`_ (synced with upstream
main); it is not yet part of the upstream repository.

The module works with non-relativistic hydrodynamics (not MHD) in 2D and 3D, with or
without the :doc:`shearing_box`, and needs at least two ghost zones. Back-reaction requires
an isothermal equation of state, and 3D runs require ``<time>/cfl_number <= 1/3``.

Enabling dust
-------------

Dust is enabled by a ``<particles>`` block with ``particle_type = dust`` and a ``<dust>``
block:

.. code-block:: text

   <time>
   integrator = imex2+       # imex2+ for coupling = imex, rk2 for coupling = pc2

   <particles>
   particle_type = dust
   pusher        = imex_dust

   <dust>
   coupling  = imex          # imex (default) or pc2
   nspecies  = 2
   tau_s_1   = 0.1           # stopping time of species 1 (code time)
   tau_s_2   = 1.0
   epsilon_1 = 0.5           # rho_d / rho_g of species 1
   epsilon_2 = 0.5
   ppc_1     = 4             # particles per cell of species 1
   ppc_2     = 4

The initial positions and velocities are set by the problem generator.

Species
-------

Species are numbered ``N = 1 .. nspecies``. All keys are in ``<dust>`` unless noted.

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Quantity
     - Keys
   * - Stopping time
     - ``tau_s_N`` (code time) or ``stokes_N`` (:math:`\Omega t_s`, with :math:`\Omega`
       from ``<shearing_box>/omega0`` or ``stokes_omega_ref``).
   * - Abundance
     - ``epsilon_N`` (:math:`\rho_d/\rho_g`; the midplane ratio in a stratified box) or
       ``Z_N`` (column ratio :math:`\Sigma_d/\Sigma_g`; stratified 3D only).
   * - Sampling
     - ``ppc_N``: particles of species ``N`` per root cell (an integer;
       ``<particles>/ppc`` is not used for dust).
   * - Layer thickness
     - ``<problem>/H_p_N``, ``H_p``, or ``H_p_min`` and ``H_p_max`` (required in
       stratified boxes).
   * - Power law
     - ``species_distribution = powerlaw``: ``tau_s_min``, ``tau_s_max`` (or
       ``stokes_min``, ``stokes_max``) spaced logarithmically, the total ``epsilon`` or
       ``Z`` split as :math:`t_s^q` with :math:`q` = ``mass_slope``, and
       ``ppc_per_species`` (all required).
   * - Continuous
     - ``species_distribution = continuous``: :math:`dM/d\ln t_s \propto t_s^q` on the
       same range, sampled by Monte Carlo; every particle
       carries its own stopping time and ``nspecies`` is the number of bins.
       ``continuous_sampling = log_uniform`` (default; equal numbers per
       :math:`\ln t_s`) or ``equal_mass`` (equal-mass particles). 3D point particles on a
       uniform mesh with ``<problem>/cloud_root_random = true`` only.

With ``Z_N``, ``column_normalization`` selects how the column is normalized: ``redraw``
(default; the whole column mass is placed inside the box), ``full_profile`` (the Gaussian
is cut at the box) or ``domain`` (the dust mass in the box is ``Z`` times the gas mass in
the box). The resolved species table is printed at start-up and stored in restart files.

Coupling and drag solver
------------------------

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - ``coupling``
     - Description
   * - ``imex`` (default)
     - Implicit drag inside the ``imex2+`` integrator. Stable for stiff drag
       (:math:`\Delta t \gg t_s`) and large dust-to-gas ratios.
   * - ``pc2``
     - Second-order predictor–corrector with the ``rk2`` integrator, after `Bai & Stone
       (2010) <https://ui.adsabs.harvard.edu/abs/2010ApJS..190..297B/abstract>`_.
       Explicit and cheaper per step; meant for :math:`t_s \gtrsim \Delta t`.

With ``coupling = imex``, ``drag_solver`` selects the implicit solve:

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - ``drag_solver``
     - Description
   * - ``dc1`` (default)
     - Cell-local solve plus one defect-correction sweep with the particles' own gather
       and deposit; second order in time for smooth, resolved drag.
   * - ``dc2``
     - Two sweeps: one more gather and deposit per stage, for a tighter coupled solution.
       Recommended for dense, self-gravitating clumps whose stopping time is comparable to
       or shorter than their dynamical time, where it reduces the error of the drag solve.
   * - ``local``
     - Cell-local solve only: the cheapest, but it can reduce the accuracy to first order
       in time with back-reaction.
   * - ``pcg``
     - Iterative solve of the coupled system; a reference for point particles on a
       uniform, periodic mesh.

As a guide to the cost: in a 3D AMR run with refinable clouds and self-gravity, a time
step with ``dc1`` cost about 1.3 times one with ``local``, and ``dc2`` about 1.2 times
``dc1``. The ratio depends on the share of the drag update in the step.

Other parameters
----------------

- ``back_reaction`` (default ``true``): the dust drags the gas.
- ``deposit`` (default ``tsc``): particle–mesh scheme of point particles; ``ngp``,
  ``cic`` or ``tsc``. Only ``tsc`` is supported with refinable clouds and with
  self-gravity, and it is the only one tested on refined meshes.
- ``dt_cfl`` (default ``0.5``): CFL number of the particle motion.
- ``stopping_time_mode``: ``species_fixed`` (default; one stopping time per species),
  ``particle_static`` (each particle keeps its own constant value; the default for a
  continuous distribution) or ``dynamic`` (per-particle values that the problem generator
  may change during the run).
- ``stiff_thresh`` (default off): with ``pc2`` and back-reaction, limits the next time
  step to this value divided by the largest drag feedback rate.
- ``particle_x3_bc``: ``outflow`` (default) or ``reflect`` (default at a reflecting gas
  wall) for dust at non-periodic x3 faces.
- ``compensated_push`` (default ``false``): compensated (Kahan) summation of the particle
  position update, at the cost of six more reals per particle; useful for linear tests,
  where rounding errors of the positions otherwise accumulate.

.. note::

   A restart file stores every parameter, including run-time defaults. A changed code
   default therefore does not apply to a restarted run unless the key is given again.
   When a restart changes ``coupling``, give ``<time>/integrator`` and ``drag_solver``
   explicitly. The species table must not change.

Outputs
-------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Output
     - Content
   * - ``file_type = pbin``
     - Every active particle: position, velocity, mass, species (from 0), stopping time,
       cloud shape (level and lobes) and 64-bit tag, plus a table of the MeshBlocks and the full input in the header. One
       file per output time, written with MPI-IO. ``precision = single`` (default) or
       ``double``. Reader: ``vis/python/pbin.py``.
   * - ``file_type = phst``
     - Particle history, one text line per output time: number of particles, mass,
       momentum, kinetic energy, vertical rms height, and the maximum dust density with
       its position and level. Reader: ``vis/python/phst.py``.
   * - ``file_type = bin``, ``variable = hydro_w`` (or ``hydro_u``)
     - Adds ``dust_total_rho`` and ``dust_total_mom1..3`` automatically when dust is
       present (``dust_total = false`` in the output block switches this off).
   * - ``variable = dust_total``
     - ``dust_total_rho`` and ``dust_total_mom1..3`` alone.
   * - ``variable = dust_species``
     - ``dust_sN_rho`` and ``dust_sN_mom1..3`` for every species.
   * - ``file_type = vtk``, ``vtk_dbl = true``
     - float64 mesh fields in ``vtk`` output (float32 is the default), for perturbations
       below float32 precision.

The dust fields are deposited with the run's own particle shapes, and are ordinary
variables in ``bin`` files (see :doc:`analysis`). ``precision = double`` writes float64
mesh fields.

Examples
--------

Each input file starts with a comment that describes the test.

- ``inputs/dust/dust_damping.athinput``: drag damping of several species in gas at rest
  (Krapp et al. 2024).
- ``inputs/dust/dusty_wave.athinput``: damped dusty sound wave (Laibe & Price 2011).
- ``inputs/dust/streaming_linA.athinput``: linear streaming-instability mode linA of
  Youdin & Johansen (2007); ``streaming_linB`` to ``linD`` are the other modes.
- ``inputs/dust_amr/si3d_strat_amr1280.athinput``: 3D stratified streaming instability
  with AMR, set up like a run of Li, Youdin & Simon (2018).

.. code-block:: bash

   ./build/src/athena -i inputs/dust/dusty_wave.athinput -d run
