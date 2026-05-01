# Fast Track to Dart & Flutter

Here's a focused, no-fluff plan to get productive in Dart and Flutter in roughly 2–4 weeks (assuming you already know at least one OOP language like JS/TS, Java, Swift, or Kotlin).

## Week 1 — Dart fundamentals (3–5 days)

Don't spend more than a week on Dart in isolation. You learn it best by writing Flutter.

**Must-know Dart features (different from most languages):**

- `late`, `final`, `const` — and when each matters
- Null safety (`?`, `!`, `??`, `??=`, `?.`)
- Named/optional/required parameters: `({required String name, int? age})`
- Records and pattern matching (Dart 3): `(int, String)`, `switch` with patterns
- `Future` / `async` / `await` and `Stream` / `await for`
- Mixins and extension methods
- Cascade operator `..`

**Resources (pick one, not all):**

- Official tour: [dart.dev/language](https://dart.dev/language) — read the whole thing in a sitting
- DartPad: [dartpad.dev](https://dartpad.dev) — run snippets without installing anything

**Drill:** Build a CLI todo app in pure Dart. Forces you to use classes, async, file I/O, and error handling.

## Week 2 — Flutter core (5–7 days)

**Setup once:**

```bash
brew install --cask flutter
flutter doctor
flutter create my_app && cd my_app && flutter run
```

**The 20% of Flutter that gets you 80% of the way:**

- **Widget tree mental model** — everything is a widget; widgets are cheap and rebuilt often.
- **Stateless vs Stateful** — know when each is appropriate.
- **Layout primitives:** `Column`, `Row`, `Stack`, `Expanded`, `Flexible`, `Padding`, `SizedBox`, `Container`.
- **Constraints flow down, sizes flow up** — read *Understanding Constraints*. This single page prevents 80% of layout headaches.
- **Lists:** `ListView.builder`, `GridView.builder`.
- **Navigation:** start with `Navigator.push/pop`, then learn `go_router`.
- **Forms & input:** `TextField`, `TextEditingController`, `Form`, `FormField`.
- **Theming & Material 3:** `ThemeData`, `ColorScheme.fromSeed`.
- **Async UI:** `FutureBuilder`, `StreamBuilder`.

**Best single resource:** the official Flutter codelabs — the "Your first Flutter app" and "Adaptive apps" ones cover the essentials.

## Week 3 — State management & real apps (7 days)

This is where most people get stuck. Pick one approach and ship something:

| Approach   | Use when                                       |
| ---------- | ---------------------------------------------- |
| `setState` | Local UI state only                            |
| Provider   | Simple, beginner-friendly                      |
| Riverpod   | What I'd recommend for new projects in 2026    |
| BLoC       | Larger teams, event-driven preference          |

Don't shop around. Pick Riverpod, read its docs once, build with it.

**Add these packages early — they're nearly universal:**

- `dio` or `http` — networking
- `freezed` + `json_serializable` — immutable models & JSON
- `go_router` — navigation
- `shared_preferences` or `hive` — local storage
- `flutter_hooks` (optional but nice with Riverpod)

## Week 4 — Ship something real

The fastest learning happens when you ship. Build one of these end-to-end:

- A weather app hitting a real API (covers networking, async, JSON, state)
- A note-taking app with local persistence (covers storage, forms, lists)
- A clone of a screen from an app you use daily (covers layout precision)

Then deploy a web build (`flutter build web`) so you have something to show.

## High-leverage tips

- Use **Flutter DevTools** from day one — the widget inspector teaches you the tree faster than any tutorial.
- `flutter run` with hot reload (`r`) — keep the app running while you code; you'll iterate 10x faster.
- **Read widget source code.** When you wonder "what does `Expanded` actually do?", cmd-click into it. The Flutter source is well-commented.
- **Avoid these traps early:** unnecessary `Container`s, deeply nested build methods (extract widgets!), and reaching for state-management libraries before understanding `setState`.

## Channels worth bookmarking

- **Flutter YouTube channel** — official "Widget of the Week" series is gold
- **Code with Andrea** — clear, opinionated Riverpod/architecture content
- **Reso Coder** — clean architecture deep dives

## TL;DR

1. Skim Dart language tour (1 day) → build a CLI app (1 day)
2. Do the official Flutter codelab + Constraints article (3 days)
3. Pick Riverpod, build a weather app with real API (4 days)
4. Build one polished project end-to-end and deploy it

If you want, tell me your background (what languages/frameworks you already know) and what kind of app you eventually want to build, and I'll tighten this plan into something specific to you.

---

## Notes

### Null safety (`?`, `!`, `??`, `??=`, `?.`)

**Example:**

```dart
import 'package:flutter/material.dart';

class NullSafetyDemo extends StatefulWidget {
  @override
  _NullSafetyDemoState createState() => _NullSafetyDemoState();
}

class _NullSafetyDemoState extends State<NullSafetyDemo> {
  // 1. String? (Nullable) - Can start as null
  String? username;

  // 2. late (Promise) - I will initialize this before use
  late String greeting;

  @override
  void initState() {
    super.initState();
    // Initializing the 'late' variable
    greeting = "Welcome back";
  }

  void updateData() {
    setState(() {
      // 3. ??= (Null-Aware Assignment)
      // Only assigns 'Alex' if username is currently null
      username ??= "Alex";
    });
  }

  @override
  Widget build(BuildContext context) {
    // 4. ?? (If-Null / Fallback)
    // Display 'Stranger' if username is null
    String displayName = username ?? "Stranger";

    return Scaffold(
      body: Column(
        children: [
          Text("$greeting, $displayName"),
          // 5. ?. (Conditional Access)
          // length is only accessed if username is NOT null
          Text("Name length: ${username?.length}"),
          ElevatedButton(
            onPressed: () {
              // 6. ! (Null Assertion)
              // Only use if you are 100% sure it's not null (will crash if null!)
              print(username!.toUpperCase());
            },
            child: Text("Force Uppercase"),
          ),
        ],
      ),
    );
  }
}
```

### Records (Dart 3)

Records bundle multiple values into a single lightweight, immutable value — like anonymous tuples with optional named fields. No class declaration needed.

**The basics:**

```dart
// Positional record: a (int, String)
var point = (1, 'hello');
print(point.$1); // 1
print(point.$2); // hello

// Named record fields
var user = (name: 'Ada', age: 36);
print(user.name); // Ada
print(user.age);  // 36

// Mixed positional + named
var http = (200, message: 'OK');
print(http.$1);       // 200
print(http.message);  // OK
```

A record's **type** is its shape, e.g. `(int, String)` or `({String name, int age})`. Two records with the same shape are interchangeable.

**Returning multiple values (the classic use case):**

```dart
// Return type written inline — no class needed
(double min, double max) bounds(List<double> xs) {
  xs.sort();
  return (xs.first, xs.last);
}

void main() {
  // Destructure on the spot:
  final (lo, hi) = bounds([3.1, 1.4, 9.2, 2.7]);
  print('range: $lo..$hi'); // range: 1.4..9.2
}
```

**Destructuring with pattern matching:**

```dart
final user = (name: 'Ada', age: 36);

// Destructure named fields
final (:name, :age) = user;
print('$name is $age');

// In a switch
String label((int, int) point) => switch (point) {
  (0, 0)         => 'origin',
  (_, 0)         => 'on x-axis',
  (0, _)         => 'on y-axis',
  (var x, var y) => 'point at ($x, $y)',
};
```

**Structural equality (no boilerplate):**

```dart
final a = (1, 'hi');
final b = (1, 'hi');
print(a == b); // true

// Works as Map keys / Set elements out of the box:
final scores = <(String, String), int>{
  ('chess', 'Ada'):  1800,
  ('chess', 'Alan'): 2100,
};
print(scores[('chess', 'Ada')]); // 1800
```

**When NOT to use records:**

- Public API that will evolve — use a class (or `freezed`).
- More than ~3–4 fields — naming a class becomes worth it.
- When field meaning isn't obvious from context. `(double, double)` — is that `(lat, lng)` or `(x, y)`? Prefer named fields or a class.

Rule of thumb: records are perfect for *local*, *transient* groupings — return values, internal helpers, map keys, switch patterns. For domain models, reach for a class.

