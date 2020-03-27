A set of scripts to plot efficiencies and signals across categories is under ``studies/efficiencies/``.\
The code is based on the output of the histogram filler (it uses the cut flow histogram to retrieve the yields of the various samples).\
The user has to map the selection displayed to a selection name in the output plotter.\
The efficiencies vs the couplings combine the input samples in the same way the combine physics model (HHModel) does.

List of scripts:
* ``eff_vs_klambda.py`` : efficiency of a selection flow vs klambda for ggF samples
* ``eff_VBF_vs_coupling.py`` : efficiency of a selection flow vs CV/C2V/kl for VBF samples
* ``frac_categ_GGF_vs_klambda.py`` : fraction of events categorised in some way vs klambda for ggF samples
* ``frac_categ_VBF_vs_coupling.py`` : fraction of events categorised in some way vs CV/C2V/kl for VBF samples

Common parameters:
* ``folder_in`` pointing to the outPlotter.root folder. The code automatically finds the cfg (it 
* ``single_pts_list`` if you also want to plot the eff/fractions directly out of the processed samples for cross check
* ``logy``, ``ymin``, ``ymax`` for the plot format
* ``to_plot`` to decide which lines to add on the plot. All the associated infos (colours, labels, histo names..) are in dictionaries indexed with these names. **NOTE** : for categories fractions, each fraction is computed with respect to the **sum** of all events for all the entries listed in ``to_plot``. Input histogram names are mapped to items of ``to_plot`` in ``entries``.
* for VBF scans, you can check which coupling to scan with ``couplingname``. The others are set to 1 automatically. Among the list specified in ``single_pts_list``, the code will only plots those points belonging to this plane (i.e., where the non-displayed couplings are 1).

**NOTE** : in the skims, the total counts in ``eff_histo`` are just the sum of the weights. In the histogram filler, these are scaled up by the lumi but **not** by the xs. Therefore the total number of events (``Ntot_w``), triggered events (``Ntrg_w``), and preselected events (``Nsel_w``) differ from all the other bins by the xs (and all the other weights passed from the cfg).
In order to apply xs to the skim counts, the script calls ``correctForXS``, which parses the input cfg, reads the lumi and the input file list, and opens one of the input files to read the xs directly from the file.\
The way to retrieve the input file list from the current folder recursively tries to find the input file list path in the folder above the current one up to 5 levels.\
An option could be passed to use an user lumi and xs for each sample, but this is not implemented yet.