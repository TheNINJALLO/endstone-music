# BDS 1.26.71.1 music adapter

The target is Linux x86-64, Endstone 0.11.19, BDS package 1.26.71.1 (runtime `26.71`), protocol 2259. The wheel is platform-independent. The runtime gate accepts this version family and protocol only; it does not claim support for 26.61 or 26.70.

## Native boundary and hooks

The adapter delegates BDS object access to Endstone's existing native runtime. It calls the public `Player.play_sound(Location, sound, volume, pitch)` and `Player.stop_sound(sound)` bindings. It does not create a second private C++ ABI, reinterpret a BDS object, or patch an executable address.

`PlayerInteractEvent` intercepts custom disc insertion/ejection before vanilla handling. `BlockBreakEvent` returns an inserted disc before a managed block can break, cancelling the break when the inventory is full or persistence fails. Both hooks respect an event already cancelled by another plugin. `PlayerJoinEvent` delays personal join audio until login has settled; `PlayerQuitEvent` invalidates pending callbacks and voices.

`PacketSendEvent` hooks packet 86 (`PlaySoundPacket`). Endstone's public play-sound binding does not expose the new playback-position and listener-range fields. The adapter matches an outstanding plugin play request by player UUID, sound ID, volume, and pitch, with a two-second expiry. It validates the entire wire payload before changing the bypass-range flag and optional playback-position float. It preserves coordinates, pitch, volume, loop count, server sound handle, start delay and entity attachment. Packets for other sound events or players pass through unchanged. Unknown layouts pass through unchanged and increment the status diagnostic counter.

All gameplay, inventory, block access, and playback selection run on the server thread. The packet hook only validates/rewrites bytes and accesses the request table under a lock. Audio conversion and filesystem pack generation run in a separate worker.

Follow Player selects the generated stereo sound event with is3D=false and retains listeners after admission. The radius only controls initial admission. Movement does not resend or attenuate the sound; album track transitions use the current timeline. Source chunk unavailability stops new admissions while existing pushed playback continues. Dimension transitions may reissue the non-positional event at its current offset. Explicit eject/stop and playlist completion still remove the voice. Positional mode remains available through follow_player=false and uses the mono event with its baked attenuation radius.

## Protocol contract

Protocol 2259 carries a name, three compressed block coordinates, volume and pitch floats, a compressed loop count, the bypass flag and four optional fields. Each optional value has its own presence byte. The values are the server handle (uint64), playback position (float), start delay (float) and attached entity ID (unsigned varint). The adapter preserves the original delay and attachment bytes during a seek.

The [Endstone player API](https://github.com/EndstoneMC/endstone/blob/25983c3ab0504aff5f6eaa0b08b3b50693db3c28/src/endstone/core/player.cpp) and [packet send event](https://github.com/EndstoneMC/endstone/blob/25983c3ab0504aff5f6eaa0b08b3b50693db3c28/include/endstone/event/server/packet_send_event.h) provide the native boundary. The 26.70 reference packet remains a regression fixture for protocol 2259.

## Server file verification

Run `python tools/inspect_bds.py --download --platform both` to compare the archives and executables with [the 26.71 profile](../compatibility/bds-1.26.71.1.json). Server binaries are excluded from the release. Follow the [acceptance checklist](ACCEPTANCE.md) for client playback and seeking.
