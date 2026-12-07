.. scqubits
   Copyright (C) 2019, Jens Koch & Peter Groszkowski

.. _general_requirements:

General Requirements
====================

scqubits 5.0 requires at least Python 3.10 and was tested on Python 3.10–3.14
on Linux, macOS, and Windows. The documentation is built with Python 3.13;
you do not need that particular version to use scqubits.

Both pip and conda install the required numerical and plotting dependencies,
including NumPy, SciPy, Matplotlib, QuTiP, and SymPy. See :ref:`install` for
the commands.

Optional features
-----------------

- **GUI and Explorer:** For an interactive Jupyter session, install the
  ``gui`` extra with pip. The conda-forge package already includes these
  dependencies.
- **HDF5 files:** Reading and writing HDF5 data requires ``h5py``. It is
  included in the ``gui`` extra and the conda-forge package; for a base pip
  installation, use ``pip install h5py``.
- **Tests:** Install ``pytest`` to run the test suite (see :ref:`install-verify`).
