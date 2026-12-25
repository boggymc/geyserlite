# build/patches/

Numbered `.patch` files applied to the upstream Geyser source tree by
`apply-overlay.sh` after `overlay/` is copied in.

## Conventions

- Files named `NNNN-short-description.patch` — applied in lexicographic order.
- Each patch should be **as small as possible** — touch fewer files, fewer lines.
- Each patch should be **rebase-safe** — `git apply --3way` should succeed even
  if context lines move slightly. Avoid relying on exact line numbers.
- Prefer adding new files via `overlay/` over modifying existing files via patches.
- Patch bytes must survive checkout unchanged. `.gitattributes` disables text
  conversion for this directory; `task test:patches` guards the invariant with
  a Windows-style checkout.

## Current patches

- `0002-bedrock-packet-trace-debug.patch` — installs the optional Bedrock packet
  and raw UDP trace handlers and dumps the packet trace on disconnect.
- `0003-suppress-empty-move-entity-delta.patch` — skips no-op movement packets
  while preserving on-ground state transitions.
- `0004-verified-ingress-subprocess.patch` — starts the authenticated subprocess
  ingress before Geyser accepts Bedrock sessions.
- `0005-awt-free-player-skin-png-decoding.patch` — decodes player skin PNGs with
  pure-Java `pngj` instead of AWT `ImageIO` (AWT cannot load in the static musl
  native image).
- `0006-awt-free-skinprovider-empty-image.patch` — removes the last AWT usage
  from `SkinProvider`'s class initializer (`EMPTY_SKIN_IMAGE`, added upstream
  in Geyser 860fc7102e). A static `BufferedImage` at class-init crashed the
  native image at startup (`Can't load library: awt`), which broke every
  GeyserLite release since v0.5.12. The empty-skin RGBA bytes were already
  generated into `EMPTY_SKIN`, so the extra `BufferedImage` was pure overhead;
  `downloadImage` now returns `null` for disallowed texture domains and
  `requestImage` raises instead of returning the AWT fallback.
- `0007-ground-converted-player-placement.patch` — grounds a converted player's
  placement (initial spawn, server switch, respawn) onto the world's surface
  instead of accepting an airborne one, and keeps a sustained
  suspended-and-motionless Bedrock position off the wire. Upstream has no
  equivalent: a Bedrock client with no terrain under it (chunk still loading, or
  a placement carried over a server hand-over) reports a fixed airborne position
  with no vertical motion, which a Java client cannot produce. Paper's
  `ServerGamePacketListenerImpl` latches `clientIsFloating` and disconnects it
  with `multiplayer.disconnect.flying` after 81 ticks (~4.05 s). Exempt:
  vehicle, no-clip, flying, climbing, spectator/creative, water.
  `WorldManager#hasBlockData` separates "air" from "no chunk yet", so
  `PlacementGrounding` reports SUPPORTED / SURFACE / UNKNOWN / VOID instead of
  treating an unsent column as a void; a sample that cannot be resolved is
  withheld (never forwarded) and the hold is disarmed once with a single falling
  sample, because the placement itself arms the backend's counter. A pending
  placement searches the whole column (`MAX_PLACEMENT_GROUND_SEARCH`, 384); a
  settled session keeps the 32-block window. Reference implementation and lab
  A/B (Paper 26.3, `allow-flight=false`): kanban `t_1e9c9090` and `t_220c857c`;
  the 20 Hz Paper-latch harness is
  `core/src/test/.../BedrockMovePlayerSuspendedPlacementTest` (overlay).

- `0009-player-thread-termination.patch` — a Bedrock player thread
  (`GeyserServerInitializer`'s `DefaultEventLoopGroup`) that dies from a fatal error
  (e.g. `OutOfMemoryError` while zlib-compressing a downstream burst) is terminated for
  good by Netty: `Unexpected exception from an event executor` is logged once and every
  later `schedule`/`execute` on it is rejected. Before this patch the group was created
  once, so every session after the death was bound to a dead executor,
  `GeyserSession.connectDownstream` threw `RejectedExecutionException` when scheduling the
  tick, `authenticate()` swallowed it, and the client waited on "generating world" until
  its own timeout while its XUID stayed reserved — a total, silent NetherNet outage for
  the life of the process. The patch (a) replaces a player thread group whose threads have
  terminated instead of handing it to new sessions, logging and counting the loss, and
  (b) disconnects a session with an explicit reason when its tick still cannot be
  scheduled, instead of leaving it hanging. Reference: kanban `t_5cc9131c` /
  `t_ec15de25`, 2026-11-01 NetherNet outage.
- `0010-index-block-items.patch` looks up the bedrock block for a block item by name
  instead of scanning the whole palette for every item, which was a big chunk of startup.
- `0011-arrival-time.patch` passes on how long a login already waited.
- `0012-floodgate-key-before-bind.patch` loads the Floodgate key before the port opens, so
  nobody who joins right at startup gets kicked for it.
- `0014-predicted-vehicle-position.patch` stops horses and boats from jumping when the rider stops
  steering, also with a slow server, and sends its pitch instead of its x position.
- `0015-awt-free-custom-skulls.patch` lets the native build start with custom skulls in the config.
- `0016-reject-empty-moves.patch` turns down a move out of an empty slot, so no ghost item stays behind.
- `0017-take-over-lost-sessions.patch` lets a player with a signed login back in right away after a lost connection. Every login waits for the encryption handshake first.
- `0018-count-every-press.patch` lets quick clicks on the same block through. Only the repeats of a held button still get limited.
- `0019-whole-language-files.patch` downloads languages into a temp file first, so nobody reads half of one while joining.
- `0020-keep-held-slot-on-drop.patch` keeps the held slot when a player drops something. Drops don't say which slot is held, so it always went back to the first one.
- `0021-language-loading.patch` lets several players load languages at once and gives up on a download that hangs for 10 seconds.

## Generating new patches

When you find you need a real source modification:

```sh
./build/apply-overlay.sh                    # set up the work tree
cd build/.work/Geyser
# ...edit Geyser source files...
git diff > ../../patches/NNNN-description.patch
```

Then re-run `apply-overlay.sh` from a clean state to verify the patch applies.

## When upstream conflicts

CI runs `apply-overlay.sh` on every Renovate-bumped Geyser SHA. If a patch
fails to apply with `--3way`, the PR fails with which patch + which file
conflicted. Resolution:

```sh
echo <new-sha> > build/geyser.version
./build/apply-overlay.sh                   # see the conflict locally
cd build/.work/Geyser
git status                                  # rejected hunks shown as .rej
# fix manually, then regenerate:
git diff > ../../patches/NNNN-description.patch
```
