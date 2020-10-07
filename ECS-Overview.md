This page assumes you already know enough of the architecture to know what I'm talking about,
that means you know what are Systems, Components and Resources.<br>
If you don't, then please read [this](architecture-overview)

## Systems
* [Background](#background-system)
* [Grid](#grid-system)
* [Interaction](#interaction-system)
* [Light](#light-system)
* [Network](#network-system)
* [Pin](#pin-system)
* [Player](#player-system)
* [Text](#text-system)
* [Visibility](#visibility-system)
* [Visibility Aware](#visibility-aware-system)
* [Wall](#wall-system)

Legend:
* :floppy_disk: Saved
* :mailbox: Syncronized

Common components:
* position :floppy_disk: :mailbox:
* transform :floppy_disk: :mailbox:
* name :floppy_disk: :mailbox:
* note :floppy_disk: :mailbox:

### Background System
Manages background images, their display and their visibility (meaning what pixels have been by players).

Components: background_image :floppy_disk: :mailbox:

### Grid System
Manages grid drawing

Resources: grid :floppy_disk: :mailbox:

### Interaction System
Manages collision between components (more or less) and queries about them (what did I touch?).

Components: interaction

### Light System
Renders lights, using visibility polygons

Components: light :floppy_disk: :mailbox: <br>
Resources: light_settings :floppy_disk: :mailbox:, local_light_settings :floppy_disk:

### Network System
Actually there are two, one for serialization (HostNetworkSystem) and the other for deserialization (ClientNetworkSystem).<br>
They manage synchronization of the entities and components that request it.

### Pin System
Manages pin creation and rendering

Components: pin :floppy_disk: :mailbox:

### Player System
Manages and notifies pins and backgrounds about player visibility.

Components: player :floppy_disk: :mailbox:, player_visible

### Text System
Manages the text layer, a common place for all of the text rendering.

### Visibility System
Updates visibility polygon of all of the entities that have a visibility component.

Components: visibility, visibility_blocker

### Visibility Aware System
Uses the visibility polygon to notify every entity with a visibility_aware component about who is able to see it.

Components: visibility_aware

### Wall System
Manages the creation and rendering of walls.

Components: wall :floppy_disk: :mailbox: