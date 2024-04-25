## Why we need this
### A quick intro by ChatGPT

> A Model-View-Controller (MVC) structure is crucial in software development for its ability to enhance code organization, maintainability, and scalability. At its core, MVC divides an application into three interconnected components: the Model, responsible for managing data and business logic; the View, responsible for presenting the model to the user interface; and the Controller, which acts as an intermediary, handling user input and updating the Model accordingly.

> This separation of concerns promotes a clean and modular codebase, where each component operates independently, making it easier to understand, maintain, and extend the application. Moreover, MVC facilitates collaboration among developers, as they can work on different components simultaneously without interfering with each other's code.

> Furthermore, MVC fosters reusability, as components can be reused across different parts of the application or even in entirely separate projects. This reusability not only saves development time but also ensures consistency and reduces the likelihood of errors.

> Overall, the MVC structure is indispensable for building robust, flexible, and maintainable software systems, making it a cornerstone of modern software development practices.

<p align="center" >
  <img width=400 src="https://github.com/mrvisscher/activity-browser/assets/103424764/4a22a771-737c-4cc4-8661-c193241caa7e" />
</p>



### MVC in the Activity Browser - Brightway2 
How can we apply this philosophy to Activity Browser to create an application that is better maintainable in the future? Two of the components of the Model View Controller structure are easily defined to our use case: The view, which is supplied by Qt/Pyside2 through various widgets and other components, and the model, which is supplied through Brightway2, or specifically bw2data, which handles storage of LCA data.

The controller, is more difficult to pin down. Although we have controller classes in the Activity Browser for manipulating various aspects of the model, these controllers are also responsible for updating the view by emitting various signals, while at the same time, a lot of the model-manipulating logic is also found within the widget classes themselves. In short: our concerns are not separated, leading to the messy and hard to maintain structure that can be seen below.
<p align="center" >
  <img width=400 src="https://github.com/mrvisscher/activity-browser/assets/103424764/1fb9f6d1-3f59-4e81-85f6-5b8163323e31" />
</p>

To work towards a structured Activity Browser it's clear that two things need to happen:
1. All intermediary code should move out of the view, and into the controller: **Refactoring the controller**
2. The view should not be updated by the controller, but by the model instead: **Refactoring the model**

## Refactoring the controller
The new controller should have the following prerequisites
* Contains all intermediary code
* Is clearly structured
* Is easy to expand
* Is easy to test

For these reasons we went for a modular approach that introduces a new ABAction class. This ABAction represents a single user action that may change the model or makes use of Brightway in any other way. For example you may subclass it to create a _Delete Activity_ action. Within the Action's `triggered` method you would put the code that is necessary to delete the Activity from the model.

Within the view, you can easily import the actions as a QAction, or QButton and add the action to the relevant menu's or toolbars. There is not further need to manipulate the model from within the view, as everything is handled by the different ABActions. 

Because the ABActions are modular (i.e. there is a single subclass for each action a user can take), they can be easily structured through naming and folder schemes, they can be easily expanded by adding more actions if needed, and they're easily tested, as each action can be tested individually.

> **Note** ABActions are now subclasses of QActions, but this creates a lot of boilerplate and makes it more difficult than it has to be to expand with new actions. I want to refactor ABActions once more to make them more functional and create `@classmethods` to generate QActions and QToolButtons instead.

## Refactoring the model
The new model should have the following prerequisites
* Is intuitive to connect to from the view
* Is intuitive to manipulate from the controller
* Will update the model on any change
* Is lightweight

The core of the model for Activity Browser is and will always be Brightway2. Brightway2, or more specifically bw2data, manages the state of the model in its underlying data structures, and we manipulate them through Brightway2. Problem is: Brightway2 has no inherent way to notify the user of any model changes. If the user wants to inspect the model, they must do so explicitly by reloading certain aspects of said model. Because we want to update our tables and other widgets right after the model changes, we need to find a way of getting notified that it has changed. 

In PySide/Qt this notifying is done through Signals. A QObject may have one or more Signals that it will trigger when its internal state changes, which will cause connected callback functions (or Slots) to be executed. If you're building a widget and want it to be updated when another object changes, you connect the relevant Slot of your widget to the relevant Signal of the other object. Intuitive and clear. It is this functionality that we need to expand to Brightway as well.

_For example_: if we want the Exchanges table in an Activity overview to be synchronised once the Activity changes in Brightway, we would connect to the Activity through it's `changed` Signal and connect it to the table's `sync` Slot like so: `get_activity(key).changed.connect(self.sync)`

