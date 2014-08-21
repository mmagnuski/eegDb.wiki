:construction: This is work in progress, previous database structure was [`ugly and stupid`](https://git.wiki.kernel.org/index.php/LinusTalk200705Transcript).

##### Tasks
- [ ] maybe separately describe subfields of fields that have subfields
- [ ] some more stuff to do

#### eegDb structure

Fields marked with: 
:warning: - are currently structured/working differenly and need to be changed.
:question: : - are 'speculative' - that means they have not yet been decided upon and are merely ideas and visions of a better future.

**Obligatory fields**:
- `filename` - *string*; name of the file
- `filepath` - *string* or *cell array of strings*; path to the file or cell array of filepaths (*why use multiple file paths?* - this will be a link)
- `datainfo` - *structure*; info about the file and operations already performed
- `filter`   - *vector*; filtering to use (in `v 0.1` this will be the default filtnew eeglab function, later we will allow for more flexibility)
- :question: `chan` or `badchan` - describing channel operations:
  - :warning: if we decide on `chan` it could have `bad` field working as `badchan` did previously and later incorporate other fields for re-referencing, interpolation etc.
- :warning: `epoch` - :question: how to differentiate `onesecepoch` from normal epoching?
- :question: :warning: `reject` or `remove` - instead of `removed`
- :warning: `ICA` - *structure* with _some stuff_ in it (for example `desc` - for component classification?)  
  :question: `ICA.icaweights` or `ICA.weights` etc.?
- :warning: `marks` - a structure grouping `userrem`, `autorem` etc. with following subfields:
  - `name` - *string*; name of the mark, for example: `muscle activity`
  - `color` - *1 by 3 vector*; color of the mark in `[R, G, B]`, for example: `[0.8, 0.2, 0.4]`
  - `value` - *N by 1 vector* (or in some future *N by S vector*); boolean vector (maybe in future for some visualisations also numerical vector - for probability/intensity of a mark) that tells whether each epoch (`N`) is marked or not. `S` would be samples allowing for sub-epoch marks.
  - `decs` - *string*; optional description of the mark, for example `'marks extensive radioactive muscular activity, use with caution'`
  - `auto` - *empty* or *structure*; fields used (in better future) for automatic marking 
  - `more` - *empty* or *structure*; additional fields for futuristic more advanced marks (mark electrode in epoch for example)
- `notes` - *string*, nothing crazy here, at least in `v 0.1`

**optional or obligatory?**:
- :warning: `cleanline` (instead of `usecleanline`) - *boolean* or *structure*; perform cleanline - yes/no or specific options to use.

**optional**:
- :question: `fun` - instead of `prefun`? this could be a structure with fields like `runBefore`, `functionHandle`, `arguments`, `eegAsArg` etc. (or their shorter forms: `run`, `h`, `eeg` etc.) - but this does not have to be implemented in `v 0.1`


**Fields to move into `ICA`**:
`icaweights`, `icasphere`, `icawinv`, `icachansind`, `ica_remove`, `ica_ifremove`, `ICA_desc`

**Fields to move into `epoch`**:
:question: `onesecepoch`, 
`epoch_events`, `epoch_limits`

**Fields to move into `remove`**:
`prerej`, `postrej`, 
:question: previous `removed` could now be `removed.all` or be recovered each time from `remove.prerej`, `remove.postrej` and `remove.numEpoch`
:question: we can also resign from the concept of `prerej`, `postrej` and instead use `marks` to tag and remove epochs of `prerej` type


**Other fields previously used whose fate is undecided**:
`subjectcode`, `tasktype`, `badchanlab`, `chansind`, `prefun`, `segment`, `session`, `userrem`, `versions`