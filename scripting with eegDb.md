### Scripting
The power of `EEGlab` or any other programming-language package shows most when the user performs operations at the scripting level. This allows to write automatic routines and live a happier, more productive life. :smiley:  
We encourage **`eegDb`** users to try out scripting with our package.

#### Building `eegDb` base without GUI

To build an empty eegDb database we use `eegDb_buildbase` passing path to our `.set` files as the argument.
```matlab
myDb = eegDb_buildbase('C:\DATA\PhD\EEG\set\');
```
Modifying this structure is then simple with `eegDb_copybase`  
> :warning: **Development note** it may be better to name the function something like `eegDb_changebase`, otherwise it may be counterintuitive for users to use `copybase` to change its content  

Here we set the filter to 1 Hz high-pass and set epoching to be performed relative to `'stimulus01'` and `'stimulus03'` event with certain time limits.
```matlab
opt.filter = [1 0];
opt.epoch.events = {'stimulus01', 'stimulus03'};
opt.epoch.limits = [-0.75 1.5];
myDb = eegDb_copybase(myDb, opt);
```

#### Recovering a file with and without running `eeglab`
In your scripting adventures you may often want to recover preprocessed files from raw data according to rules defined in `eegDb` structure. [`recoverEEG`](https://github.com/mmagnuski/eegDb/wiki/recoverEEG) allows you to do precisely this. Below we recover EEG file defined in 12th record of `eegDb`.

```matlab
EEG = recoverEEG(eegDb, 12);
```

It's that simple! :smile:
This way of recovering runs `eeglab` GUI (if it was not present) and updates it with the recovered file - the file is added to the `datasets`. However, this is not what you would always want. For example if you wanted to recover the `EEG` structure in some function's local workspace you would prefer that eeglab GUI was not run and base workspace left alone. For this kind of 'local' operations use keyword `local` in call to [`recoverEEG`](https://github.com/mmagnuski/eegDb/wiki/recoverEEG):

```matlab
EEG = recoverEEG(eegDb, 12, 'local');
```