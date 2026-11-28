# <a name="screen-reader-support"></a>Screen Reader Support (Experimental)

Screen reader support is **experimental**. It covers the main editing workflows, and results vary by device, operating system, and screen reader.

## <a name="screen-reader-activation"></a>Turn it on

Turn on your device's screen reader (TalkBack or VoiceOver). In the Android and iOS apps, Spck notices and switches the open file to an accessible text field. There's no setting in Spck to change.

In that mode you can read, select, and edit text as usual. Autosave, undo, and redo still work, and read-only files stay read-only. Turn off the screen reader to get the normal editor back.

## <a name="screen-reader-navigation"></a>What works

- Buttons, tabs, file tabs, search, and Git actions have labels in your app language.
- File and project rows can be opened with the screen reader or a keyboard. Folders announce whether they're expanded.
- Git status letters are read along with file names, so you don't need the colors.
- Settings announce their labels and states. Forms announce errors.
- Dialogs keep focus inside while open and return it when closed.

**With a physical keyboard:** **Tab** moves between controls, **Enter** or **Space** activates, **Escape** closes menus, and **←** / **→** collapse and expand folders.

## <a name="screen-reader-limitations"></a>Limitations

- The accessible text field only turns on in the Android and iOS apps. The browser and embedded editor don't switch automatically.
- Advanced editing features and some other screens may not work well with every screen reader.

## <a name="screen-reader-feedback"></a>Send feedback

If a control has no label, focus gets lost, or reading or editing doesn't work, email [support@spck.io](mailto:support@spck.io). Include your app version, device, OS version, screen reader, and the steps to reproduce it.
