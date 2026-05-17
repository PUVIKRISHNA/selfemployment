# Hasta Shilpa - Bamboo & Cane Artisan Hub

An Android application designed for bamboo and cane artisans in the Western Ghats region, bridging traditional craftsmanship with modern design aesthetics.

## Features

### 1. Design Trends Feed
- Browse modern bamboo/cane product designs with card-based UI
- Filter by categories: Furniture, Lighting, Decor, Kitchen, Storage
- View difficulty levels and material requirements

### 2. Blueprint Viewer (Zoomable)
- Pinch-to-zoom blueprints using PhotoView library
- Detailed measurements for each blueprint
- Export blueprints as PDF documents with all dimensions

### 3. Material Tracker
- Log bamboo poles, cane strips, tools used per batch
- Track quantities, unit costs, and total expenditure
- Date-wise material usage history

### 4. Direct Marketplace (Simulated)
- List finished products for sale with pricing
- Browse community marketplace feed
- Track product status (Available/Sold)

### 5. Price Suggester
- Calculate fair pricing based on materials + labor + overhead
- Customizable overhead and margin percentages
- Detailed price breakdown display

## Tech Stack

- **Language**: Kotlin + Java
- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 34
- **Storage**: JSON files (local, no external DB)
- **UI**: Material Design 3, RecyclerView, CardView, BottomNavigationView
- **Libraries**: Glide, PhotoView, Gson

## Building

```bash
./gradlew assembleDebug
```

The APK will be generated at:
```
app/build/outputs/apk/debug/app-debug.apk
```

## Project Structure

```
app/src/main/java/com/hastashilpa/app/
├── MainActivity.kt          # Bottom navigation host
├── auth/                    # Login/Register with JSON-based auth
├── models/                  # Data classes (User, Design, Blueprint, Material, Product)
├── data/                    # Repositories and JSON storage manager
├── ui/
│   ├── trends/             # Design trends feed
│   ├── blueprint/          # Zoomable blueprint viewer
│   ├── tracker/            # Material tracking
│   ├── marketplace/        # Product marketplace
│   └── price/              # Price calculator
└── utils/                   # PDF generation utility
```

## Authentication

- JSON-based local authentication (no external services)
- Password hashing with SHA-256
- Session persistence via SharedPreferences

## License

This project is for educational and community development purposes.
