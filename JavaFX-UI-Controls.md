# What is JavaFX

JavaFX is the newest of three UI toolkits created by Oracle for the Java Virtual Machine. It can be used for making graphical user interfaces, and provides:

- A Windowing system (handles application window (which can be multiple), dialogs, etc)
- Layouts
- Styling
- Basic UI Controls
- Observable Properties 
- Event System

Note that JavaFX is focused purely on the ability to create a GUI and provide input and output to them. It has no opinions and offers very little in regards to creating and managing an application. Things such as Navigation, maintaining a backstack of pages, etc are beyond the scope of JavaFX. JavaFX can be used to create such things, but developers expecting guidance via framework to develop desktop applications will find this wholly insufficient on its own. As such, JavaFX should be considered a low level library.

# What is TornadoFX

TornadoFX is a small framework build on top of JavaFX that makes building applications in Kotlin using the JavaFX able to be done in a more idiomatic way. It is what is called a "RCP Framework" or Rich Client Platform. This provides simple tools for navigation, wizards, an event bus, dependency injection, scoping, and basic application lifecycle functionality. While Android developers might find this to be insufficient, simple, and immature, they would find it closer to what they expect from Android than in JavaFX on its own.
