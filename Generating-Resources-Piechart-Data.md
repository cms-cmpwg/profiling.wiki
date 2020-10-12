Welcome to the profiling wiki!

To generate the json file used by the Resources Piecharts
https://github.com/fwyzard/circles

```
PROFILING_WORKFLOW="23434.21"
EVENTS=20
NTHREADS=8
runTheMatrix.py -w upgrade -l $PROFILING_WORKFLOW --ibeos --command=--number=$EVENTS\ --nThreads=$NTHREADS\ --customise=Validation/Performance/TimeMemoryInfo.py
```

This will generate a json file. This json file needs to be copied to the data directory under the circles checkout. 