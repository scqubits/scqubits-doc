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

By default, ``t2_effective()`` uses the channels listed by
``qubit.effective_noise_channels()``, and ``t1_effective()`` uses the
relaxation channels from that list. To choose a different set, pass
``noise_channels`` with names from ``qubit.supported_noise_channels()``.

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

For examples of plotting individual channels, changing units, and comparing
effective coherence times on the same axes, see
:doc:`Calculations and Visualization <ipynb/visualization>`.

