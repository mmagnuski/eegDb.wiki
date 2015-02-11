### Requirements
#### **`MATLAB`**

To use `eegDb` you should have `MATLAB` installed (version 2008a or newer should work). You can test your `MATLAB` version by running:
```matlab
f = figure();
set(f, 'WindowKeyPressFcn', @(o, e) disp('It works!'));
close(f);
[~, pos] = min([3 2 5]);
```
If this piece of code runs without problems, you should be ok.

#### **`eeglab`**

You also need to have `eeglab` installed and on your matlab path. You can test whether `eeglab` is available by running:
```matlab
~isempty(which('eeglab'));
```
If this returns true that means at least one `eeglab` is available on your path. It is best to have only one `eeglab` present on your path. You can test that later (once you installed `eegDb`) with `eegDb_setup()`.
If you do not have `eeglab` installed (or on your path) you can follow [these instructions](http://sccn.ucsd.edu/eeglab/downloadtoolbox.html). 

### Installation
...