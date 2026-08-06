
<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/68c1f8f2-52c0-40c6-b613-ab7716c4d54e"
    alt="EcoLife Logo" 
    width="600"
  />
</p>

**Eco-Life** is a native mobile application that brings together carbon-footprint tracking, sustainable challenges, environmental recommendations, eco-friendly places, and an educational recycling game.

The project was designed for **EcoEspacio Digital** to transform sustainability concepts into an approachable mobile experience where users can understand their environmental impact, build better habits, and learn through interaction.

> [!NOTE]
> This repository is a public portfolio case study. The source code, mobile projects, databases, internal documentation, configuration files, and client assets remain private because the original software was developed for a client.

---

## Overview

Eco-Life combines three main areas of environmental awareness:

- **Impact tracking** through a carbon-footprint calculator and emission history.
- **Sustainable habits** through recommendations, daily challenges, and streaks.
- **Environmental education** through eco-friendly place discovery and the Cleany Roads game.

The system includes separate native applications for Android and iOS, on-device SQLite persistence, category-based emission calculations, mobile data visualization, and game-state management.

> [!IMPORTANT]
> Eco-Life displays educational carbon estimates based on configured emission factors and user-provided activity data. It does not produce certified carbon inventories or environmental audits.

---

## Project User Manual

<p align="center">
  <a href="https://drive.google.com/file/d/1ocuMxwf9O5aK-DyhkRg7Yn4bBX9B75Wb/preview">
    <img src="https://img.shields.io/badge/Watch_Project_Preview-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="Watch the EpiCentro project pitch on Google Drive" />
  </a>
</p>

<p align="center">
  Open the external video to see EcoLife's interface and main user flows.
</p>

> [!NOTE]
> The video is hosted on Google Drive and opens in a separate viewer. Public access depends on the sharing permissions configured for the file.

---

## Source Code Access

<p align="center">
  <a href="mailto:rock.gule@gmail.com?subject=Eco-Life%20Repository%20Access%20Request">
    <img src="https://img.shields.io/badge/Request_Source_Access-2E7D32?style=for-the-badge" alt="Request Eco-Life source access by email" />
  </a>
</p>

<p align="center">
  Send an access request to <a href="mailto:rock.gule@gmail.com?subject=Eco-Life%20Repository%20Access%20Request">rock.gule@gmail.com</a> for professional review, recruitment, or an authorized technical evaluation.
</p>

> [!NOTE]
> Access requests are evaluated individually and may require authorization from EcoEspacio Digital. Sending a request does not guarantee access or grant permission to copy, redistribute, or reuse the software.

---

## Project Goals

The project was created to:

- Help users understand the environmental impact of everyday habits.
- Estimate carbon emissions across transport, energy, food, and waste.
- Preserve a local emission history and visualize progress over time.
- Encourage sustainable behavior through daily challenges and streaks.
- Present environmentally responsible businesses and locations.
- Teach recycling concepts through an educational mobile game.
- Deliver comparable native experiences for Android and iOS.
- Keep the primary educational and tracking features available offline.

---

## Core Modules

| Module | Main Capabilities | Status |
|---|---|---|
| Sustainability Dashboard | Environmental tips, challenge generation, daily progress, and streak visualization | Implemented |
| Carbon-Footprint Calculator | Emission estimates for transport, energy, food, and waste | Implemented |
| Emission History | On-device records, daily totals, category summaries, and performance charts | Implemented |
| Eco-Friendly Places | Cards with business names, addresses, schedules, and reference images | Curated catalog implemented; dynamic nearby discovery remains partial |
| Cleany Roads | Waste collection, recycling, energy management, obstacles, scoring, audio, and high-score persistence | Implemented; performance optimization remains pending |
| Android Application | Kotlin, Jetpack Compose, Compose Navigation, and SQLite | Implemented |
| iOS Application | Swift, UIKit, Storyboards, FMDB/SQLite, and chart visualization | Implemented |

---

## How It Works

Eco-Life uses separate native implementations for Android and iOS while maintaining the same product goals and primary modules.

```mermaid
flowchart TD
    U["User"] --> A["Android App\nKotlin + Jetpack Compose"]
    U --> I["iOS App\nSwift + UIKit"]
    A --> DA["Android On-Device\nSQLite Storage"]
    I --> DI["iOS On-Device\nSQLite Storage"]
    A --> X["Curated Content\nand Optional Services"]
    I --> X
```

Both applications calculate estimates from local emission factors and user inputs. The results are stored on the device and reused by the dashboard, charts, challenge system, and game progress views.

Android and iOS were developed as independent native codebases. They share product requirements and visual direction, not a cross-platform runtime.

---

## 1. Sustainability Dashboard

The home experience combines environmental information with behavior-focused challenges.

It includes:

- A carousel of practical sustainability recommendations.
- A generated ecological challenge.
- Protection against multiple simultaneous challenges.
- Weekly completion indicators.
- Current and highest streak tracking.
- Integration between challenge progress and calculator activity.
- Local persistence of supported progress between sessions.

Example challenge themes include:

