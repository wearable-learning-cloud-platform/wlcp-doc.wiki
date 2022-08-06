# WearableLearning Release Notes 2022.1

_Author reference: [Francisco Castro](https://github.com/franciscastro)_

These **WearableLearning Release Notes** details new features added, bug fixes, and feature updates to the WearableLearning platform ecosystem. 

Development Milestones included: 
[Winter 2022](https://github.com/wearable-learning-cloud-platform/wlcp-issues/milestone/2?closed=1)


## New Features

### Game Editor

* **Undo and Redo functionality |**
[#27](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/27), 
[#188](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/188)

> The Game Editor now has Undo and Redo functionalities to enable users to easily undo and redo immediate changes in their game.

* **Saving and Loading system with Save History |** 
[#150](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/150), 
[#159](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/159), 
[#168](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/168), 
[#186](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/186)

> The Game Editor now has a new Saving and Loading system which uses a Save History model for users to track saves of their game. Changes in the game (_e.g.,_ editing a state) are _autosaved_ and appears in the Save History. Users can also do a _manual save_ which enables users to name or label their save point.


### Game Player: Browser

* **Simplified login for game-playing |**
[#126](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/126), 
[#171](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/171)

> Users can now play games by entering a PIN and their name without needing to create an account on WearableLearning. This makes it easier to log students into WearableLearning to play games, especially in class or activity settings.

### Android App - Game Player

* **Android app for Game Playing on mobile |**
[#35](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/35)

> An Android app has been developed to improve the game playing experience on mobile. This enables a smoother game playing experience and avoid issues related to browser performance.


## Feature Updates

### Game Editor

* **Button renaming |**
[#15](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/15)

> The buttons for the transitions can now be renamed. This enables an enhanced game playing experience to clearly indicate game pathways within the games through buttons.

* **Updated transition editor to display 'Else' input |**
[#22](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/22)

> The Transition Editor now has an option for 'All other inputs' that enables user to explicitly declare behavior for any other input for the color sequence and text entry transitions.

* **Adjusted auto-scrolling for usability |**
[#156](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/156)

> The auto-scrolling speed for dragging states within the Game Editor has been adjusted to improve usability when editing games.

* **Updated color sequence user interaction to be clickable |**
[#162](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/162)

> Building a color sequence from the Transition Editor now requires clicking the color boxes instead of dragging the colors. This improves the usability and accessibility of the color sequence interaction.

* **Game Editor updated for small screens |**
[#166](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/166),
[#184](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/184), 
[#187](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/187)

> The Game Editor now accommodates small screens. The toolbar now collapses toolbar options into a drop-down to accommodate smaller screen sizes or browser resizing. The Game Editor dialog elements and scrollbars have been updated to adjust to screen/browser resizing.

* **Clearer game loading experience |**
[#209](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/209), 
[#231](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/231) 

> The game loading screen now clearly displays your game selections for loading them into the editor. This makes it easier to find and load games for you to edit.

### Game Player: Browser

* **Updated color sequence user interaction to be clickable |**
[#162](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/162)

> Building a color sequence from the Game Player interface now requires clicking the color boxes instead of dragging the colors. This improves the usability and accessibility of the color sequence interaction.

### WearableLearning Web Platform

* **Platform user input elements updated |**
[#149](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/149)

> User input elements (_e.g.,_ textboxes, selection dialogs) across the WearableLearning Game Editor, Game Manager, and Game Player interfaces have been updated to ensure that user inputs are secure and behave consistently across the platform.

* **Indicator for incorrect logins |**
[#179](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/179)

> Users are now notified when they use incorrect account information when logging into WearableLearning.

### WearableLearning Website ([wearablelearning.org](http://wearablelearning.org/))

* **Contact form |**
[#154](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/154)

> The [Contact form](http://wearablelearning.org/#contact) on the WearableLearning website is now available as a Google Form that can be filled out by users to contact WearableLearning developers and researchers.


## Bug Fixes

### Game Editor

* **State/transition editing error messages fixed |**
[#147](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/147)

> The error messages displayed when editing states and transitions have been fixed to display the appropriate error messages based on context.

* **Un-selectable user interface elements updated |**
[#177](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/177)

> User interface elements in the Game Editor that do not require user interaction are now updated to prevent user interactions such as highlighting. This enables users to correctly focus interactions on game editing interface elements.

* **Modifying transitions now provides clearer indicators |**
[#185](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/185)

> The transition editor now provides clearer indicators to show what kind of transition type is being used and what the options selected for the transition type are.

* **Uploading files to states is now a smoother experience |**
[#207](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/207) 

> You can now upload multiple files like images, sound, and video to display different media to different teams. This enables you to move players from different teams to different parts of the game and provide a various game experiences to players.

* **Transition deletion functionality fixed |**
[#221](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/221)

> Deleting transitions now provides a smoother experience across different ways to delete transitions (_e.g.,_ removing states and connections associated with a transition).

### Game Manager

* **Game Manager start game dialog fixed |**
[#181](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/181)

> The Game Manager start game dialog now displays the correct prompts and instructions for starting games.

* **Game instance interactions updated |**
[#175](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/175), 
[#211](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/221)

> Interactions related to starting or ending game instances have now been updated to improve user experience. Game instance tiles now appear/disappear immediately after starting/ending game instances without needing to refresh the game manager. 

### Game Player: Browser

* **Improved connectivity during game playing |**
[#215](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/215)

> We've fixed a bug that caused some server connectivity issues when loading games to play. All backend server systems have now been updated to their latest versions and settings have been updated for a smoother game connection experience.

* **Improved game playing screen displays |**
[#216](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/216), 
[#225](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/225)

> We've fixed bugs where some game resources (_e.g.,_ text or images) do not load properly, or some UI elements (_e.g.,_ buttons) become hidden after user interaction. All game resources now load completely on the game screens and game element interactions have been updated so users have a smoother experience playing games.

* **Game Player name input error message fixed |**
[#232](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/232)

> The error message displayed when entering a blank name when joining games has been fixed to display the appropriate error message.

### WearableLearning Development and Engineering Tools

* **Docker, Spring Boot, and Jenkins configurations |**
[#46](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/46), 
[#152](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/152), 
[#174](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/174)

> Docker, Spring Boot, and Jenkins configurations have been updated to address internal database and server issues.

* **Data model configuration updates |**
[#176](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/176)

> The data model has been updated for the Game ID to accommodate a larger range of values.

