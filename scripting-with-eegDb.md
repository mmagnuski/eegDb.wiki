### Scripting
The power of `EEGlab` or any other programming-language package shows most when the user performs operations at the scripting_level. This allows to write automatic routines and live a happier, more productive life. :smiley:  
We encourage **`eegDb`** users to try out scripting with our package.

#### Building `eegDb` base without GUI

To build an empty eegDb database we use `eegDb_buildbase` passing path to our `.set` files as the argument.
```matlab
myDb = eegDb_buildbase('C:\DATA\PhD\EEG\set\');
```
Modifying this structure is then simple with `eegDb_copybase`  
( :warning: it may be better to name the function something like `eegDb_changebase`, otherwise it may be strnge to use `copybase` to change its content)  
Here we set the filter to 1 Hz high-pass and set epoching to be performed relative to `'stimulus01'` and `'stimulus03'` event with certain time limits.
```matlab
opt.filter = [1 0];
opt.epoch.events = {'stimulus01', 'stimulus03'};
opt.epoch.limits = [-0.75 1.5];
myDb = eegDb_copybase(myDb, opt);
```