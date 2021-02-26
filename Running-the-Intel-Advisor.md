### Running Intel Advisor
* Running Intel Vectorization and Offload Advisor using the directions [here](https://software.intel.com/content/www/us/en/develop/documentation/advisor-user-guide/top/offload-advisor.html)
* Tried “Unified Data Collection and Output Generation Using run_oa.py” but it never completed with 8 threads, 160 events.
* Also Tried “Separate Data Collection Using collect.py” but it had the same problem.
* Used “Separate Data Collection Using advixe-cl” to generate script with 4 command lines and removed a few options in attempt to reduce “overhead”
```
advixe-cl -collect survey -project-dir offload  -auto-finalize -static-instruction-mix -stackwalk-mode=online —cmsRun step3.py
advixe-cl -collect tripcounts -project-dir offload  -flop -auto-finalize -ignore-checksums -enable-data-transfer-analysis -track-heap-objects -profile-jit -cache-sources --track-stack-accesses -enable-cache-simulation -cache-config=8:8w:32k/1:192w:3m/ 1:16w:8m —cmsRun step3.py
python /cvmfs/patatrack.cern.ch/externals/x86_64/rhel8/intel/oneapi-2021.1-beta05/inteloneapi/advisor/2021.1-beta05/perfmodels/collect.py offload  -m generic
advixe-cl -collect dependencies -project-dir offload  -filter-reductions -loop-call-count-limit=16 -ignore-checksums 
— cmsRun step3.py
```

* Third step dies because it uses 64GB ram and is killed by process reaper.
  * Appears to be performance modeling step (is it needed?)
