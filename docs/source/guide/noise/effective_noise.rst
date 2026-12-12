.. scqubits
   Copyright (C) 2017 and later, Jens Koch & Peter Groszkowski

Effective coherence times due to multiple noise channels
========================================================

In the case of multiple noise channels inducing qubit depolarization, the effective (total) depolarization time follows
from the addition of the individual rates,

.. math::

    \frac{1}{T_{1}^{\rm eff}} = \sum_k \frac{1}{T_{1}^{k}},


where the sum runs over all included noise channels.

An analogous statement holds for the effective dephasing time, which includes contributions from both pure dephasing
as well as depolarization channels. This total :math:`T_{2}` time is defined as

.. math::

    \frac{1}{T_{2}^{\rm eff}} = \sum_k \frac{1}{T_{\phi}^{k}} +  \frac{1}{2} \sum_j \frac{1}{T_{1}^{j}},

where :math:`k` (:math:`j`) runs over all relevant pure-dephasing (depolarization) channels.

scqubits enables the evaluation of these effective coherence times. By default, the noise channels that are included in the calculation,
can be shown using the ``effective_noise_channels`` method for each qubit. Note that this list may not include all the noise 
channels that can actually be calculated for any given qubit, to see a list of those, the ``supported_noise_channels`` method 
could be used. Users can also explicitly specify what noise processes should be included in effective noise calculations. 


Calculating :math:`T_1` and :math:`T_2` can be done via the methods ``t1_effective`` and ``t2_effective`` respectively.

Choosing times or rates
-----------------------

Pass ``get_rate=True`` directly to a noise method to calculate or plot rates
instead of coherence times. For example, to calculate the effective dephasing
rate for levels 2 and 1 at 50 mK, use:

.. code-block:: python

    qubit.t2_effective(
        common_noise_options=dict(i=2, j=1, T=0.050),
        get_rate=True,
    )

``t1_effective`` and ``t2_effective`` always combine individual **rates**.
The direct ``get_rate`` argument selects whether to return the combined rate
or its reciprocal. This also applies to ``plot_t1_effective_vs_paramvals``
and ``plot_t2_effective_vs_paramvals``. These four methods warn and ignore
``get_rate`` in ``common_noise_options`` or channel-specific dictionaries.

When plotting **individual channels** with ``plot_coherence_vs_paramvals``,
you can instead choose the quantity for each subplot. For example, this plots
the capacitive relaxation rate and the flux dephasing time:

.. code-block:: python

    tune_tmon.plot_coherence_vs_paramvals(
        "flux", flux_vals,
        noise_channels=["t1_capacitive", ("tphi_1_over_f_flux", {"get_rate": False})],
        get_rate=True,
    )

For this plot, a channel-specific setting takes priority over the direct
argument. If the direct argument is omitted, ``common_noise_options`` can
still supply ``get_rate``. If the two disagree, the direct argument wins
and scqubits issues a warning. The default is to plot times.

For the complete method signatures, see the :ref:`API documentation <apidoc>`.

