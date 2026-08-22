# Toolshed

A FUSE companion mod for Railroader that adds operational detail the base game
doesn't model: working service facilities, alternative locomotive fuels, filtered
interchanges, period couplers, and hand-operated turntables.

Toolshed requires [FUSE](https://github.com/F-U-S-E-E/FuseDevelopmentGroup) and
loads after it.

## Features

| Feature | What it adds |
| --- | --- |
| **Service Facilities** | Working coal towers, water columns, diesel and bunker-C stands, and wood sheds that actually load fuel, with animation and particle effects |
| **Oil & Wood Firing** | Oil- and wood-fired steam locomotives, with their own consumption model and fuel alerters |
| **Selective Interchanges** | Interchanges that accept only the car types you specify, instead of everything |
| **Link & Pin Couplers** | Period link-and-pin coupler visuals with configurable slack and spacing |
| **Hand Turntables** | Manually operated turntables |

## Install

1. Install Unity Mod Manager for Railroader.
2. Install FUSE.
3. Place the `Toolshed` folder in `Railroader/Mods`.
4. Start the game.

Toolshed ships its own asset packs (`SCAssetPacks`), which FUSE mounts
automatically — there is nothing extra to install for the models.

## Performance

Toolshed performs scene discovery only while a configured facility or
interchange is waiting to bind. Definitions share a lazy scene index, retries
back off when no progress is possible, and a scene change resets the retry
window immediately. Coupler and storage visuals are change-driven so unchanged
renderer and transform state is not rewritten every frame.

## Documentation

Full documentation is in **[docs/](docs/README.md)**.

- [Getting Started](docs/GETTING_STARTED.md) — install and verify
- [Service Facilities](docs/SERVICE_FACILITIES.md) — building working fuel and water stops
- [Selective Interchanges](docs/SELECTIVE_INTERCHANGES.md) — filtering interchange traffic
- [Oil & Wood Firing](docs/OIL_WOOD_FIRING.md) — alternative steam fuels
- [Link & Pin Couplers](docs/LINK_AND_PIN.md) — period couplers and slack settings

Authoring references:

- [`Examples/service-facility-setup-guide.md`](Examples/service-facility-setup-guide.md) — the full setup flow
- [`Examples/service-loader-component-blueprint.md`](Examples/service-loader-component-blueprint.md) — every editor setting in component order, with recommended values per fuel type

## Requirements

- Railroader `2025.1.x`
- Unity Mod Manager
- FUSE

## License

Copyright (C) 2026 Hunter Rogers and contributors.

TheToolShed is free software: you can redistribute it and/or modify it under
the terms of the GNU Affero General Public License as published by the Free
Software Foundation, either version 3 of the License, or (at your option) any
later version.

TheToolShed is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

The full license text is in [`LICENSE`](LICENSE). The AGPL covers this project's
original source; Railroader, Unity, Unity Mod Manager, and third-party assets or
dependencies remain under their respective terms.
