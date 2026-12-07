.. scqubits
   Copyright (C) 2019, Jens Koch & Peter Groszkowski

.. _install:

*******
Install
*******

scqubits 5.0 supports Python 3.10–3.14 on Linux, macOS, and Windows.
Choose either conda or pip and install into the environment where you will
run scqubits. The same instructions apply on Apple Silicon.

.. _install-via_conda:

Installing via conda
====================

Install from conda-forge:

.. code-block:: bash

   conda install -c conda-forge scqubits

The conda-forge package includes the GUI and Explorer dependencies. To upgrade:

.. code-block:: bash

   conda update -c conda-forge scqubits

.. _install-via_pip:

Installing via pip
==================

For numerical calculations and plotting:

.. code-block:: bash

   pip install scqubits

For the interactive GUI and Explorer in Jupyter, install the GUI extra instead:

.. code-block:: bash

   pip install "scqubits[gui]"

To upgrade, add ``--upgrade`` to the install command you used.

.. _install-requires:

See :ref:`general_requirements` for dependencies and :ref:`install-verify` to
check your installation.

.. toctree::
   :hidden:

   install/gen-requirements
   install/verify-install
