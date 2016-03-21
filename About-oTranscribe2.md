oTranscribe is used by thousands of people every day -- but the code is messy, undocumented and untested. **oTranscribe2** is an attempt to rewrite the application from the ground up to enhance:

- Stability: Well-tested code should hopefully result in fewer bugs for end users.
- Extensibility: Well-structured and well-documented code is easier to add new features to.
- Permanence: Both of the above will hopefully ensure that oTranscribe is able to adapt to future changes to the web platform.

I've made a start, but I need your help. Below is the current to-do list of everything I would like to re-implement into oTranscribe (and a few new features below that). If you would like to contribute, please pick one of the to-do list items below, or [suggest an enhancement](https://github.com/oTranscribe/oT2/issues/new).

Thanks!

\- Elliot Bentley

## Guidelines for contributing

Please keep the following in mind if you are contributing code:

- Write tests for any new code you add. Tests are in the `test` directory and use [Chai](http://chaijs.com) for assertions. Please don't break any old tests; modify them if appropriate. Untested code, or code which breaks existing tests, will not be merged.
- Please edit documentation (currently stored in Readme) to match any additions or changes.
- Any additional libraries should be carefully considered before adding, as they will increase page weight.
- Feel free to [open a ticket on GitHub](https://github.com/oTranscribe/oT2/issues/new) to discuss how any task should be approached.

## Existing features to re-implement:


- [x] Skip backwards before resume
- [x] Control speed
- [x] Scrubbable progress bar (with file name)
- [ ] Storage
  - [ ] Autosaving
  - [ ] History panel
  - [ ] History for file
- [ ] Multiple language support
- [ ] Help page (or maybe a link to page on github wiki)
- [ ] "Last media"
- [ ] Browser filetype compatibility
  - [ ] check when loading in a file
  - [ ] provide message in UI
- [ ] Export
  - [ ] Export panel
  - [ ] Export plain text
  - [ ] Export Markdown
  - [ ] Export to Google Drive
  - [ ] Export to OTR
- [ ] Import OTR
- [ ] Select media file
- [ ] Clear media file
- [ ] Video files (with player in corner)
- [ ] YouTube
- [ ] Offline access (with ServiceWorkers)
- [ ] Keyboard shortcuts
  - [x] Should all work even when text editor is focused (add class 'mousetrap' to '.text-editor')
  - [x] Esc: Play/pause
  - [x] F1 (or Ctrl+1): Rewind
  - [x] F2 (or Ctrl+2): Fast-forward
  - [x] F3 (or Ctrl+3): Slow down
  - [x] F4 (or Ctrl+4): Speed up
  - [x] Ctrl+B: Bold
  - [x] Ctrl+I: Italic
  - [x] Ctrl+U: Underline
  - [x] Ctrl+J: Insert timestamp
  - [ ] Ctrl+S: Manual backup
- [ ] Bugfix (Safari only): When removing formatting, caret jumps to end of line
  
## New features to add:

- [ ] Cloud storage
  - [ ] Dropbox
  - [ ] Google Drive
- [ ] Right-to-left language support
- [ ] Soundcloud support
- [ ] Switch (text editor) files