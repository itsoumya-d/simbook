# SimBook (ChaatBook)

SimBook is a cross-platform Flutter application providing distilled, chapter-by-chapter book summaries and audio narration. Built with Flutter 3.41, Riverpod state management, and Hive local persistence, it delivers an offline-first reading and listening experience.

## Quick Start

Prerequisites: Flutter SDK 3.41+ and Dart SDK 3.9+.

```bash
cd chat_book
flutter pub get
flutter run
```

To run on a specific platform:

```bash
flutter run -d chrome     # Web
flutter run -d macos      # macOS desktop
```

## Features

- **Offline-First Catalog & Search**: Deterministic, case-insensitive keyword and topic matching across titles, authors, categories, and tags without external network dependencies.
- **Chapter-by-Chapter Summaries**: Structured key takeaways, formatted summaries, and reading progress tracking.
- **Audio Playback Engine**: Integrated audio service with background playback and seek controls (`just_audio`).
- **State & Storage**: Reactive state management with `flutter_riverpod` and persistent user preferences via Hive.

## Verification & Testing

Every change is verified with strict static analysis and unit regression suites:

```bash
cd chat_book
flutter pub get
flutter analyze --no-fatal-warnings --no-fatal-infos
flutter test
```

### Sample Search Execution Output

```
$ flutter test test/catalog_search_test.dart
00:00 +0: catalog search normalizes case and surrounding whitespace
00:00 +1: catalog search includes existing tags
00:00 +2: catalog search matches words across title and author
00:00 +3: blank search does not return the entire catalog
00:00 +4: unknown query is empty and existing author search still works
00:00 +5: matches subtitle, category and subcategory without inventing results
00:00 +6: filters books strictly by topic, genre, or category
00:00 +7: All tests passed!
```

## Architecture

- `chat_book/lib/shared/models`: Domain models (`Book`, `CatalogSearch`, `MockBooksData`) and serialization.
- `chat_book/lib/features`: Feature modules covering book exploration, reading view, audio narration, and user shelf.
- `chat_book/test`: Widget and unit test suites covering catalog search, query route state, and error recovery.
