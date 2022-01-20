# List of data used for the overlap studies (January 2022)

## Skims (from nanoAOD)

- Data: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/DataForboostedOverlap13Gen2022``
- MC ggF + VBF couplings signals: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/newSmear``
- EFT benchmarks: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/EFT_benchs_NLO``

## Output skims

- Data: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/outputskims/DataForboostedOverlap13Gen2022``
- MC ggF + VBF couplings signals: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/outputskims/newSmear``
- EFT benchmarks: ``/store/group/lpchbb/lcadamur/bbbb_ntuples/outputskims/EFT_benchs_NLO``

**Note 1** : data files and outputskims were reprocessed to save the fatjet information (used for the overlap removal). It was verified that their content for the other branches matches exactly the ntuples used for the paper results (public PAS HIG-20-005)

**Note 2** : the background models, saved in the same folder as data, exist in the nominal model ``SKIM_BKG_MODEL.root`` + systematics and in the variations where the retraining was done after vetoing boosted events ``_ak8PtVeto_{300,325,350,375,400}`` + systematics

## Histograms

The histograms produced with ``fill_histograms`` can be found here:
- ``/uscms/home/lcadamur/nobackup/bbbbAnalysis_btagSF/CMSSW_10_2_5/src/bbbbAnalysis/MyLimitsHistos_nominal`` [nominal, same as the HIG-20-005 paper draft]
- ``/uscms/home/lcadamur/nobackup/bbbbAnalysis_btagSF/CMSSW_10_2_5/src/bbbbAnalysis/MyLimitsHistos_ak8PtVeto_{300,325,350,375,400}`` [veto events if there are two jets with pT > X, abs(eta) < 2.5]

The configs used to generate the histograms are (to be committed to the repo)
- ``/uscms/home/lcadamur/nobackup/bbbbAnalysis_btagSF/CMSSW_10_2_5/src/bbbbAnalysis/config/OverlapRemoval/nominal`` [nominal, same as the HIG-20-005 paper draft]
- ``/uscms/home/lcadamur/nobackup/bbbbAnalysis_btagSF/CMSSW_10_2_5/src/bbbbAnalysis/config/OverlapRemoval/ak8PtVeto_{300,325,350,375,400}`` [veto events if there are two jets with pT > X, abs(eta) < 2.5]

**Note** : the histograms for the EFT benchmarks were not run for the first round of overlap studies (as of 20 Jan 2022) but the outputskims needed are available

---

**FIXME** To be updated by Daniel with the new link to the processed histograms (shapes + normalisations together, 3b model with the 4b name, etc..)

---


## Making and running datacards

The HH physics model is available here (taken from the cms-hh gitlab - to be committed in the bbbbAnalysis repo) : 
```/uscms/home/lcadamur/nobackup/bbbbAnalysis_combine/CMSSW_10_2_13/src/gitlab_HIG_20_005/hig-20-005/HHModel/hh_model.py```

It includes the new top mass uncertainty scheme (released after the HIG-20-005 PAS was public, used in the paper results at CWR).

**Command to generate cards : limits ** . We disable the NNLO scaling to rescale the sig strength to the xs (as scripts use the NLO formula)
```text2workspace.py datacardrun2_GGFcateg1.txt -P hh_model:model_default -o {otuputname} -m 125 --PO doBRscaling=False doHscaling=False doNNLOscaling=False```

**Command to generate cards : likelihoods ** . We enable the NNLO scaling.
```text2workspace.py datacardrun2_GGFcateg1.txt -P hh_model:model_default -o {otuputname} -m 125 --PO doBRscaling=False doHscaling=False```

**Command to run limits on signal strength (stat+syst)** . We freeze mtop_ggHH to not double-count it with the new one included in the HH model already.
```combine -M AsymptoticLimits --redefineSignalPOIs r --setParameters kl=1 --freezeParameters mtop_ggHH $datacard```

**Command to run limits for klambda/C2V plots (stat+syst)** . We also freeze the theo uncertainties but not the ones on the BR (for UL on xs pp->HH).
```combine -M AsymptoticLimits --redefineSignalPOIs r --setParameters kl=1 --freezeParameters THU_HH,pdf_Higgs_gg,mtop_ggHH,QCDscale_qqHH,pdf_Higgs_qq  -n notheouncsButOnlyBR $datacard```

**Command to run limits (stat only)**
```combine -M AsymptoticLimits --redefineSignalPOIs r --setParameters kl=1 --freezeParameters rgx{.*} $datacard```

Some info on the results obtained with these commands on the data cards from gitlab as of 20 Jan. 2022 are here: ```/uscms/home/lcadamur/nobackup/bbbbAnalysis_combine/CMSSW_10_2_13/src/gitlab_HIG_20_005/hig-20-005/physicsmodelrun2/executed_commands.txt```