# ox_inventory

A complete inventory system for FiveM, implementing items, weapons, shops, and more without any strict framework dependency.

![bfb9a2fdd099b72ecad87c3c08948dac](https://github.com/user-attachments/assets/017a8263-1578-4c43-8fff-4ff6d4d7368a)
![d952e55d8f4b99062e4f9b1f9dc0e2a2](https://github.com/user-attachments/assets/efa0015f-e22a-44d3-9297-86f0a4a60bf5)
![46d59d8df6c14399cdfef772e5278af4](https://github.com/user-attachments/assets/ae95e12c-c0f2-4272-a65c-2c00c818d0a1)
![10f146d04f4ae01bcaebd337969ad12e](https://github.com/user-attachments/assets/55753a5e-1c0f-428f-ba3d-9bb3c5c0009a)
![d1e1f26c944b1cfe9365c5f54b3f5267](https://github.com/user-attachments/assets/1e865b9f-f593-45b5-a83d-6da67167a152)


## 📚 Documentation

https://overextended.dev/ox_inventory

## 💾 Download

https://github.com/overextended/ox_inventory/releases/latest/download/ox_inventory.zip

## Supported frameworks

We do not guarantee compatibility or support for third-party resources.

- [ox_core](https://github.com/overextended/ox_core)
- [esx](https://github.com/esx-framework/esx_core)
- [qbox](https://github.com/Qbox-project/qbx_core)
- [nd_core](https://github.com/ND-Framework/ND_Core)

## ✨ Features

- Server-side security ensures interactions with items, shops, and stashes are all validated.
- Logging for important events, such as purchases, item movement, and item creation or removal.
- Supports player-owned vehicles, licenses, and group systems implemented by frameworks.
- Fully synchronised, allowing multiple players to [access the same inventory](https://user-images.githubusercontent.com/65407488/230926091-c0033732-d293-48c9-9d62-6f6ae0a8a488.mp4).

### Items

- Inventory items are stored per-slot, with customisable metadata to support item uniqueness.
- Overrides default weapon-system with weapons as items.
- Weapon attachments and ammo system, including special ammo types.
- Durability, allowing items to be depleted or removed overtime.
- Internal item system provides secure and easy handling for item use effects.
- Compatibility with 3rd party framework item registration.

### Shops

- Restricted access based on groups and licenses.
- Support different currency for items (black money, poker chips, etc).

### Stashes

- Personal stashes, linking a stash with a specific identifier or creating per-player instances.
- Restricted access based on groups.
- Registration of new stashes from any resource.
- Containers allow access to stashes when using an item, like a paperbag or backpack.
- Access gloveboxes and trunks for any vehicle.
- Random item generation inside dumpsters and unowned vehicles.

## Custom Changes (MFL)

### UI Refinements
- **Shop Pricing**: Prices in shops are now displayed at the top-left of each slot with a smaller font size (10px) to prevent overlap with item labels.
- **Alignment**: Price labels are perfectly aligned with weight/count labels for a cleaner UI.

### New Items
- **Wallet (Cartera)**: A specialized 5-slot container designed exclusively for storing money, black money, bank cards, and identification documents.

## Copyright

Copyright © 2024 Overextended <https://github.com/overextended>

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.
