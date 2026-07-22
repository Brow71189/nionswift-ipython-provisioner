nionswift-ipython-provisioner
=============================

This is an `ipython kernel provisioner <https://jupyter-client.readthedocs.io/en/latest/provisioning.html>`_ for
``nionswift-ipython-kernel``.
It is required for connecting a jupyter notebook to ipython kernel running in Nion Swift, since there is no "--exisiting"
option for notebooks.

Simply install this package in the environment you want to use to run the jupyter notebook and select "Nion Swift" as
the kernel for the notebook.
This requires that Nion Swift is running and that ``nionswift-ipython-kernel`` is installed in the environment used to
run Nion Swift.

.. _Important Note:

**Important Note:**
You need to run ``python -c "from nionswift_kernel_provisioner import kernel_provisioner"`` from within the environment
you installed this package in. This only needs to be done once per environment, not every time you want to start
a jupyter notebook.

The reason for this is that we need to write the kernel specs file out to disk, so that jupyter can find it. This can
only happen *after* the installation, but pip is lacking the ability to implement post-installation hooks, so for now
this needs to be done manually. See also this issue for a discussion on this topic: https://github.com/pypa/packaging-problems/issues/64

About the jupyter connection to Nion Swift
------------------------------------------

Generally, the connection to Nion Swift will work with most installations of `jupyter <https://jupyter.org/>`_ as long
as you have the ``nionswift-ipython-provisioner`` plug-in installed in the same python environment that is running
jupyter. So if you are familiar with setting up python and installing python packages you can just pick any method from
the `jupyter <https://jupyter.org/>`_ website and install this plug-in into your python environment with
``pip install nionswift-ipython-provisioner``. After the installation you need to run
``python -c "from nionswift_kernel_provisioner import kernel_provisioner"`` for the Nion Swift integration to become
active. See `<Important Note>`_ above for an explanation why this is needed.

If you are not sure how to get started with python and jupyter or cannot get the Nion Swift connection running on your
own, you can follow the instructions below:

Installation of jupyter and ``nionswift-ipython-provisioner`` using ``uv``
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

These instructions will get you started from scratch and should work on any platform.

1. Install ``uv`` following the instructions on their `website <https://docs.astral.sh/uv/getting-started/installation>`_.

   Under **Windows** this will be the following command run in a PowerShell terminal::

     powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

   For **macOS** and **Linux** run::

     curl -LsSf https://astral.sh/uv/install.sh | sh

   More details can be found on the ``uv`` website.

2. Close the PowerShell or terminal window you used in the first step and open a fresh one. This ensures that all
   newly created environment variables will be used correctly.

3. Pick a location that you want to store the jupyter python environment in.
   For **Windows** we recommend using ``C:\NionApps`` for all Nion-related software to keep everything together in one
   place. For **macOS** and **Linux** we do not currently have a recommended installation location.
   Create the target folder if it does not exist, i.e. on **Windows** this would mean run::

     mdkir C:\NionApps

   in PowerShell. Then run::

     cd C:\NionApps

   when on **Windows** and using the recommended location.

   or::

     cd <your target location>

   otherwise to switch to the target folder.

4. Run::

     uv init jupyter-env

   to create an emtpy `uv project <https://docs.astral.sh/uv/concepts/projects/>`_ named ``jupyter-env`` in your target
   location.
   Then run ``cd jupyter-env`` to

5. Run::

     uv add --project jupyter-env jupyter nionswift-ipython-provisioner

   to install jupyter and the provisioner plug-in for Nion Swift.

6. Run::

     uv run --project jupyter-env python -c "from nionswift_kernel_provisioner import kernel_provisioner"

   to enable the connection to Nion Swift. See `<Important Note>`_ above for an explanation why this is needed.
   If this command runs without showing an error you're ready to go.

Running jupyter installed using ``uv`` following the instructions in the previous section
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

To run jupyter described above, simply open a PowerShell window and run::

  uv run --project <path to your jupyter-env> jupyter notebook

If you are under **Windows** and followed the recommendations above, this would be::

  uv run --project C:\NionApps\jupyter-env jupyter notebook

Note that jupyter will always use your current directory as its root directory. So if you have existing notebooks that
you want to run, make sure to ``cd`` to the folder that contains these notebooks before running the command above.
