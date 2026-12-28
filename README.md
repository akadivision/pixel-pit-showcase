# Pixel Pit

Pixel Pit is a native iPhone app for customizing pixel-art cars, servicing them in an interactive garage, and sending them on simulated drives. It uses Live Activities to show trip status on the Lock Screen and on iPhones with Dynamic Island.

| Garage | Forest drive | Coastline at night |
| --- | --- | --- |
| <img src="screenshots/garage.png" alt="Pixel Pit garage with a pixel-art car and fuel gauge" width="240"> | <img src="screenshots/forest-day.png" alt="Pixel Pit car driving through a forest in daylight" width="240"> | <img src="screenshots/coastline-night.png" alt="Pixel Pit car driving on a coastal road at night" width="240"> |

## Engineering highlights

- Renders customizable cars, garage scenes, and road lighting using SwiftUI and Canvas.
- Recalculates fuel and wear from elapsed time when the app reopens. Trip simulation and garage saves are local.
- Shares car artwork between the app and widget extension. ActivityKit receives a compact snapshot for system-managed presentation.
- Includes XCTest coverage for simulation state and persistence, plus simulator UI tests for garage workflows.

**Stack** · Swift, SwiftUI, Canvas, WidgetKit, ActivityKit, XCTest · iOS 17+

This repository is a portfolio showcase. The source repository is private.
