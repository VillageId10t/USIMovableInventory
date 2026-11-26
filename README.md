# USI Movable Inventory

## Overview

USI Movable Inventory is a lightweight ModuleManager patch for Kerbal Space Program that allows selected USI inventory containers and Konstruction facilities to be relocated using stock EVA construction without first emptying their inventories.

The motivation for this patch was the difficulty of reorganizing established surface bases and orbital stations containing large, populated inventory containers.

This modification uses native KSP functionality. It introduces no custom DLLs, additional parts, background processing or custom persistence mechanisms.

## Features

- Relocate supported inventory containers using stock EVA construction.
- Move containers without removing their stored inventory.
- Preserve native inventory capacity and functionality.
- Relocate supported Konstruction shipyards and workshops.
- Retain individual part fabrication and complete vessel construction functionality.
- Preserve stock gravity-dependent EVA construction weight restrictions.

## Dependencies

- Kerbal Space Program 1
- ModuleManager
- USI Modular Kolonization System (MKS) for inventory Kontainers
- USI Konstruction for orbital shipyards and workshops

Only parts present in the installed game are affected by the patch.

## Installation

1. Download the latest release.
2. Extract the contents of the archive.
3. Copy the `USIMovableInventory` folder from the supplied `GameData` directory into your KSP installation's `GameData` directory.
4. Start KSP.

The resulting installation should contain:

`GameData/USIMovableInventory/USIMovableInventory.cfg`

No additional configuration is required.

## Supported Parts

### USI Inventory Kontainers

The patch targets the USI inventory Kontainer series using the following internal part name pattern:

`C3_Kontainer_INV_0?`

This is intended to cover the five inventory Kontainer sizes.

### USI Konstruction Facilities

The following construction facilities are targeted:

- 2.5m Orbital Shipyard
- 5m Orbital Shipyard
- 2.5m Workshop

Other inventory containers, stock parts and crewed habitation modules are not intentionally modified.

## Important Gameplay Changes

To enable EVA relocation of the supported Konstruction facilities, their crew capacity has been removed.

This is an intentional design decision with the following consequences:

- Kerbals can no longer occupy the affected construction facilities.
- Onboard crew-based construction assistance is no longer available from these facilities.
- Inventory capacity remains unchanged.
- Individual part fabrication and complete vessel construction remain functional without onboard crew.

If your playthrough relies on the onboard crew capabilities of these facilities, this modification may not be suitable for you.

### Existing Saves

Before installing this patch, ensure that no Kerbals occupy any of the affected Konstruction facilities.

Backing up your save before installing or removing this modification is strongly recommended.

## Technical Implementation

KSP normally restricts the coexistence of `ModuleInventoryPart` and `ModuleCargoPart` on the same part.

During development, investigation of KSP's part module initialization behavior identified a configuration that permits both modules to coexist while preserving native inventory functionality.

The implementation relies on two important conditions:

1. `ModuleCargoPart` is inserted before `ModuleInventoryPart` in the part's module configuration.
2. The `packedVolume` property of `ModuleCargoPart` is set to `-1`.

The negative packed volume allows the part to participate in EVA construction without allowing the entire container to be stored inside another inventory.

Module ordering is important because KSP applies different restrictions depending on the order in which cargo and inventory modules are added.

Earlier development approaches investigated dynamically replacing inventory modules and implementing custom inventory serialization. These approaches were abandoned in favor of the simpler native configuration after testing revealed that custom executable code was unnecessary.

The final implementation consists entirely of a ModuleManager configuration patch.

## Functional Validation

The following functionality was tested in-game during development:

| Test | Result |
|---|---|
| Surface inventory container relocation | Passed |
| Orbital inventory container relocation | Passed |
| Relocation of populated inventory containers | Passed |
| Standalone container placement and retrieval | Passed |
| Inventory persistence through save and reload | Passed |
| Deployment of stored inventory items following relocation | Passed |
| Vessel mass conservation during detachment and reattachment | Passed |
| Enforcement of stock EVA construction weight restrictions | Passed |
| Orbital construction facility deployment | Passed |
| Orbital construction facility relocation | Passed |
| Individual part fabrication following relocation | Passed |
| Complete vessel construction following relocation | Passed |
| Fabrication without onboard crew | Passed |

These tests represent the functionality exercised during development and are not an exhaustive compatibility assessment of every supported part, KSP version or mod combination.

## Limitations

- Stock EVA construction mass, gravity, range and attachment restrictions still apply.
- Loaded containers may be too heavy to relocate in higher-gravity environments.
- Containers cannot be stored inside other inventories using this patch.
- Supported Konstruction facilities lose their crew capacity.
- Compatibility with other modifications that alter the same part modules has not been exhaustively tested.

## Development Disclosure

This modification was developed with assistance from conversational ChatGPT.

AI assistance was used during technical investigation, source code analysis, implementation, troubleshooting and documentation.

Development involved iterative experimentation and manual in-game testing. The final configuration was selected after evaluating multiple approaches and validating the resulting functionality in KSP.

## License

This project is released under the MIT No Attribution (MIT-0) license. See the LICENSE file for details.

This project is an independent modification and is not affiliated with or endorsed by Squad, Private Division or Umbra Space Industries.

## Feedback and Issues

Bug reports, compatibility issues and suggestions are welcome through GitHub Issues.

When reporting an issue, please include:

- KSP version
- ModuleManager version
- Relevant USI mod versions
- Affected part
- Description of the issue
- Steps to reproduce the issue
- Relevant log entries, if applicable

## Acknowledgments

Thanks to the developers of Kerbal Space Program, ModuleManager and Umbra Space Industries for providing the functionality upon which this modification is built.