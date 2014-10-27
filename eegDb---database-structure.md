The `eegDb` database is an ordinary MATLAB structure that contains a specific set of fields.  
For example, see below what fields show up when inspecting `myDb`, which is an `eegDb` structure:

![](https://github.com/mmagnuski/eegDb/blob/master/docs/pics/struct_01.PNG)  
Below you will find an explanation to all these fields - what they contain and what they mean.

#### eegDb structure

**Obligatory fields**:
- `filename` - *string*; name of the file
- `filepath` - *string* or *cell array of strings*; path to the file or cell array of filepaths (*why use multiple file paths?* - this will be a link)
- `datainfo` - *structure*; info about the file and operations already performed
- `filter`   - *vector*; filtering to use (in `v 0.1` this will be the default filtnew eeglab function, later we will allow for more flexibility)
- `chan` *structure*; describes channel operations
  - has `bad` subfield working as `badchan` did previously 
  - later can incorporate other fields for re-referencing, interpolation etc.
- `epoch` - *structure*; describes epoching that should be performed on the file
- `reject` - *structure*; informs about rejected epochs (`pre`, `post` and `all`)
- `ICA` - *structure*; groups ICA-related fields (for example `icaweights` with ICA weights or `desc` - used for component tagging and classification)  
- `marks` - *structure*; describes marked epochs, groups previous `userrem`, `autorem` etc.
- `notes` - *string*, nothing crazy here, at least in `v 0.1`


#### The structure of subfields

##### :exclamation: `datainfo`
:construction: 

##### `epoch`

- `locked` - *logical*; differentiates between classic epoching (event-locked) and consecutive window epoching

if `locked` is `true`:
- `events`
- `limits`

if `locked` is `false`:
- `winlen`
- `distance`
- other `onsecepoch` options

##### `marks` 
*structure* of length equal to number of marks, where each cell has fields:
- `name` - *string*; name of the mark, for example: `muscle activity`
- `color` - *1 by 3 vector*; color of the mark in `[R, G, B]`, for example: `[0.8, 0.2, 0.4]`
- `value` - *N by 1 vector* (or in some future *N by S vector*); boolean vector (maybe in future for some visualisations also numerical vector - for probability/intensity of a mark) that tells whether each epoch (`N`) is marked or not. `S` would be samples allowing for sub-epoch marks.
- `desc` - *string*; optional description of the mark, for example `'marks extensive radioactive muscular activity, use with caution'`
- `auto` - *empty* or *structure*; fields used (in better future) for automatic marking 
- `more` - *empty* or *structure*; additional fields for futuristic more advanced marks (mark electrode in epoch for example)

##### `ICA`
- `icaweights`
- `icasphere`
- `icawinv`
- `icachansind`
- `remove`
- `ifremove`
- `desc`

##### Tasks
- [X] maybe separately describe subfields of fields that have subfields
- [X] finish and merge struct branch
- [ ] clean up this doc and finish description of fields
 
#### Discussion

This is the messy part, dont't read it, really.

:question: `ICA.icaweights` or `ICA.weights` etc.?

Fields marked with: 
:warning: - are currently structured/working differenly and need to be changed.
:question: : - are 'speculative' - that means they have not yet been decided upon and are merely ideas and visions of a better future.

**optional or obligatory?**:
- :warning: `cleanline` (instead of `usecleanline`) - *boolean* or *structure*; perform cleanline - yes/no or specific options to use.

**optional**:
- :question: `fun` - instead of `prefun`? this could be a structure with fields like `runBefore`, `functionHandle`, `arguments`, `eegAsArg` etc. (or their shorter forms: `run`, `h`, `eeg` etc.) - but this does not have to be implemented in `v 0.1`


**Fields to move into `epoch`**:
:question: `onesecepoch`, 
`epoch_events`, `epoch_limits`

**Fields to move into `remove`**:
`prerej`, `postrej`, 
:question: previous `removed` could now be `removed.all` or be recovered each time from `remove.prerej`, `remove.postrej` and `remove.numEpoch`
:question: we can also resign from the concept of `prerej`, `postrej` and instead use `marks` to tag and remove epochs of `prerej` type


**Other fields previously used whose fate is undecided**:
`subjectcode`, `tasktype`, `badchanlab`, `chansind`, `prefun`, `segment`, `session`, `userrem`, `versions`