# Ultima III: Vice & Virtue v1.1

**By RetchERezzed**

An unofficial NES ROM hack of Ultima III: Exodus that expands player freedom and consequences while retaining the original adventure and its challenge.

![Native v1.0 gameplay preview](Ultima_III_Vice_and_Virtue_v1.0_15s.gif)

[Download the v1.1 BPS patch ZIP](Ultima_III_Vice_and_Virtue_v1.1.zip)

## Features

- Persistent civilian mortality, local crime history and legal consequences.
- Townspeople recognize local goodwill, distrust and wanted status through existing dialogue.
- Optional aid, relief and protection deeds, with local restitution and pardon.
- An independent campsite offering essential services and quest instruction fallback.
- Complete the original quest on lawful or criminal paths, with conditional historical epilogues.
- Full standalone Fixes improvements, including scrolling repairs, reduced sprite flicker, dungeon map sprite restoration and faster menu navigation.

## v1.1 update

Rebuilt for the clean USA dump with the NES 2.0 header (CRC32 DBD44D33). The patched ROM is byte-for-byte identical to v1.0, verified by two independent BPS application checks. No gameplay changes. This release does not accept the older AF09AF09 header or other header variants.

## Installation

Apply the BPS patch included in the ZIP to your own clean, headered USA NES ROM. The ZIP includes the full readme.txt.

| Check | CRC32 |
|---|---|
| Clean headered ROM | DBD44D33 |
| Headerless PRG (identification only) | A4062017 |
| Patched ROM | CEAD862D |

## Compatibility

Requires an emulator supporting MMC3 (mapper 4), 512 KB PRG, 8 KB CHR RAM, four-screen nametable memory and battery SRAM. Extended/unlimited sprites are recommended to reduce hardware-limit sprite dropout. Physical NES cartridges are unverified. Walking and progressive window reveals may be slower due to the revised rendering preparation. Start a fresh game, back up saves and do not stack with other patches. Do not reuse earlier emulator save states.

This is an unofficial fan patch. No ROM, BIOS or emulator is included.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
