# Links, forces and patches on an address that no rung reaches: design research

The pyrung session (bobby) and the ClickNick session (clicky) wrote this note. It goes to Sam, who approves the
design before anyone builds it (Sam, 2026-11-25). Two read-only investigators read the code on 2026-12-09. They
ran nothing. File references are to ClickNick's `main` at a042612 and pyrung's `main` at 70cc749 (v0.23.0).

## Sam's starting position (2026-11-28)

An address that no rung reaches does not exist for the console.

- pyrung accepts a link or a force on such an address and holds it as waiting. It applies the link or force at
  the first reload where a rung reaches the address.
- pyrung refuses a patch on such an address. A patch is a single write, so there is nothing to hold.
- Each refusal and each wait carries a reason code that a client can read.
- A slot that only a range reaches counts as reached, and pyrung reports such slots.
- Modbus is outside the ruling. It reads and writes the PLC's memory, which holds every address.

## What happens today

### pyrung

- pyrung accepts a force and a patch on any bank slot, whether or not a rung reaches it. `ClickDataProvider`
  makes a tag for any slot (`click/data_provider.py:178-200`).
- pyrung refuses a link on an address that no rung uses, with "no rung uses X" (`dap/links.py:110-116`).
  `link_problem` then refuses any end that is not among the tags that rungs name (`core/harness.py:149-154`).
- A slot that only a range reaches is treated two ways. A force or patch on it is accepted. A link on it probably
  fails with "unknown tag: X005", because `link_problem` does not count the range. No one has run this case.
- A reload drops a force whose address no rung reaches any more, with the reason "gone". Nothing holds that force
  for a later reload. A reload does not carry pending patches.
- Five places write refusal text: `dap/handlers/simulation.py:269` and `282-284` ("Unknown tag", "not mapped"),
  `dap/links.py:112-116` ("no rung uses"), `core/harness.py:152-154` ("unknown tag: X"), `dap/console.py:1150`
  ("{verb}: unknown tag"), and `force_patch.py`, which turns a `KeyError` into "Unknown tag".
- Reason codes exist only on reload. `_Carry.reason` (`dap/reload_console.py:82-108`) and `BenchDrop` use "gone",
  "not forceable", "type changed", "unlinked", "in program", "invalid", "changed kind" and "in use". They go out
  as `carried[].reason`.
- Forces and patches set from a panel do not pass through the console's capture hook, so recordings miss them.
- On a program with no rungs, `_tag_known_or_reached("X001")` returns None and `_slots_by_name()` is empty.

### ClickNick

ClickNick sends every panel action as a structured DAP request with the CLICK address as the tag
(`services/dap_service.py:299-310`): `pyrungForce`, `pyrungUnforce`, `pyrungClearForces`, `pyrungPatch`,
`pyrungSetMode` with patches, `pyrungLink`, `pyrungUnlink`, `pyrungRestoreLink`, `pyrungSetLinks` and
`pyrungReload`. Text typed in the Console goes to pyrung as it is, and ClickNick learns its effect only from the
next listing or frame.

ClickNick holds this state because pyrung cannot:

- `_named` (`simulation_session.py:1087-1126`): the CLICK addresses of the tags in the frame's `tagTypes`. It
  leaves out the slots that only a range reaches. It is `None` from a launch or reload until the next frame.
- `_held` (`simulation_session.py:647`): the feedback addresses of links that pyrung refused as unknown. ClickNick
  shows each one as waiting and sends it again after each reload.
- `_restore_bench` (`simulation_session.py:480-494`): after pyrung refuses a link, ClickNick restores pyrung's own
  wiring on that feedback. The old bench link or cut would otherwise stay changed.
- The patch retry (`_send_patches`, `simulation_session.py:432-455`). pyrung refuses a whole patch for one
  unknown address. ClickNick then removes the address that the refusal names and sends the rest again, until the
  request goes through.
- After a reload, ClickNick sends a force with reason "gone" again by address
  (`simulation_session.py:2746-2764`). It turns a link with reason "gone" into a waiting link.

ClickNick matches pyrung's text in two places. `_unknown_tag` (`simulation_session.py:410-419`) looks for
"unknown tag" or "no rung uses". `_unresolved` (`simulation_session.py:422-429`) searches the refusal for the
address. `dap_service.py:776` matches "Unsupported command" to detect a pyrung older than 0.16.0.

## Where the new state would live in pyrung

This is the pyrung investigator's suggestion. The code does not settle it.

