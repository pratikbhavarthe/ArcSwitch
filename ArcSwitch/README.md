# ArcSwitch (SwiftUI)

A lightweight SwiftUI arc switch / selector control. It renders a rounded arc background with a movable white indicator and evenly spaced labels arranged along the arc. Users can drag to adjust the selection or tap labels to jump to a value. The included demo lives in `ContentView.swift` and defines the `ArcSwitchView`.

## Features
- Animated arc background with rounded caps
- Tap-to-select labels positioned along the arc
- Drag gesture to scrub between values
- Live numeric readout mapped from angle to value (1.0–4.0 by default)
- Simple configuration via `ArcMenuConfig`

## How it works
The control is composed of a few small types:
- `ArcMenuConfig` – central configuration for radius, line height/gap, and allowed angle range
- `ArcBackground` – a `Shape` that draws a stroked arc with rounded ends
- `BackNumberView` – lays out numeric labels along the arc and handles tap selection
- `ArcTextView` – positions a view (the numeric readout) at the midpoint of the indicator arc
- `ArcSwitchView` – brings everything together, manages state, and handles drag gestures

Angle-to-value mapping is handled by a small helper `convertRange(value:minvalue:maxvalue:minrange:maxrange:)`.

## Usage
You can drop the view into your SwiftUI hierarchy:

```swift
struct ContentView: View {
    var body: some View {
        ArcSwitchView()
            .padding()
            .background(Color.black)
    }
}
