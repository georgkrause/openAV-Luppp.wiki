The main thing about this repository is the testing branch, where i collect all PRs which are in the main repository to provide a simple way to do some tests. Here is a list of the current stuff which needs testing:

### User point of view
- Controller maps from the time before the clear clip feature should work.
- Binding midi events with the Luppp GUI should work. 
- When Track sends and track outputs are active, all ports output the right stuff
- Panning, Track Fader and Track Sends controls should be smoothed (No noise on rapid changes)
- Right click on a clip allows you to choose the length to be recorded.
- The top right fader sets the volume for the input. This also applies for recorded clips.
- When the Mix button is off, there should be no output on the sends, even if the Snd-Button is turned on.

### Developers point of view
- There is a proposal for a clang-format file for unifying the coding style.