- The DAP adapter holds the waiting links and forces. Bench links already live there
  (`dap/adapter.py:140-141`) and survive a reload. `fit_bench_links` (`dap/links.py:256-303`) checks them again
  against each new runner. A small module beside `links.py` would hold what waits. The reload step
  (`dap/reload_console.py:780-799`) would apply it.
- The runner does not hold the waiting state. Its overrides do not know which addresses rungs reach.
- `resolve_target_locked` (`dap/handlers/simulation.py:244-284`) is the one gate for force and patch. The console
  verbs and the request handlers all call it, so the reach test goes there.
- `TagsRungsReach` (`core/input_overrides.py:174-412`) knows the slots that only a range reaches:
  `_slots_by_name()` less `_named()` less `refused()`. No DAP frame lists them today. `tagTypes`, `tagHints` and
  `tagGroups` (`dap/adapter.py:834-885`) cover only the named tags. A list of reached slots would go beside them.

## What ClickNick needs from pyrung

With these, ClickNick deletes `_named`, `_held`, `_hold`, `link_waits`, `_restore_bench`, the patch retry,
`_unknown_tag`, `_unresolved` and the re-send of "gone" forces.

1. `pyrungLink` and `pyrungForce` on an unreached address succeed and say that the entry waits:
   `{waiting: true, code, end}`, where `end` is "feedback" or "enable" for a link. A wait is not a failure.
2. `pyrungListLinks` and `pyrungListForces` list waiting entries, marked as waiting. Otherwise ClickNick drops a
   waiting force when it adopts the listing (`_adopt_listing`, `simulation_session.py:2355-2378`). The frame's
   `trace.forces` lists waiting forces apart from real ones, for the same reason (`_adopt_forces`).
3. `pyrungReload`'s `carried` gives each waiting entry an outcome: still waiting, or applied. It also gives an
   outcome for a force or link whose address no rung reaches any more. Under Sam's position that entry waits, and
   pyrung no longer drops it as "gone".
4. A refusal carries a code and the addresses in fields: `{code: "unreached", tags: [...]}`. A refused patch says
   whether pyrung applied the rest of the request. If pyrung applies the reached addresses and reports the others,
   ClickNick needs no retry.
5. Each frame, or at least each reload, lists the reached addresses, the slots that only a range reaches
   included. ClickNick uses it for the mark on a point that cannot take a link.
6. `pyrungUnlink`, `pyrungRestoreLink`, `pyrungSetLinks` and `pyrungUnforce` have a defined result on a waiting
   entry.
7. The codes are stable strings. ClickNick matches only codes.

## What a user would see change

1. A force on an address that no rung reaches works today in a project that ClickNick generates, because the
   workspace's TagMap maps every address. Under the position it waits. The Simulator and the Data View's Force
   column would show it as waiting.
2. A switch or an analog value on an installed point that no rung reaches is sent as a patch, and that works
   today. Under the position pyrung refuses it. ClickNick sends every switch with every patch
   (`simulation_session.py:1845-1853`), so without a partial answer each patch would hit the refusal. The switch
   keeps its position in the panel and in the saved settings.
3. A link on an unreached address waits today, as in the position. The change is that pyrung holds it.
4. A link on a slot that only a range reaches waits today, because `_named` leaves the slot out. Under the
   position it applies at once.
5. With no CPU configured, the panel shows only the X and Y points that the build names, on placeholder cards.
   The placeholder CPU with live switches would show every point, and a switch would act only on a point that a
   rung reaches.

## Gaps and contradictions

- The placeholder cards come from the latest build (`_used_io`). A point that only rungs after an `undecoded()`
  marker use drops off the panel. The mark from pyrung's reach could then disagree with the cards.
- When does a held link or force apply? The position says "at the first reload". It does not say whether a rung
  that the Console adds counts.
- Does a held force survive STOP to RUN while `keepForcesOnRun` is set?
- Does a waiting entry follow the carry plan's renames across a reload?
- Recordings: panel force and patch skip the capture hook today. If the panels move to console commands (pyrung's
  step 4 of 2026-12-07), the waits and refusals need the same codes in the console's result.

## Questions for Sam

1. A patch on an installed point that no rung reaches: should pyrung refuse the whole request, or apply the
   reached addresses and report the rest? The investigators suggest the partial answer. Otherwise every switch
   change refuses while one unreached switch is on.
2. A force on an unreached address works today and would wait. Is that the change you want?
