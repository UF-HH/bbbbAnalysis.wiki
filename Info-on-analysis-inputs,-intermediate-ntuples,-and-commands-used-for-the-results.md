# List of data used for the overlap studies (January 2022)

## Skims (from nanoAOD)

Data: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/DataForboostedOverlap13Gen2022``
MC ggF + VBF couplings signals: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/newSmear``
EFT benchmarks: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/EFT_benchs_NLO``

## Output skims

Data: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/outputskims/DataForboostedOverlap13Gen2022``
MC ggF + VBF couplings signals: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/outputskims/newSmear``
EFT benchmarks: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/outputskims/EFT_benchs_NLO``

**Note 1** : data files and outputskims were reprocessed to save the fatjet information (used for the overlap removal). It was verified that their content for the other branches matches exactly the ntuples used for the paper results (public PAS HIG-20-005)

**Note 2** : the background models, saved in the same folder as data, exist in the nominal model ``SKIM_BKG_MODEL.root`` + systematics and in the variations where the retraining was done after vetoing boosted events ``_ak8PtVeto_{300,325,350,375,400}`` + systematics