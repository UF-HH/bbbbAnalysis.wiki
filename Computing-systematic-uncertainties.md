# Systematic uncertainties from JEC/JER variations

We compute the JEC/JER uncertainties impact on the analysis by running the skims and the plotter varying each uncertainty source independently up and down.

The steps to do this are:

1. **NanoAOD SKIMS**
Run the skims with the same cmd line options as the nominal one, adding ``--jes-shift-syst <name>:<direction>`` (for JES) or ``--jer-shift-syst <name>:<direction>``.
Direction must be ``up`` or ``down``.

<details><summary>click here for a list of uncertainties names</summary>
<p>

**JES**
These must correspond to the names defined by the JETMET group in the input uncertainty file.
* ``AbsoluteMPFBias``
* ``AbsoluteScale``
* ``AbsoluteStat``
* ``FlavorQCD``
* ``Fragmentation``
* ``PileUpDataMC``
* ``PileUpPtBB``
* ``PileUpPtEC1``
* ``PileUpPtEC2``
* ``PileUpPtHF``
* ``PileUpPtRef``
* ``RelativeFSR``
* ``RelativeJEREC1``
* ``RelativeJEREC2``
* ``RelativeJERHF``
* ``RelativePtBB``
* ``RelativePtEC1``
* ``RelativePtEC2``
* ``RelativePtHF``
* ``RelativeBal``
* ``RelativeSample``
* ``RelativeStatEC``
* ``RelativeStatFSR``
* ``RelativeStatHF``
* ``SinglePionECAL``
* ``SinglePionHCAL``
* ``TimePtEta``

**JER**
These are custom names used by the framework.
Standard JER uncertainties are read from the input files provided by the JETMET group, while the b jet 
* ``jer`` - for standard JER smearing uncertainties
* ``bjer`` - for b jet energy regression smearing uncertainties
Note that by construction, is no genjet is matched to a jet, the standard ``jer`` smearing procedure is applied also to smear the b regressed pT, so the ``jer`` uncertainty slightly affects the b regressed pT as well (but the ``bjer`` uncertainty has no impact on non-regressed pT values).

</p>
</details>

**NOTE** if you are running the skims with the batch, remember to redefine the output name of JES/JER variated samples as ``--outputName <samplename>_${systname}_${systdir}``, because by default the output name is the one of the input file list (that is the same for all variations). Using ``${systname}_${systdir}`` helps to handle the group of uncertainties in the plotter

2. **Histogram filler**
The histogram filler code handles the N JES/JER variations as "alternative" samples, i.e. they will inherit the same structure of plots, weights, etc.. as the "main" sample but will be run on the alternative files.

To enable this behaviour, for every MC sample for which the uncertainties have been run, you need to define the group of systematics in the code by adding to the configs the following fields:

* in selection config, declare that you want to run the computation for a group of uncertainty:
```
[altSamplesSystematics]
group_list = groupname1, groupname2, ..., groupnameN
```
You can use whatever name you like for groupname.

* in selection config, for every group of systematics defined
```
[groupname1]
sources    = source1, source2, ... , sourceN
directions = dir1, dir2, ... dirM
apply_to   = sample1, sample2, ... sampleK
```
In this list ``apply_to`` is the list of samples for which each of the uncertainties must be evaluated.
Here ``sources`` are the list of uncertainties (required), while ``directions`` is an _optional_ keyword. Every source is redefined M times, once for each direction.
If ``directions`` is commented, then the ``sources`` names are directly used, otherwise a new list of sources is created with the name ``sourceI_directionJ``.
Example : 
```
sources    = jer, bjer
directions = up, down
```
will generate four sources ``jer_up, jer_down, bjer_up, bjer_down``.
This is equivalent to directly write down in the config
```
sources    = jer_up, jer_down, bjer_up, bjer_down
```
**NOTE** : the source and direction combination is done at the time of parsing of this section, so the rest of the code only sees the resulting name ``source_direction`` (if ``directions`` was specified) or ``source`` (if ``directions`` was not specified).
This is important for the next step because this name is used to lookup for the file list. 

* in the sample config, list the path for the variations samples. For every uncertainty group, you need to define a section called ``[samples_groupname]``. Within this section the code will look for samples named ``<original_sample>_<source>`` (where ``<source>`` optionally contains also a direction).
You can either list the path name directly, or use the keyword ``$SOURCE`` that is replaced in _both_ the sample name and the file list name. The direct path has precedence on the keyword.
Example:

```
[samples_JER_var]
GGF_HH_SinglePionHCAL_down = /path/to/my/special/file.txt
GGF_HH_$SOURCE             = plotterListFiles/testJEC/GluGluToHHTo4B_node_SM_13TeV_$SOURCE.txt
```
In this case ``GGF_HH_SinglePionHCAL_down`` is read from ``/path/to/my/special/file.txt``, while for all the other uncertainties ``$SOURCE`` is replaced. For example for ``RelativeStatHF_up`` this will resolve as:

``GGF_HH_ RelativeStatHF_up = plotterListFiles/testJEC/GluGluToHHTo4B_node_SM_13TeV_ RelativeStatHF_up.txt``

