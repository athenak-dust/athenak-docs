Dust Tests and Examples
=======================

Every dust problem has its own built-in problem generator, selected with
``<problem>/pgen_name`` (see :doc:`problem_generators`). The input files are in
``inputs/dust/``, ``inputs/dust_amr/``, ``inputs/hydro/`` and ``inputs/shearing_box/``,
and each starts with a comment that describes the test. Inputs marked † are run by a check script in ``tst/test_suite/dust/`` or
``tst/test_suite/gravity/``.

.. list-table::
   :header-rows: 1
   :widths: 27 17 36 20

   * - Input file
     - ``pgen_name``
     - Test
     - Reference
   * - **Drag**
     -
     -
     -
   * - ``dust_damping`` †
     - ``dust_damping``
     - Drag damping of several species in gas at rest; momentum conserved to round-off
     - Krapp et al. (2024)
   * - ``dust_decel``
     - ``dust_damping``
     - Particle–gas deceleration at constant time step, also for stiff drag
     - Bai & Stone (2010)
   * - ``dusty_wave``
     - ``dusty_wave``
     - Damped dusty sound wave; second-order convergence
     - Laibe & Price (2011)
   * - ``dust_nsh``, ``dust_nsh_gas``
     - ``dust_nsh``
     - Multi-species drift equilibrium held to round-off; the dust-free limit
     - Nakagawa et al. (1986)
   * - ``dust_gas_shwave``
     - ``dust_gas_shwave``
     - Shearing wave of gas and dust coupled by drag
     - Yang & Johansen (2016)
   * - **Refinable clouds on SMR/AMR**
     -
     -
     -
   * - ``cloud_imex3d_wave`` †
     - ``dusty_wave_amr``
     - 3D dusty wave with ``imex``, uniform and with a refined region
     -
   * - ``dustywave2d_sched_amr``
     - ``dusty_wave_amr``
     - 2D dusty wave crossed by a band that is refined and coarsened
     - Laibe & Price (2011)
   * - ``damping3d_sched_amr``
     - ``dust_damping_amr``
     - 3D drag damping with a refined slab moving through the box
     -
   * - ``nsh2d_sched_amr``
     - ``dust_nsh``
     - Three-species drift equilibrium with a refined square switched on and off
     - Nakagawa et al. (1986)
   * - ``lina_smr_careful_merge``
     - ``streaming_linear``
     - Linear streaming-instability mode linA on a nested static mesh
     - Youdin & Johansen (2007)
   * - **Streaming instability**
     -
     -
     -
   * - ``streaming_linA``, ``streaming_linB``
     - ``streaming_linear``
     - Growth rates of the linear modes linA and linB
     - Youdin & Johansen (2007)
   * - ``streaming_linC``, ``streaming_linD``
     - ``streaming_linear``
     - Growth rates of the linear modes linC and linD
     - Bai & Stone (2010)
   * - ``streaming_zy21_eps2_n4``
     - ``streaming_linear_multi``
     - Linear growth rate with four species
     - Zhu & Yang (2021)
   * - ``ba2d_amr``
     - ``dust_si_unstrat``
     - 2D run BA (:math:`\tau_s = 1`, :math:`\epsilon = 0.2`) with AMR, root
       :math:`128^2` and 5 levels; particle-density distribution
     - Bai & Stone (2010)
   * - ``si3d_strat_amr1280``
     - ``dust_si_strat``
     - 3D stratified box with AMR from 320 to 1280 cells per scale height
     - Li et al. (2018)
   * - ``si3d_strat_continuous``
     - ``dust_si_strat``
     - 3D stratified box with a continuous size distribution (uniform mesh)
     -
   * - **Shearing waves on SMR/AMR (gas only)**
     -
     -
     -
   * - ``hydro_shwave_smr_box``, ``hydro_shwave_smr_facebox``, ``hydro_shwave_amr``
     - ``shwave``
     - Compressible shearing wave with a static refined box, a refined box at the
       shear-periodic face, and a moving adaptive box
     - Johnson & Gammie (2005)
   * - **Self-gravity**
     -
     -
     -
   * - ``self_gravity_poisson`` †, ``self_gravity_slab`` †
     - ``self_gravity_wave``
     - Poisson solve on a refined mesh; isolated slab (no time evolution)
     -
   * - ``self_gravity_jeans``, ``self_gravity_shear_amr`` †
     - ``self_gravity_wave``
     - Gas Jeans mode; self-gravitating shearing wave with AMR
     -
   * - ``dust_jeans_u128``
     - ``dust_jeans``
     - Linear Jeans mode of gas and dust coupled by drag
     -
   * - ``dust_sg_shwave_u64``
     - ``dust_sg_shwave``
     - Self-gravitating shearing wave of dust with gas drag
     - Johansen et al. (2007); Simon et al. (2016)
   * - ``dust_freefall_u128``, ``dust_freefall_amr``
     - ``dust_freefall``
     - Collapse of a cold dust sphere, uniform and with AMR; Lagrangian radii and energy
     -
   * - ``si3d_strat_amr1280_selfgrav_restart``
     - ``dust_si_strat``
     - Restart of ``si3d_strat_amr1280`` with dust self-gravity (see :doc:`dust_gravity`)
     -

Running an example
------------------

.. code-block:: bash

   cmake -B build
   cmake --build build -j
   ./build/src/athena -i inputs/dust_amr/nsh2d_sched_amr.athinput -d run

Initial particle placement
--------------------------

In the dust problem generators, ``<problem>/cloud_root_random = true`` (the default with
refinable clouds; ``false`` for point particles) places ``ppc_N`` parent particles per
root cell over the whole box (``root_placement = random`` or ``lattice``, with
``random_seed``); on a refined mesh each parent is split exactly onto the MeshBlocks it
overlaps. With the same root grid, placement and seed, uniform and refined runs start
from the same samples.
