# WearableLearning Release Notes 2022

_Last update: [Francisco Castro](https://github.com/franciscastro)_

This **WearableLearning Release Notes** details new features added, bug fixes, and feature updates to the WearableLearning platform ecosystem for 2022. 

Milestones included: 
[Winter 2022](https://github.com/wearable-learning-cloud-platform/wlcp-issues/milestone/2?closed=1)


## New Features

### Game Editor

* [#27](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/27)
**| Undo and Redo functionality**

> The Game Editor now has Undo and Redo functionalities to enable users to easily undo and redo immediate changes in their game.

* [#150](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/150)
**| Saving and Loading system with Save History**

> The Game Editor now has a new Saving and Loading system which uses a Save History model for users to track saves of their game. Changes in the game (_e.g.,_ editing a state) are _autosaved_ and appears in the Save History. Users can also do a _manual save_ which enables users to name or label their save point.

### Android App - Game Player

* [#35](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/35)
**| Android app for Game Playing on mobile**

> An Android app has been developed to improve the game playing experience on mobile. This enables a smoother game playing experience and avoid issues related to browser performance.


## Feature Updates

### Game Editor

* [#15](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/15)
**| Button renaming**

> The buttons for the transitions can now be renamed. This enables an enhanced game playing experience to clearly indicate game pathways within the games through buttons.

* [#22](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/22)
**| Updated transition editor to display 'Else' input**

> The Transition Editor now has an option for 'All other inputs' that enables user to explicitly declare behavior for any other input for the color sequence and text entry transitions.

* [#166](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/166),
[#184](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/184), 
[#187](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/187)
**| Game Editor updated for small screens**

> The Game Editor now accommodates small screens. The toolbar now collapses toolbar options into a drop-down to accommodate smaller screen sizes or browser resizing. The Game Editor dialog elements and scrollbars have been updated to adjust to screen/browser resizing.

* [#209](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/209), 
[#231](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/231) 
**| Clearer game loading experience**

> The game loading screen now clearly displays your game selections for loading them into the editor. This makes it easier to find and load games for you to edit.

### WearableLearning Web Platform

* [#149](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/149)
**| Platform user input elements updated**

> User input elements (_e.g.,_ textboxes, selection dialogs) across the WearableLearning Game Editor, Game Manager, and Game Player interfaces have been updated to ensure that user inputs are secure and behave consistently across the platform.


## Bug Fixes

### Game Editor

* [#177](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/177)
**| Un-selectable user interface elements updated**

> User interface elements in the Game Editor that do not require user interaction are now updated to prevent user interactions such as highlighting. This enables users to correctly focus on game editing interface elements.

* [#185](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/185)
**| Modifying transitions now provides clearer indicators**

> The transition editor now provides clearer indicators to show what kind of transition type is being used and what the options selected for the transition type are.

* [#207](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/207) 
**| Uploading files to states is now a smoother experience**

> You can now upload multiple files like images, sound, and video to display different media to different teams. This enables you to move players from different teams to different parts of the game and provide a various game experiences to players.

* [#221](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/221)
**| Transition deletion functionality fixed**

> Deleting transitions now provides a smoother experience across different ways to delete transitions (_e.g.,_ removing states and connections linked to a transition).

### Game Manager

* [#181](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/181)
**| Game Manager start game dialog fixed**

> The Game Manager start game dialog now displays the correct prompts and instructions for starting games.

* [#175](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/175), 
[#211](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/221)
**| Game instance interactions updated**

> Interactions related to starting or ending game instances have now been updated to improve user experience. Game instance tiles now appear/disappear immediately after starting/ending game instances without needing to refresh the game manager. 

### Game Player (Browser)

* [#215](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/215)
**| Improved connectivity during game playing**

> We've fixed a bug that caused some server connectivity issues when loading games to play. All backend server systems have now been updated to their latest versions and settings have been updated for a smoother game connection experience.

* [#216](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/216), 
[#225](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/225)
**| Improved game playing screen displays**

> We've fixed bugs where some game resources (_e.g.,_ text or images) do not load properly, or some UI elements (_e.g.,_ buttons) become hidden after user interaction. All game resources now load completely on the game screens and game element interactions have been updated so users have a smoother experience playing games.

* [#232](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/232)
**| **

