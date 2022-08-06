# WearableLearning Release Notes 2021.1

_Author reference: [Francisco Castro](https://github.com/franciscastro)_

These **WearableLearning Release Notes** details new features added, bug fixes, and feature updates to the WearableLearning platform ecosystem. 

Development Milestones included: 
[Fall 2021](https://github.com/wearable-learning-cloud-platform/wlcp-issues/milestone/1?closed=1)


## New Features

### Game Editor

* **Timer transition functionality |**
[#133](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/133), 
[#138](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/138)

> Timers can now be added as a transition between states. This enables the creation of games with time-based interactions (_e.g.,_ moving a player to a state after the timer expires, providing countdowns)

* **Random transition functionality |**
[#134](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/134), 
[#138](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/138), 
[#148](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/148), 
[#155](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/155)

> Randomization can now be added as a transition between states. This enables the creation of games with transitions that routes players to random transitions.


## Feature Updates

### Game Editor

* **Color sequence transition editor updated |**
[#128](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/128)

> The color sequence transition editor has been updated to add clear visual cues to indicate the number of colors in the sequence as well as add a functionality to clear color sequences.

* **Game Editor interface updated for better user experience |**
[#163](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/163), 
[#167](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/167)

> The WearableLearning Game Editor interface has been updated to remove deprecated interface elements and reposition interface elements for a cleaner interface and a better user experience.


## Bug Fixes

### Game Editor

* **State editor dialog fixed |**
[#112](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/112)

> States can now be correctly renamed through the _State title_.

* **State dragging error fixed |**
[#127](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/127)

> States can now be positioned in the Game Editor so that child states can be dragged and placed above parent states.

* **Game saving/rename/copy updated |**
[#130](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/130), 
[#136](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/136), 
[#144](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/144), 
[#151](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/151)

> The game saving feature has been updated to address issues related to copying games, renaming games, and saving a game using a name that already exists in the database.

* **Transition input checking updated |**
[#132](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/132)

> Transitions have been updated to check for similarity on text and color sequence input. This enables users to track the inputs they use in their game designs.

* **Transition implementation updated |**
[#122](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/122), 
[#131](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/131), 
[#135](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/135), 
[#143](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/143)

> The internal technical implementation of transitions has been updated to address errors.

### WearableLearning Development and Engineering Tools

* **Session timeouts updated |**
[#115](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/115)

> Session timeouts have been updated to address user access issues.

* **Language locale implementations updated |**
[#119](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/119), 
[#120](https://github.com/wearable-learning-cloud-platform/wlcp-issues/issues/120)

> Language localization has been fixed to address English and Spanish translations.

