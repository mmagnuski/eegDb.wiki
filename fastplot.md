#### fastplot
`fastplot` is a fast and convenient object-oriented signal plotter (an alternative to eeglab's `eegplot`).
It is intended to be easy to work with not only through the gui commands and mouse clicks but also programmaticaly. 
Starting up `fastplot` is very easy:
```matlab
plt = fastplot(EEG);
```

### Keybord and mouse interface
The biggest difference from `eegplot` is that you do not see any buttons - almost the whole figure is used for signal display. Navigation is available through keybord:  
:arrow_right: - go one unit (one epoch) further in time  
:arrow_left:  - go one unit (one epoch) back in time (yes, `fastplot` allows for time-travel! :smile:)

You can also navigate the signal vim-like:  
`h` - go back one unit  
`l` - go one unit forward  
`w` - go one window forward  
`b` - one window back  
Prefixing the movement with a number executes the movement command this many times.
For example `4w` will move you four windows forward.


`fastplot` allows you to mark signal in a variety of ways:  
`m` - choose currently used mark type  
`am` - add mark type  
`left mouse button` - clicking an epoch marks it with current mark type (note that you can mark one epoch with several marks)  
`shift + left mouse button` - mark all epochs since last mouse click with the current mark type.

### API
You can ask the gui to refresh from the command line (or script/function):
```matlab
% refresh the gui
plt.refresh();
```

You can also invoke movement commands this way:
```matlab
% move the window by 2 units forward
plt.move(2);
```

Or use the `eval` method to pass a string that will be evaluated as if it was a series of key presses:
```matlab
plt.eval('3b');
```

```matlab
% adding new mark type
new_mark.name = 'new mark';
new_mark.color = [0.4, 0.7, 0.2];
plt.add_mark(new_mark);

% select mark as currently active
plt.use_mark('new mark');

% mark epochs
plt.mark('reject', [1:3, 5, 8:10]);
```

plt.visible_epochs(); % or just plt.epochs()
plt.visible_events(); % or just plt.events()
plt.marks('vis');
```