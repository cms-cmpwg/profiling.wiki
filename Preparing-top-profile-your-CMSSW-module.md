* Checkout you module(s) as usual
* Generate and run the config files to use with the profiler
* runTheMatrix.py -l 20634.21 -w upgrade
* The input files to run the RECO step should now be generated
* Once the root files are generated edit the step3 config file to use the AsciiOutputModule. 
  * This skips the ROOT and LZMA routines that dominate the hotspot lists.
```
< process.AODSIMoutput = cms.OutputModule("PoolOutputModule",
<     compressionAlgorithm = cms.untracked.string('LZMA'),
<     compressionLevel = cms.untracked.int32(4),
<     dataset = cms.untracked.PSet(
<         dataTier = cms.untracked.string('AODSIM'),
<         filterName = cms.untracked.string('')
<     ),
<     eventAutoFlushCompressedSize = cms.untracked.int32(31457280),
<     fileName = cms.untracked.string('file:./step3.root'),
---
> process.AODSIMoutput = cms.OutputModule("AsciiOutputModule",

```
* Edit BuildFile.xml for your package and add this line at the end and compile your module.
```
<flags cxxflags="-g -fopt-info-vec -fopt-info-vec-missed"/>
```