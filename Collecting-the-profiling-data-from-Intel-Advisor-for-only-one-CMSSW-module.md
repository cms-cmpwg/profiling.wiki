Set up the Intel OneAPI toolset from cvmfs, setup the CMS runtime environment and collect profiling data. 

The example below is for the RecoVertex/PrimaryVertexProducer module and assumes the config files generated and modified are in the same directory. 
```
source  /cvmfs/patatrack.cern.ch/externals/x86_64/rhel8/intel/oneapi-2021.1-beta06/inteloneapi/setvars.sh
source /cvmfs/cms.cern.ch/cmsset_default.sh
eval `scram runtime -sh`
advixe-cl -collect survey -project-dir offload-reco -module-filter-mode=include -module-filter=libRecoVertexPrimaryVertexProducer.so \ 
— cmsRun step3_RAW2DIGI_L1Reco_RECO_RECOSIM_PU.py
```
Once the profiling data is collected generate an xml text report. 
```
advixe-cl -report survey -project-dir offload-reco -format=xml --show-functions --show-not-executed --show-all-columns —filter \
Module=libRecoVertexPrimaryVertexProducer.so
```
Or you can open the profiling data in the GUI
```
advixe-gui -project-dir offload-reco
```