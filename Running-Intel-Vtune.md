### Running Vtune with hardware sampling and unlimited sample size

* Install the Vtune kernel drivers as described [here](https://software.intel.com/content/www/us/en/develop/documentation/vtune-help/top/installation/sep-driver.html).

```
  vtune  -collect hotspots -data-limit=0 -knob sampling-mode=hw -knob sampling-interval=1 -knob enable-stack-collection=true -knob stack-size=4096 --  $(which cmsRun) config.py
```

