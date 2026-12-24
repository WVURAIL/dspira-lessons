---
layout: page
title: Amplifier
permalink: /hardware/
meta_description: "Make or change the DSPIRA amplifier. Compare amplifier options, follow the construction lesson, and download the schematic and fabrication files."
lead: For people who make or change their own amplifier. Find the parts guide, the schematic and the design files.
---

Every horn telescope needs a low-noise amplifier. It boosts the weak signal from the horn before the receiver. You can buy one or make ours.

Building the whole telescope? Start with [Build a telescope]({{ '/start/' | relative_url }}). To buy an amplifier, compare the [amplifier options]({{ '/LNA' | relative_url }}).

## Choose an amplifier

Build the DSPIRA amplifier or buy a ready-made one. Decide before you order parts.

- [Build the DSPIRA amplifier]({{ '/DetailedLNAInstructions' | relative_url }}).
- [Parts ordering guide (view PDF)]({{ '/assets/hardware/assembly/parts-guide-v4.pdf' | relative_url }}).
- [Ask about a starter kit]({{ '/kits/' | relative_url }}).

## Maintain or fabricate a board

Match the schematic and fabrication files to your board revision before making changes.
The download includes a readable schematic, editable Altium sources, and fabrication files.
Use `fabrication/v3/` for the existing version 3 board.

[Version 3 schematic (view PDF)]({{ '/assets/hardware/design/amplifier-v3.pdf' | relative_url }})

[Download hardware design files (ZIP)](https://github.com/WVURAIL/os_radio_astro_hw/archive/refs/heads/new-site.zip){: .btn .btn-wvu-blue}

The [LightWork memos]({{ site.lab_url }}/lightwork/) report on amplifiers that others built and measured.

<details class="mb-4" markdown="1">
<summary>Earlier amplifier design notes</summary>

These institute documents explain earlier choices. Component values, bias settings, and prices may differ from your board.

- [Amplifier assembly notes (view PDF)]({{ '/assets/hardware/assembly/reference/assembly-notes.pdf' | relative_url }})
- [June 2018 assembly guide (view PDF)]({{ '/assets/hardware/assembly/reference/assembly-guide-2018-06-22.pdf' | relative_url }})
- [2017 Design and measurements (view PDF)]({{ '/assets/hardware/docs/amplifier-design-2017.pdf' | relative_url }})

Use the current construction lesson for classroom assembly.
</details>

## Propose a change

Submit board changes to [os_radio_astro_hw](https://github.com/WVURAIL/os_radio_astro_hw/tree/new-site).
Include the board revision, editable sources, fabrication outputs, and measurements.
Use the [contribution guide]({{ '/newpost/' | relative_url }}) for classroom instructions.

[Parts and repositories]({{ '/repository-map/' | relative_url }}) explains previous names.
[Telescope software]({{ '/software/' | relative_url }}) covers telescope applications.
