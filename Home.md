Work in progress collection of learnings of tornadofx and comparison to Android!

```
Android:
Major Framework Components:
    Application
        - Accessible from all activities (and fragments via attached activity)
        - Singleton
        - Provides a context suitable for a lot of Android functionality
            - accessing the database
            - accessing resources
            - accessing storage
        - Persists through things like rotation changes/minimization
            - Still subject to arbitrary Android Process death
                - Android process death is MUCH MORE rare than acitivity death, only really happens on constrained resources
    Activity
        - coordinates between the UI and the Android Framework
        - Death happens "frequently"
            - on minimization (like going home and then opening the app again)
            - on rotation changes
        - Instantiation is handled by the Android Framework- not direct
        - Handles Android events/lifecycle stuff
        - Provides functionality for navigation to other activities or fragments
        - configuring and inflating layouts
    Fragment
        - Small composable components that can be embedded in an acitivity
        - has some lifecycle and Android Framework coordination
        - can detached and persist when the acitivity dies
    ViewModel
        - can hold live objects
        - databinding to the view
        - persist through activity death

    What to use them for:
        Application:
            - App initialization
            - Configuring/setting up dependency Injection 
                - the main object that holds things like Repositories/Data Sources/other Singleton type structures
        Activity:
            - app navigation
            - view inflation
        Fragment: 
            - Small composable "controls" 
            - can persist through activity death
        ViewModel
            - where you want to inject domain classes/ use cases (model)
            - databinding
            - delegate work to model

TornadoFX:
    App:
        - Launcher of first default Workspace
        - Docks main View
    View:
        - allows for javafx "DSL"
        - connects to dependency injection framework
        - Consider this "mostly" like an Android Acitivity
            - not going to handle navigation to other views
            - Workspace "lifecycle calls"
                - lifecycle is more primitive because no concern for process death, view destruction
    Fragment:
        - similar to view in functionality but not singleton
        - treat this similar to fragment in Android
            - handles connections to the tornadofx framework
                - dependency injection
                - lifecycle
                - references to App/ primary stage (primary window) classes, etc
        - Not a substitute for control/layouts - should hold controls within it and delegate
    Workspace:
        - handles navigation stack
    Wizard:
        - handles navigation stack to "construct" something
        - provides a mechanism for executing code on completion
    ViewModel:
        - databinding
        - delegate work to the model


https://developer.android.com/codelabs/android-dagger#0


Things we learned:
Javafx/TornadoFX:
    layouts tend to set their pref min/height based on the largest child layouts
        - this means they by nature try to use as little space as necessary
    stage is how full screen or maximized should operate

    Region can resize (can also do vgrow/hgrow)
    Pane is a region with public access to manipulate child nodes

    having a parameter assigned to a layout adds it to the TornadoFX DSL:
        example:

        var header: Toolbar by singleassign()

        vbox {
            header = toolbar {

            }
        }

```
