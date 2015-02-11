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
```

Future options:
```matlab
plt.eval('3nm');
plt.add_mark('reject', [1:3, 5, 8:10]);

plt.visible_epochs(); % or just plt.epochs()
plt.visible_events(); % or just plt.events()
plt.marks('vis');
```