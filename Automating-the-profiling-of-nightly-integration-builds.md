* Igprof produces similar data to Intel Vtune that is much smaller
* Existing Jenkins job that runs Igprof on ReReco workflow and high-pileup simulation workflow.
  * Updated script run which Jenkins job runs to use the 23434.21 workflow 
  * Debugged and fixed segfault when running Igprof under Singularity
* Added Jenkins job to run the profiling scripts that the CMP workgroup uses to
  * Run the 23434.21 wf with the FastTimer Service to generate the json files used by the Resources Circle Graph.
  * Run Igrof on the wf 23434.21 RECO and AOD step 
  * Run a script that extracts the RECO event loop from the Igprof text reports.
  * https://github.com/cms-cmpwg/profiling
* These reports are now linked from the [nightly integration builds dashboard ](https://cmssdt.cern.ch/SDT/html/cmssdt-ib/#/ib/CMSSW_11_3_X) as
  * IgProf, Resources Piecharts, and RECO event loop