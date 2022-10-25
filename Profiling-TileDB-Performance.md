Flamegraphs

```
  $ perf script -F comm,pid,tid,cpu,time,event,ip,sym,dso,trace | stackcollapse-perf.pl --tid | c++filt > collapsed.txt
  $ grep tilevcf collapsed.txt | flamegraph.pl > output.svg
```

## MacOS Profiling Using Instruments
### Launching Instruments
1. Open the Xcode App
2. Click **Xcode** -> **Open Developer Tool** -> **Instruments** to open Instruments
* Note: Xcode does not need to be running once Instruments is open

### Run Profile
* Check Xcode CLI version with `/usr/bin/xcodebuild --version`
* If the Command Line Tools are not installed, run `xcode-select --install`
#### Xcode older than v13.0
Run an instrument profile trace and save the results to an output .trace file
<br/>`instruments -t "<Instrument>" -D "<output_trace_destination>" python <executable>`
<br/>Example:  `instruments -t "Time Profiler" -D "/tmp/pysc.trace" python ./tools/ingestor -x krasnow.h5ad --corestats`

#### Xcode v13.0 and newer
Note: for versions 13.0+, `instruments` is removed from the Command Line Tools and replaced with `xctrace`
<br/>The .trace file will automatically be saved to the working directory
<br/>`xctrace record --template '<Instrument>' --launch 'which python' -- <executable>`
<br/>Example: `xctrace record --template 'Time Profiler' --launch 'which python' -- ./tools/ingestor -x krasnow.h5ad --corestats`
<br/>Example: `xctrace record --template 'Time Profiler' --launch `which python` -- streamed_slice.py`


### Analyze Profile in Instruments
1. Open the `.trace` file in Instruments
2. Highlight the section you want to analyze
* To remove highlight: **View** -> **Clear Inspection Range**
3. In the **Profile** section, hold the **Option** key and click the arrow next to a **Symbol Name** to open / collapse its entire Call Tree