* Looking at type conversions identified by Advisor led to examining loops in this package.
* Loops in this package were rearranged to allow auto-vectorization to mitigate the cost of floating point operations.
* RecoVertex/PrimaryVertexProducer: Attempt auto-vectorization of additional loops in DAClusterizerInZ_vect.cc and DAClusterizerInZT_vect.cc
  * [https://github.com/cms-sw/cmssw/pull/30437](https://github.com/cms-sw/cmssw/pull/30437)
* A detailed discussion of steps taken in this PR are documented in a presentation made at the 10 Jul Reco and Analysis tools meeting
 [link](https://indico.cern.ch/event/931540/contributions/3936900/attachments/2072072/3479813/gartung-reco-10-Jul-2020.pdf)
