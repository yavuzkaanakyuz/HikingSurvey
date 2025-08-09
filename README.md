# HikingSurvey

A modern SwiftUI application that collects and analyzes user opinions about hiking using Apple's Natural Language framework for real-time sentiment analysis. The app visualizes sentiment data through interactive charts and provides an intuitive interface for gathering user feedback.

![Swift](https://img.shields.io/badge/Swift-5.0-orange.svg)
![iOS](https://img.shields.io/badge/iOS-18.4%2B-blue.svg)
![SwiftUI](https://img.shields.io/badge/SwiftUI-5.0-green.svg)
![Xcode](https://img.shields.io/badge/Xcode-16.3-blue.svg)

## 📱 Features

- **Real-time Sentiment Analysis**: Leverages Apple's NaturalLanguage framework to analyze user responses and determine sentiment scores
- **Interactive Data Visualization**: Beautiful donut charts using Swift Charts to display sentiment distribution
- **Dynamic User Interface**: Modern SwiftUI interface with responsive design for both iPhone and iPad
- **Sentiment Categories**: Automatically categorizes responses as Positive, Negative, or Moderate
- **Sample Data**: Pre-populated with example responses for immediate demonstration

## 🛠 Technologies & Frameworks

### Core Technologies

#### **SwiftUI**
The app is built entirely with SwiftUI, Apple's declarative UI framework. SwiftUI enables:
- Declarative syntax for building user interfaces
- Automatic support for Dark Mode, Dynamic Type, and localization
- Real-time preview capabilities during development
- State management through property wrappers (@State, @Binding)

#### **Natural Language Framework**
Apple's on-device machine learning framework for natural language processing:
- `NLTagger`: Core class for analyzing text
- Sentiment scoring ranging from -1.0 (most negative) to 1.0 (most positive)
- Privacy-focused: All processing happens on-device
- No internet connection required for analysis

#### **Swift Charts**
Apple's native charting framework introduced in iOS 16:
- `SectorMark`: Creates the donut chart segments
- `chartForegroundStyleScale`: Applies custom colors to chart segments
- `chartBackground`: Enables custom chart overlays (hiking figure icon)
- Fully integrated with SwiftUI's declarative syntax

## 📂 Project Architecture

The project follows a clean, modular architecture with separation of concerns:

```
HikingSurvey/
├── HikingSurveyApp.swift       # App entry point and configuration
├── Views/
│   ├── ContentView.swift       # Main view controller and state management
│   ├── ChartView.swift         # Donut chart visualization component
│   └── ResponseView.swift      # Individual response card component
├── Models/
│   ├── Response.swift          # Data model for user responses
│   └── Sentiment.swift         # Sentiment enumeration and utilities
├── Services/
│   └── Scorer.swift            # NaturalLanguage sentiment analysis service
└── Assets.xcassets/            # App icons and color assets
```

### Architecture Patterns

#### **MVVM-Inspired Structure**
While not strictly MVVM, the app follows similar principles:
- **Models** (`Response`, `Sentiment`): Pure data structures
- **Views** (`ContentView`, `ChartView`, `ResponseView`): UI components
- **Logic** (`Scorer`): Business logic separated from views

#### **State Management**
- Uses SwiftUI's `@State` property wrapper for local state
- Unidirectional data flow ensures predictable UI updates
- Responses array serves as the single source of truth

## 🏗 Component Breakdown

### **HikingSurveyApp.swift**
- App lifecycle management
- Window configuration
- Entry point using `@main` attribute

### **ContentView.swift**
- Main view orchestrator
- Manages response collection state
- Handles user input and response persistence
- Coordinates between input field and display components

### **ChartView.swift**
- Visualizes sentiment distribution using Swift Charts
- Implements donut chart with custom styling
- Features centered hiking icon overlay
- Dynamically updates based on response data

### **ResponseView.swift**
- Individual response card display
- Shows sentiment icon with appropriate coloring
- Responsive layout with proper padding and styling

### **Response.swift**
- Core data model with UUID identification
- Computed property for sentiment determination
- Sample data for demonstration purposes

### **Sentiment.swift**
- Enumeration for three sentiment categories
- Score-based initialization logic (thresholds at ±0.2)
- UI configuration (icons and colors)
- Conforms to `Plottable` protocol for charting

### **Scorer.swift**
- Encapsulates NaturalLanguage framework usage
- Configures `NLTagger` for sentiment analysis
- Returns normalized sentiment scores

## 🎨 Design Decisions

### Color Palette
- **Positive**: Orange (`#FD7D00`) - Energetic and optimistic
- **Negative**: Navy Blue (`#142E69`) - Calm but serious
- **Moderate**: Teal (`#00707D`) - Balanced and neutral

### UI/UX Principles
- **Immediate Feedback**: Real-time sentiment analysis upon submission
- **Visual Hierarchy**: Chart at top, responses below, input at bottom
- **Accessibility**: High contrast colors and semantic UI elements
- **Responsive Design**: Adapts to various screen sizes and orientations

## 🚀 Getting Started

### Prerequisites
- macOS 14.0 or later
- Xcode 16.3 or later
- iOS 18.4+ deployment target

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/HikingSurvey.git
```

2. Open the project in Xcode:
```bash
cd HikingSurvey
open HikingSurvey.xcodeproj
```

3. Select your target device or simulator

4. Build and run (⌘+R)

## 📊 How Sentiment Analysis Works

The app uses Apple's NaturalLanguage framework to analyze text sentiment:

1. **Text Input**: User enters their opinion about hiking
2. **Tokenization**: `NLTagger` processes the text
3. **Sentiment Scoring**: Framework returns a score between -1.0 and 1.0
4. **Categorization**: 
   - Score > 0.2 → Positive 😊
   - Score < -0.2 → Negative 😔
   - -0.2 ≤ Score ≤ 0.2 → Moderate 😐
5. **Visualization**: Updates chart and adds response card

## 🔧 Customization

### Modifying Sentiment Thresholds
Edit the initialization logic in `Sentiment.swift`:
```swift
init(_ score: Double) {
    if score > 0.2 {        // Adjust positive threshold
        self = .positive
    } else if score < -0.2 { // Adjust negative threshold
        self = .negative
    } else {
        self = .moderate
    }
}
```

### Adding New Sample Responses
Update the static array in `Response.swift`:
```swift
static let sampleResponses: [String] = [
    // Add your custom responses here
]
```

### Customizing Chart Appearance
Modify `ChartView.swift` to adjust:
- Inner radius ratio for donut thickness
- Chart legend position
- Background icon size and appearance
