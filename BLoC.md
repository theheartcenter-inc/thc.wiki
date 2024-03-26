<p align="center"> 
  <image src="https://github.com/theheartcenter-one/thc/assets/10457200/b1bba798-b28e-457f-8e02-0fdd43961a2a" alt="BLoCs" width="67%" />
</p>

<p align="center"> 
A Business Logic Component (BLoC) is a chunk of code that helps to manage the state of the app without directly controlling the UI.
</p>

<br>

## Flutter BLoCs

Flutter is open-source: anyone can publish a package, so we have lots of BLoC state management options.

#### Built-in classes

You can make a BLoC in Flutter without any third-party libraries, by using a combination of `ChangeNotifier` and `InheritedWidget`.

#### [provider](https://pub.dev/packages/provider)

**Provider** is the recommended package in Flutter's [simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple) page:

> If you are new to Flutter… this is probably the approach you should start with. The provider package is easy to understand and it doesn’t use much code. It also uses concepts that are applicable in every other approach.

The **provider** package builds off of Flutter's `InheritedWidget` to make new classes that are easier to work with and don't require as much code to set up, including `Provider`, `ProviderBuilder`, and `Consumer`.

#### [flutter_bloc](https://bloclibrary.dev)

Just like how **provider** builds on top of default widgets, **flutter_bloc** builds off of **provider** widgets to make new classes:
- `Bloc` takes UI events as inputs and then outputs a stream of states that can rebuild widgets with new values.
- `Cubit` is similar but more simple: instead of defining events, you create a `Cubit` object and then use object methods to create new states.
- `BlocProvider`, `BlocBuilder`, and `BlocConsumer` were copied from the **provider** package and then adapted to work with `Bloc`s and `Cubit`s.

#### [riverpod](https://riverpod.dev)

The same team that published **provider** decided to mix the letters around and release another package with even more features.

**Riverpod** incorporates elements from **provider**, and also other concepts, including code generation and the **flutter_hooks** package.

<br>

## Nate's opinions

<details>
<summary>click to expand, or maybe just skip this part</summary>

<br>

**provider**: I'm a big fan. It makes existing Flutter classes more convenient and easier to use.

**riverpod**: From what I've read from a few places, this package is powerful but also difficult to learn. The developers have said [they're waiting](https://riverpod.dev/docs/concepts/about_code_generation#should-i-use-code-generation) on features like static metaprogramming to be implemented in Dart before riverpod can reach its full potential.
All in all, I'm very interested in this package, but I don't think it's a good fit for our project.

**flutter_bloc**: _[Insert a strongly-worded negative statement here.]_ This package (and its documentation) adheres to the BLoC pattern as closely as possible: UI and business logic should be decoupled, which means that stateful widgets should never be used.

The worst part, in my opinion, is the `Bloc` class. "Take a stream of events as input and produce a stream of states as output" sounds wonderful, and I really like the way that `Cubit` does it. But in order to make a `Bloc` class, you also need to create an additional class declaration _for each event_.

This is what terms like "boilerplate" and "spaghetti code" were made to describe.

</details>

<br>

## This project

We're using the **provider** package to simplify app state management, along with some ideas borrowed from **flutter_bloc**. Classes such as `Cubit` and `BlocProvider` can be found in [**bloc.dart**](https://github.com/theheartcenter-one/thc/blob/main/lib/models/bloc.dart).