```text
Use a bicycle or walk for a nearby trip.
Use a reusable shopping bag.
Avoid air conditioning for one day.
Reduce unnecessary partial device charging.
Use lids while cooking to reduce energy consumption.
```

> [!IMPORTANT]
> The challenge system is intended to encourage reflection and consistency. It does not independently verify real-world behavior beyond the activity recorded inside the application.

---

## 2. Carbon-Footprint Calculator

The calculator estimates emissions from user-selected habits and activity values.

| Category | Example Inputs |
|---|---|
| Transport | Land, air, water, and alternative transportation activities. |
| Energy | Household devices and energy-consuming activities. |
| Food | Meat, dairy, fruits and vegetables, and processed foods. |
| Waste | Recyclable, organic, and inorganic waste. |

The general calculation model combines:

```text
Configured emission factor
        ×
User activity or consumption value
        ×
Recorded quantity or duration
        ↓
Estimated carbon emissions
```

Each category provides its own selection interface and validation rules before the result is stored.

> [!CAUTION]
> Calculation results depend on the configured factors, assumptions, units, and user-provided data. They should be interpreted as educational estimates.

---

## 3. Emission History and Visualization

Calculated entries are stored locally and aggregated by date and category.

The application can display:

- Total emissions for the current day.
- Transport, energy, food, and waste contributions.
- Historical emission records.
- Changes in estimated emissions over time.
- Line or bar visualizations depending on the platform.
- Data used by the challenge and streak systems.

Android uses SQLite together with mobile charting libraries. The iOS implementation uses SQLite through FMDB and renders category summaries with native chart components.

---

## 4. Eco-Friendly Places

The places module presents environmentally oriented businesses and locations through visual cards.

Each card can include:

- Business or location name.
- Address.
- Working days.
- Opening hours.
- Reference image.

The evaluated implementation includes curated local place data. The original product scope also considered dynamic nearby discovery through Google Maps and the user's location.

> [!NOTE]
> Location-based discovery remains a planned or partial integration until its production behavior, permissions, and live data source are fully validated.

---

## 5. Cleany Roads

**Cleany Roads** is an educational game designed to reinforce recycling and urban environmental awareness.

The player controls **Cleany**, a robot responsible for collecting waste and returning it to the appropriate recycling area while navigating an urban environment.

Implemented gameplay concepts include:

- Touch-based character movement.
- Waste collection.
- Limited carrying capacity.
- Recycling or depositing collected waste.
- Energy management.
- Vehicle and environmental obstacles.
- Collision handling.
- Score and high-score tracking.
- Music and sound effects.
- Persistent high scores stored locally.

```text
Move through the city
        ↓
Collect waste
        ↓
Avoid obstacles and manage energy
        ↓
Deposit collected waste
        ↓
Increase the score and high score
```

> [!WARNING]
> The final project test report identified longer loading times on lower-end devices and recommended an additional performance-optimization pass.

---

## 6. Local Data Persistence

The applications use SQLite to preserve important user progress on the device.

| Data Area | Stored Information |
|---|---|
| Emissions | Factor, activity value, date, category, and quantity or duration. |
| Daily History | Aggregated values for transport, energy, food, and waste. |
| Challenges | Daily status and streak progress. |
| Game | Current high score and game-related progress. |
| Reference Data | Emission factors and category definitions. |

The Android implementation uses `SQLiteOpenHelper`. The iOS implementation uses a bundled SQLite database accessed through FMDB.

> [!IMPORTANT]
> Uninstalling the application or clearing its local storage may remove the user's history unless a separate backup mechanism is provided.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Android | Kotlin, Jetpack Compose, Material, Compose Navigation |
| iOS | Swift, UIKit, Storyboards |
| Local Persistence | SQLite, SQLiteOpenHelper, FMDB |
| Data Visualization | MPAndroidChart, YCharts, DGCharts/Charts |
| Game Interaction | Compose gestures, UIKit views, collision detection, timers |
| Audio | Android MediaPlayer, native iOS audio APIs |
| Maps and Places | Google Maps dependency and curated local place data |
| Development Tools | Android Studio, Gradle, Xcode, Swift Package Manager |
| Testing | JUnit, AndroidX Test, Espresso, manual validation, usability testing |

---

## Conceptual Data Model

The private mobile implementations separate the main responsibilities into the following concepts:

| Concept | Responsibility |
|---|---|
| Emission Entry | Factor, activity value, date, category, and recorded quantity. |
| Daily History | Aggregated transport, energy, food, and waste totals. |
| User Progress | Daily challenge state, current streak, and highest streak. |
| High Score | Best score achieved in Cleany Roads. |
| Emission Factor | Reference value used by a calculator category. |
| Eco-Friendly Place | Name, address, schedule, and reference image. |

> [!NOTE]
> This is a high-level conceptual description. Executable schemas, local databases, configuration files, and infrastructure identifiers are intentionally excluded.

---

## Key Technical Decisions

