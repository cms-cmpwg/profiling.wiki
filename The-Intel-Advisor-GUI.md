* When the GUI starts you will need to wait while it loads the results.
* Click on “Show My Result” to move to the report tab.
* For maximum screen spack close Project Navigator by clicking the X next to it.
* The default Vectorization Workflow will show the top loop by self time in the summary
* Clicking the Threading Workflow will show the top loops by total time in the summary. This is self time + child time.
* The Workflows tab can be closed by clicking the three vertical dots by Roofline.
* Clicking the arrows beside each entry shows additional information 
* The default Source window will show the source code with time spent on each line.
* Clicking the Assembly windows will show the assembly instructions and the time on each
* This helpful for seeing the vector registers are used in so-called scalar loop.
  *  XMM, YMM or ZMM.
* Intel Advisor only seems to consider a loop vectorized if all instructions use XMM registers.
