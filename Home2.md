# Harbour-NAppGUI Sprint 1

## Strategy

* The strategy will be to create functionality parallel to `gtwvw`, based on the `gtwvw demo` application.
* This new functionality is being implemented with NAppGUI.
* Once ready, the `gtwvw` functions will be removed.
* We will finish by refactoring the code, renaming functions, etc, in order to leave a pure NAppGUI GT.
* Once everything is working properly on Windows, we will compile on Linux. The necessary adjustments will be made.
* After macOS version.

## In progress

* Create a NAppGUI application main Window
* Create and attach a menubar to main Window
![gtnap_windows_menu](https://user-images.githubusercontent.com/42999199/183255278-ccca480e-a8b0-490e-b315-5a0918f68bfc.png)

* Create a TextView for terminal emulation

![gtnap_terminal](https://user-images.githubusercontent.com/42999199/183257697-026ea34b-5b6a-4361-9393-9a8ce66a8d5b.png)

* Create a widgets panel

![gtnap_widgets](https://user-images.githubusercontent.com/42999199/183259023-e4826a02-dd6d-49e0-b78e-b0ef1b0dbb0c.png)

## Questions

* What tools/procedures do you use to debug Harbor programs? Breakpoints, inspect variables, etc.

* Commands of the type `@ 0, 0 SAY "This is line 0"` are displayed in a drawing area, simulating a text terminal. It's true?

## What's next?

* Implement a full nappgui-wrapper into harbour. In this way, the application will be able to create any interface configuration with the required widgets and drawing areas.

* Terminal text commands (like `@ 0, 0 SAY "This is line 0"`) cannot be mixed into GUI layouts. They can be redirected to "terminal widget" (see images). This terminal can be integrated into GUI, show in other window, hide it, show it again, etc.

 