- **Native platform development:** Android and iOS use their respective SDKs and interface frameworks.
- **Offline-first core features:** calculations, challenges, recommendations, history, and game progress rely primarily on local data.
- **Category-based calculator design:** emission inputs are separated into transport, energy, food, and waste modules.
- **Local relational persistence:** SQLite supports history, aggregation, streaks, and high scores without requiring a cloud account.
- **Shared product behavior:** both platforms follow the same functional requirements while allowing platform-specific implementation choices.
- **Gamified sustainability:** challenges, streaks, and Cleany Roads turn environmental education into repeatable interactions.
- **Curated place fallback:** local listings remain available while dynamic location-based discovery is incomplete or unavailable.

---

## Reliability and Fallback Behavior

| Situation | System Behavior |
|---|---|
| No internet connection | Calculator, local recommendations, challenges, history, and game remain available. |
| Application restarted | SQLite restores supported emission, streak, and high-score data. |
| External place service unavailable | Curated place cards remain available. |
| Low-end device | Core features remain available, but game loading and rendering may require optimization. |
| New calculator entry | Category totals and historical charts are recalculated from local records. |

---

## Privacy and Security

The project applies privacy and configuration controls at multiple levels:

- Primary progress and emission history are stored locally.
- The core experience does not require a cloud account.
- Platform service files and credentials remain outside the public case study.
- Internal databases and user-generated records are not published.
- Development-machine and Xcode user metadata are excluded.
- Client assets and internal project documents remain private.

> [!WARNING]
> API keys, platform service files, local databases, environment-specific paths, and privileged configuration must never be committed to the public portfolio repository.

---

## Public Repository Scope

This repository is intentionally documentation-only.

It does not contain:

- Android or iOS source code.
- Client or user data.
- Credentials or platform service files.
- Local databases or executable schemas.
- Internal requirements, plans, or test evidence.
- Development-machine or Xcode user metadata.
- Proprietary logos, screenshots, illustrations, audio, or game assets.

> [!IMPORTANT]
> Installation, build, and execution instructions are intentionally omitted because the original software is private and is not distributed through this repository.

Authorized reviewers may request access by emailing [rock.gule@gmail.com](mailto:rock.gule@gmail.com?subject=Eco-Life%20Repository%20Access%20Request).

---

## Project Status

The documented version includes the main sustainability dashboard, carbon-footprint calculator, local emission history, challenge and streak system, curated place directory, and Cleany Roads game for Android and iOS.

The following areas require additional work or production validation:

- Performance optimization for Cleany Roads on lower-end devices.
- Greater navigation consistency between modules and platforms.
- Production-ready nearby-place discovery.
- Cloud backup and optional cross-device synchronization.
- Broader automated unit, UI, and database migration tests.
- Accessibility review and assistive-technology support.
- Formal review and versioning of the configured emission factors.

The project's internal validation report documented successful functional, requirements, and usability tests, while identifying game performance and navigation consistency as the primary remaining concerns.

---

## Technical Concepts Demonstrated

This project demonstrates:

- Native Android development with Kotlin.
- Declarative interfaces with Jetpack Compose.
- Native iOS development with Swift and UIKit.
- Platform-specific navigation architecture.
- SQLite schema design and local persistence.
- Carbon-estimation workflows.
- Time-series and category-based data visualization.
- Offline-first application design.
- Daily challenge and streak systems.
- Touch-based game interaction.
- Collision detection and game-state management.
- Audio integration on mobile platforms.
- Cross-platform requirements alignment.
- Client-focused software delivery and validation.

---

## Possible Improvements

Future versions could include:

- Verified and regularly updated emission-factor datasets.
- Personalized sustainability goals and progress reports.
- Cloud synchronization with explicit user consent.
- Secure export and deletion of local history.
- Live nearby-place search with permission-aware location handling.
- Place filtering by distance, category, rating, and opening hours.
- Additional Cleany Roads levels, objectives, and accessibility settings.
- Sprite and audio optimization for lower-end devices.
- Shared design tokens to improve Android and iOS visual consistency.
- Automated calculation, persistence, and UI test suites.
- Localization for additional languages.
- Accessibility improvements for screen readers and reduced-motion preferences.

---

## License

This case study is publicly available for portfolio review purposes only.

The original source code, mobile projects, visual assets, audio, documentation, databases, screenshots, logos, and other private project materials may not be used, copied, modified, redistributed, sublicensed, reverse engineered, or used commercially without explicit permission from their respective owners.

No open-source license for the original software is granted through this repository.

All rights reserved to EcoEspacio Digital and contributors unless otherwise stated.

> [!IMPORTANT]
> Third-party frameworks, libraries, services, media, and reference data remain subject to their own licenses and terms.

---

## Disclaimer

Eco-Life is an educational sustainability tool. Its calculations are estimates and may vary according to the emission factors, assumptions, units, and activity data used by each platform version.

The application does not replace a certified carbon inventory, lifecycle assessment, environmental audit, or professional sustainability consultation.

> [!CAUTION]
> Do not use Eco-Life estimates for regulatory reporting, compliance decisions, carbon-credit verification, or other high-stakes environmental claims without independent professional validation.


