# Toraku

Simple time tracking for events

![Toraku Screenshot](docs/demo.png)

## Example Event

Toraku loads event schedules from a simple JSON array. Each segment has a title,
duration in minutes, and type. Speaker and music are optional.
Schedules may include `//` comments, which is handy for temporarily commenting
out segments.

```json
[
  {
    "title": "Opening Remarks",
    "durationMinutes": 5,
    "type": "intro"
  },
  {
    "title": "Scaling SwiftUI at Acme",
    "speaker": "Jane Doe",
    "durationMinutes": 25,
    "type": "talk"
  },
  {
    "title": "Q&A",
    "durationMinutes": 5,
    "type": "qa"
  },
  {
    "title": "Break",
    "durationMinutes": 15,
    "type": "break",
    "music": "audio/break.mp3"
  },
  {
    "title": "Closing Notes",
    "durationMinutes": 5,
    "type": "outro"
  }
]
```

Set the event start time in the header. The timer follows the scheduled event
clock, so if an event starts at 10:00 and you press Play at 10:15, Toraku shows
15 minutes already elapsed.

When a segment has a `music` path, Toraku plays that MP3 with a 2-second fade in
and fade out. Relative music paths are resolved from the loaded schedule file's
folder.

Requires macOS 26.2 or later and Apple Silicon.
