Datacards are created from the outputs of fill_histogram with the steps below.
Run from ``limits/prepareModels``
Steps 2 and 3 on are included in ``runpreparation.sh``

1. run fill_histograms with the final variable, selection, and all the systematics needed
2. run ``prepareHistos.py``, that will select the histograms needed, translate their names into the final format, and combine those that need to be combined. More info below.
3. run ``makeDatacardsAndWorkspaces.py`` that will create the txt card, make the combined datacards (disable this with ``--no-comb``) and make the workspaces (disable this with ``--card-only``).

### About ``prepareHistos.py``

The code is configured from a config file under ``config/``. The main options to pass are :
* ``directory`` : points to the place containing ``outPlotter.root``
* ``processes`` : the list of processes to parse
* ``categandobs``  : a list of pairs ``[category name, variable to use]``
* ``folder`` : where to save the output
* ``replacements`` : a dictionary to optionally rename an input process (key : old process name, value : new process name)

In the block ``systematics`` you can configure the systematics parsing:
* ``syst_list`` : the list of systematic histograms to be parsed for each process (if available).
Each entry is formatted with these entries
```
0 : name of input systematic name
1 : list of directions, normally ['up', 'down']
2 : how to access the histogram name created by fill_histograms.
    'wsyst' for a systematic computed with an alternative weight

```

### About ``makeDatacardsAndWorkspaces.py``

* ``combinations`` : a list of items to combine (everything in a sub-list will be combined in a single datacard)
* ``dataset`` : will give the name to the card

