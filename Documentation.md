# Dart doc comments

You make a doc comment by putting `///` right before something.

```dart
// normal comment, boring
int x;

/// doc comment 😎
int y;
```

Anything can have a doc comment! The only exception is stuff inside a function.

```dart
/// class!
class Class {
  /// class member!
  bool value = false;

  /// class method!
  void foo() {
    // gotta have a normal comment here
    int i = 0;
  }
}
```

This lets you do a lot of cool things:
- link to something else using `[brackets]`
- use `{@template}` and `{@macro}` to reference documentation from somewhere else
- add bullet points, code snippets, and more, using [Markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

You can see the documentation any time you hover your mouse on the relevant text:

![Dart doc comments](https://github.com/theheartcenter-one/thc/assets/10457200/d8a7dc64-a4fe-4ba2-801a-fa58323d1a10)

And when you publish an open-source package, the doc comments are automatically published online too! (See [pub.dev/documentation/provider](https://pub.dev/documentation/provider/latest/) as an example.)

<br>

### Doc comment conventions

Doc comments should be written in complete sentences, and they should be useful (as per the [style guide](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo#avoid-useless-documentation) from the wiki in the Flutter source code repository).