# Pixel Pit

Pixel Pit is a native iPhone app for customizing pixel-art cars, working on them in an interactive garage, and sending them on simulated drives. Live Activities show trip status on the Lock Screen and on iPhones with Dynamic Island.

| Workshop | Apex Arrow customizer | Coastline at night | Settings |
| --- | --- | --- | --- |
| <img src="screenshots/garage.png" alt="Pixel Pit workshop with a car on the lift and service controls" width="205"> | <img src="screenshots/apex-arrow-customizer.png" alt="Apex Arrow preview with selectable body and parts" width="205"> | <img src="screenshots/coastline-night.png" alt="Pixel Pit car driving on a coastal road at night" width="205"> | <img src="screenshots/settings.png" alt="Pixel Pit Settings with the appearance toggle and grouped app guides" width="205"> |

[See the Forest route in daylight](screenshots/forest-day.png).

## Recent updates

- **Apex Arrow cockpit.** The helmeted driver appears on the road across all four body styles and stays seated when the car stops. The garage and customizer show the empty cockpit.
- **Settings.** An appearance toggle sits above four expandable app guides. Privacy, credits, and support are grouped in one panel.
- **Garage and driving.** The workshop has an interactive lift, lights, and tool drawer. Drivers can switch routes and day or night lighting during a trip.

![Apex Arrow stock, sport, off-road, and grand touring variants. The left column shows the parked artwork and the right column shows the driver on the road.](screenshots/apex-arrow-driver.png)

## Engineering highlights

- SwiftUI and Canvas render the garage, road lighting, and customizable cars. The app and widget share the vehicle artwork.
- The simulation recalculates fuel and wear from elapsed time when the app reopens. Garage saves and trips are stored locally.
- ActivityKit receives a compact trip snapshot for system-managed presentation. XCTest covers simulation and persistence, with simulator UI tests for garage workflows.

**Stack** · Swift, SwiftUI, Canvas, WidgetKit, ActivityKit, XCTest · iOS 17+

This repository is a portfolio showcase. The source repository is private.
