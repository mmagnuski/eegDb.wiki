#### eegplt
`eegplt` is intended to be easy to work with not only through gui commands and mouse clicks but also programmaticaly. 
Initialization is very easy:
```matlab
plt = eegplt(EEG);
```
Other options:
```matlab
% refresh the gui
plt.refresh();
% move the window by 2 units forward
plt.move(2);

% adding new mark type
new_mark.name = 'new mark';
new_mark.color = [0.4, 0.7, 0.2];
plt.add_mark(new_mark);

% select mark as currently active
plt.use_mark('new mark');
```

Future options:
```matlab
plt.eval('3nm');
% mark epochs
plt.mark('reject', [1:3, 5, 8:10]);

plt.visible_epochs(); % or just plt.epochs()
plt.visible_events(); % or just plt.events()
plt.marks('vis');
```