To achieve this, we must wrap bw2data in a way that it's objects will contain and send Signals, which raises two issues:
1. Modifying bw2data is non-trivial, there are multiple ways to do so with different pros and cons
2. Signals can only be sent from QObjects, which are expensive to initialise 

### Modifying bw2data
In short, to make bw2data emit the right Signals we need to hook into the bw2data logic right after the model gets changed. As an example, for an Activity this would be right after `activity.save()`. We would want to add some signalling logic after that function has been executed to emit the `activity.changed` Signal for that Activity. But also the `database.changed` Signal for the Database that the Activity is in.

There are two main approaches to wrap bw2data in such a way that enable us to add this signalling logic to its dataclasses. One would be to subclass the necessary dataclasses, and wrap the logic around the `super()` call. The other would be to patch bw2data during runtime and insert the logic into the necessary methods then.

At a first glance, subclassing would be the favourable approach. It is a common practice within Python and creates code that is clear to read and follow through your codebase. Furthermore, it made sense for the changes we planned to make: adding functionality to the existing code. Patching on the other hand, is harder to read and maintain, and will in essence replace an entire method, instead of building on top of it.

However, Brightway2 is not a dumb module. During initialisation, it creates different singletons and database instances that rely on each other to function properly. Subclassing doesn't work for these instances, as Brightway2's internal functionality would use the original classes, not the subclasses that we've extended. At that point you need to either subclass all the internal classes and functions that use those instances as well, or create a pseudo-wrapper that only works in certain scenarios.

Patching, on the other hand, gives us the possibility to "inject" our signalling logic right where we need it. This will make sure that it is used by all underlying Brightway2 logic as well, which takes a lot of trouble out of our hands. An added bonus is that after patching is done, you can apply Brightway2 functionality just as you normally would, and all the right Signals would be send. As a contributor you wouldn't have to worry about whether the GUI gets updated properly, you just write Brightway2 code, and the patches take care of the rest.

### Initialising QObjects
A typical Brightway2 project has tens of thousands of activities and hundreds of thousands of exchanges. If we were to initialise QObjects for each of these data classes, project load times would skyrocket. However, Signals can only be initialised and emitted from QObjects. So, we need to find a way to initialise the bare minimum of QObjects that we need to emit all the right Signals.

We can do so by only initialising a QObject for a Brightway2 data class when we try to connect to one of its Signals for the first time. That way we only need to initialise these expensive objects when we need them, for example when we open an Activity window, or a Method table. Enter: QUpdaters, the final interface between Brightway2 and our view.

QUpdaters are QObjects which have the purpose to hold the Signals for non-QObject Brightway2 data classes. QUpdaters always have a Brightway2 counterpart like a specific Activity, or the `bw2data.databases` metadata instance. However, QUpdaters are something you only need to think about when working on the bw2data patches, as their Signals should be directly available through the data classes they represent. This requires some effort whilst setting up, but is more intuitive in the end.

> _Example_ We want developers to be able to connect to the `bw.projects` instance to get signalled when the current project changes. We created a QUpdater `qdatabases` that contains the `current_changed` Signal and then made this Signal available to the developer by patching a `current_changed` property into `bw2data.projects` that returns the `current_changed` signal of `qdatabases`. Now the developer can simply use `bw.projects.current_changed.connect()` to sync when the current project changes.

QUpdaters for singletons like `bw.databases` or `bw.projects` can already be initialised during load-time. Their numbers are small and we know we will need to connect to them anyways. Others, like the QUpdaters for Databases, Activities and Exchanges, should not be persistent or loaded before being needed, as discussed before. They can be accessed through a special list QObject that can be iterated over to check whether a QUpdater for a certain bw2data data class exists, or that can be used to request a QUpdater if it is needed to connect to. 

A non-persistent QUpdater can be instantiated through the appropriate list object, and will remove itself when no signals are connected to it anymore.

Emitting through the QUpdater Signals should be done through the `emitLater()` method, rather than emitting them directly. The QUpdater will cache the emit requests and emit the cache when either the main event loop wakes (e.g. after some blocking code) or when the QThread in which the request was made finishes work. Synchronising the necessary tables is expensive, and this way we keep the system lean.

## The resulting system

<p align="center" >
  <img width=400 src="https://github.com/mrvisscher/activity-browser/assets/103424764/5ca2971d-52d7-46a0-9586-11fa34a397a5" />
</p>