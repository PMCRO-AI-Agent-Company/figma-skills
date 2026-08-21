# Visual Standard Cover Options

When executing the cover-generation step, the Maker should match the design to
the theme of the target PMCR-O sub-project.

Below is the design spec that the generator should follow when applying
coordinates:

| Cover Style               | Background Hex | Typography               | Graphic Accents              | Fits Best                                   |
| ------------------------- | -------------- | ------------------------ | ---------------------------- | ------------------------------------------- |
| **Colony Architecture**   | `#0B132B`      | Mono / Blueprint styling | Isometric node grids         | Core Framework, System Charter files        |
| **Round Table of Chiefs** | `#1C1C1C`      | Clean Sans-Serif         | Concentric circular graphs   | C-Suite, Organizational files               |
| **C-Suite Personas**      | `#222831`      | Serif Bold               | Stylized profile silhouettes | User Personas, Role Definition files        |
| **Desktop Commander**     | `#0D0D0D`      | Dark terminal neon green | Command-prompt layout lines  | Local integrations, CLI tools, Worker files |

## Mapping to Theme/Vibe

| Cover Style               | Theme/Vibe to use |
| ------------------------- | ----------------- |
| **Colony Architecture**   | `blueprint`       |
| **Round Table of Chiefs** | `corporate`       |
| **C-Suite Personas**      | `minimal`         |
| **Desktop Commander**     | `neon`            |

## Hard constraints (all styles)

- Frame: **1920 × 960**, named `Cover`
- Position: `x: -2000, y: -2000` (separate workspace region)
- All text/graphics/logos: Horizontal **Left & Right**, Vertical **Top & Bottom**