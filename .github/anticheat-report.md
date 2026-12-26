# Windfall Anti-Cheat Monitor Report

**Generated:** 2026-12-26 03:44:31 UTC

---

## Windfall Current Checks

**Total: 60 checks**

### Combat
- `windfall.combat.hitboxes` — Hitboxes A
- `windfall.combat.macro` — Macro A
- `windfall.combat.killaura` — Kill Aura A
- `windfall.combat.aim` — Aim A
- `windfall.combat.fastheal` — Fast Heal A
- `windfall.combat.swordblock` — Sword Block A
- `windfall.combat.backtrack` — Backtrack A
- `windfall.combat.multiinteract` — Multi Interact A
- `windfall.combat.selfinteract` — Self Interact A
- `windfall.combat.criticals` — Criticals A
- `windfall.combat.interactcursor` — Interact Cursor
- `windfall.combat.crystal` — Crystal A
- `windfall.combat.reach` — Reach A
- `windfall.combat.autoclicker` — Autoclicker A

### Movement
- `windfall.movement.fastbreak` — Fast Break A
- `windfall.movement.farbreak` — Far Break A
- `windfall.movement.step` — Step A
- `windfall.movement.noslow` — NoSlow A
- `windfall.movement.scaffoldsupport` — Scaffold Support
- `windfall.movement.gravity` — Gravity
- `windfall.movement.illegalmove` — Illegal Move
- `windfall.movement.positionbreak` — Position Break
- `windfall.movement.speed` — Speed A
- `windfall.movement.noswing` — No Swing A
- `windfall.movement.fly` — Fly A
- `windfall.movement.airliquidplace` — Air Liquid Place
- `windfall.movement.velocity` — Velocity A
- `windfall.movement.motion` — Motion A
- `windfall.movement.sprint` — Sprint B
- `windfall.movement.rotationplace` — Rotation Place
- `windfall.movement.multibreak` — Multi Break
- `windfall.movement.rotationbreak` — Rotation Break A
- `windfall.movement.timer` — Timer A
- `windfall.movement.nofall` — NoFall A
- `windfall.movement.positionplace` — Position Place
- `windfall.movement.invalidplace` — Invalid Place A
- `windfall.movement.baritone` — Baritone A
- `windfall.movement.groundspoof` — Ground Spoof A
- `windfall.movement.simulation` — Simulation A
- `windfall.movement.invalidbreak` — Invalid Break A
- `windfall.movement.phase` — Phase A
- `windfall.movement.farplace` — Far Place A
- `windfall.movement.elytra` — Elytra A
- `windfall.movement.airliquidbreak` — Air Liquid Break
- `windfall.movement.scaffold` — Scaffold A
- `windfall.movement.wrongbreak` — Wrong Break
- `windfall.movement.multiplace` — Multi Place
- `windfall.movement.invalidplacecursor` — Invalid Place Cursor

### Packet
- `windfall.packet.brand` — Client Brand A
- `windfall.packet.sprint` — Sprint A
- `windfall.packet.chat` — Chat A
- `windfall.packet.creative` — Creative A
- `windfall.packet.bad` — Bad Packets A
- `windfall.packet.exploit` — Exploit A
- `windfall.packet.cheststealer` — Chest Stealer A
- `windfall.packet.order` — Packet Order A
- `windfall.packet.transaction` — Transaction A
- `windfall.packet.crash` — Crash A
- `windfall.packet.vehicle` — Vehicle A

---

## Competitor Analysis

### Grim

**Missing from Windfall (18 checks):**

- `packet` **SneakSprint** → `windfall.packet.sneak sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/SneakSprint.java`
- `packet` **ItemUseSprint** → `windfall.packet.item use sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/ItemUseSprint.java`
- `packet` **BlindSprint** → `windfall.packet.blind sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/BlindSprint.java`
- `movement` **WaterSprint** → `windfall.movement.water sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/WaterSprint.java`
- `packet` **WallSprint** → `windfall.packet.wall sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/WallSprint.java`
- `packet` **GlidingSprint** → `windfall.packet.gliding sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/GlidingSprint.java`
- `packet` **HungerSprint** → `windfall.packet.hunger sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/HungerSprint.java`
- `combat` **MultiInteractTarget** → `windfall.combat.multi interact target`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/combat/MultiInteractTarget.java`
- `combat` **FastStab** → `windfall.combat.fast stab`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/combat/FastStab.java`
- `movement` **ElytraInput** → `windfall.movement.elytra input`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/ElytraInput.java`
- `movement` **LevitationElytra** → `windfall.movement.levitation elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/LevitationElytra.java`
- `movement` **VehicleElytra** → `windfall.movement.vehicle elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/VehicleElytra.java`
- `movement` **MissingElytra** → `windfall.movement.missing elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/MissingElytra.java`
- `movement` **WaterElytra** → `windfall.movement.water elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/WaterElytra.java`
- `movement` **FlyingElytra** → `windfall.movement.flying elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/FlyingElytra.java`
- `movement` **GroundElytra** → `windfall.movement.ground elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/GroundElytra.java`
- `movement` **ElytraFrequency** → `windfall.movement.elytra frequency`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/ElytraFrequency.java`
- `movement` **InvalidPlaceFace** → `windfall.movement.invalid place face`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/scaffolding/InvalidPlaceFace.java`

**Matched with existing Windfall checks:**

- `ChatB` → `Chat A`
- `ChatD` → `Chat A`
- `ChatC` → `Chat A`
- `ChatA` → `Chat A`
- `NoFall` → `NoFall A`
- `Baritone` → `Baritone A`
- `TickTimer` → `Timer A`
- `Timer` → `Timer A`
- `TimerLimit` → `Timer A`
- `VehicleTimer` → `Timer A`
- `NegativeTimer` → `Timer A`
- `NoSlow` → `NoSlow A`
- `ExploitB` → `Exploit A`
- `ExploitA` → `Exploit A`
- `MultiActionsC` → `Multi Interact A`
- `MultiActionsG` → `Multi Interact A`
- `MultiActionsE` → `Multi Interact A`
- `MultiActionsD` → `Multi Interact A`
- `MultiActionsB` → `Multi Interact A`
- `MultiActionsF` → `Multi Interact A`
- `MultiActionsA` → `Multi Interact A`
- `MultiInteractCursor` → `Interact Cursor`
- `Reach` → `Reach A`
- `InvalidInteractCursor` → `Interact Cursor`
- `SelfInteract` → `Self Interact A`
- `GroundSpoof` → `Ground Spoof A`
- `Phase` → `Phase A`
- `ClientBrand` → `Client Brand A`
- `Post` → `No Swing A`
- `AimModulo360` → `Aim A`
- `AimDuplicateLook` → `Aim A`
- `ElytraAlreadyGliding` → `Elytra A`
- `CrashB` → `Crash A`
- `CrashE` → `Crash A`
- `CrashA` → `Crash A`
- `CrashG` → `Crash A`
- `CrashF` → `Crash A`
- `CrashH` → `Crash A`
- `CrashC` → `Crash A`
- `CrashI` → `Crash A`
- `CrashD` → `Crash A`
- `VehicleB` → `Vehicle A`
- `VehicleE` → `Vehicle A`
- `VehicleD` → `Vehicle A`
- `VehicleF` → `Vehicle A`
- `VehicleA` → `Vehicle A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderP` → `Packet Order A`
- `PacketOrderO` → `Packet Order A`
- `PacketOrderH` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `PacketOrderF` → `Packet Order A`
- `PacketOrderI` → `Packet Order A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `PacketOrderL` → `Packet Order A`
- `PacketOrderJ` → `Packet Order A`
- `PacketOrderK` → `Packet Order A`
- `PacketOrderM` → `Packet Order A`
- `PacketOrderG` → `Packet Order A`
- `PacketOrderN` → `Packet Order A`
- `MultiPlace` → `Multi Place`
- `PositionPlace` → `Position Place`
- `FabricatedPlace` → `Invalid Place A`
- `AirLiquidPlace` → `Air Liquid Place`
- `RotationPlace` → `Rotation Place`
- `DuplicateRotPlace` → `Rotation Place`
- `InvalidPlaceCursor` → `Invalid Place Cursor`
- `FarPlace` → `Far Place A`
- `FlightA` → `Fly A`
- `FastBreak` → `Fast Break A`
- `AirLiquidBreak` → `Air Liquid Break`
- `WrongBreak` → `Wrong Break`
- `FarBreak` → `Far Break A`
- `PositionBreakA` → `Position Break`
- `InvalidBreak` → `Invalid Break A`
- `MultiBreak` → `Multi Break`
- `NoSwingBreak` → `No Swing A`
- `PositionBreakB` → `Position Break`
- `RotationBreak` → `Rotation Break A`

### TruthfulAC

**Missing from Windfall (24 checks):**

- `packet` **BadPacketR** → `windfall.packet.bad packet r`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketR.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketU** → `windfall.packet.bad packet u`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketU.java`
- `packet` **BadPacketV** → `windfall.packet.bad packet v`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketV.java`
- `packet` **BadPacketB** → `windfall.packet.bad packet b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketB.java`
  - `MAX_FLYING_STREAK = 20`
- `packet` **BadPacketL** → `windfall.packet.bad packet l`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketL.java`
- `packet` **BadPacketF** → `windfall.packet.bad packet f`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketF.java`
- `packet` **BadPacket6** → `windfall.packet.bad packet6`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket6.java`
- `packet` **BadPacketT** → `windfall.packet.bad packet t`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketT.java`
  - `WINDOW_MS = 10_000L`
  - `SERVER_WINDOW_MS = 15_000L`
  - `GRACE = 3`
- `packet` **BadPacketO** → `windfall.packet.bad packet o`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketO.java`
- `packet` **BadPacketZ** → `windfall.packet.bad packet z`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketZ.java`
- `packet` **BadPacketY** → `windfall.packet.bad packet y`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketY.java`
- `packet` **BadPacketM** → `windfall.packet.bad packet m`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketM.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketN** → `windfall.packet.bad packet n`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketN.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacket5** → `windfall.packet.bad packet5`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket5.java`
- `packet` **BadPacket8** → `windfall.packet.bad packet8`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket8.java`
  - `MAX_DIG_DIST = 6.0D`
- `packet` **BadPacketP** → `windfall.packet.bad packet p`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketP.java`
  - `POST_WINDOW_MS = 80L`
- `packet` **BadPacketQ** → `windfall.packet.bad packet q`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketQ.java`
- `movement` **ScaffoldRotation** → `windfall.movement.scaffold rotation`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldRotation.java`
  - `EXPANSION = 0.10D`
  - `FLAG_BUFFER = 6.0D`
  - `targetX = clicked.getX() + face.getModX()`
- `movement` **ScaffoldReach** → `windfall.movement.scaffold reach`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldReach.java`
  - `JITTER = 0.25D`
  - `FLAG_BUFFER = 4.0D`
  - `faceX = clicked.getX() + 0.5D + face.getModX() * 0.5D`
- `movement` **ScaffoldMotion** → `windfall.movement.scaffold motion`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldMotion.java`
  - `HISTORY_TICKS = 24`
  - `WINDOW_TICKS = 16`
  - `FLAG_BUFFER = 4.0D`
- `movement` **ScaffoldFace** → `windfall.movement.scaffold face`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldFace.java`
  - `FLAG_BUFFER = 5.0D`
  - `REPEAT_TICKS = 20`
  - `clickedId = data.getWorldCache().getBlockId(clicked.getX(), clicked.getY(), clicked.getZ())`
- `combat` **LagC** → `windfall.combat.lag c`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagC.java`
  - `MIN_SAMPLES = 20`
  - `MIN_CORRELATION = 0.85D`
  - `PING_BIN_COUNT = 4`
- `combat` **LagA** → `windfall.combat.lag a`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagA.java`
  - `MAX_ATTACK_AGE_TICKS = 40`
  - `BACKTRACK_TOLERANCE = 0.45D`
  - `HARD_CEILING = 7.5D`
- `combat` **LagB** → `windfall.combat.lag b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagB.java`
  - `MIN_REACH_TO_TRIGGER = 3.1D`
  - `WINDOW_MS = 8000`
  - `MIN_DESYNC_HITS = 3`

**Matched with existing Windfall checks:**

- `BFlyA` → `Fly A`
- `BSpeedA` → `Speed A`
- `BReachA` → `Reach A`
- `BadPacketA` → `Bad Packets A`
- `BadPacketD` → `Bad Packets A`
- `BadPacketG` → `Bad Packets A`
- `BadPacketK` → `Bad Packets A`
- `BadPacketI` → `Bad Packets A`
- `BadPacketH` → `Bad Packets A`
- `BadPacketE` → `Bad Packets A`
- `BadPacketJ` → `Bad Packets A`
- `SprintB` → `Sprint B`
- `SprintA` → `Sprint A`
- `TimerA` → `Timer A`
- `InvalidA` → `Invalid Place A`
- `CrasherA` → `Crash A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `MovementCheckSupport` → `Phase A`
- `GroundSpoofC` → `Ground Spoof A`
- `GroundSpoofG` → `Ground Spoof A`
- `GroundSpoofB` → `Ground Spoof A`
- `GroundSpoofE` → `Ground Spoof A`
- `GroundSpoofF` → `Ground Spoof A`
- `GroundSpoofD` → `Ground Spoof A`
- `BaritoneA` → `Baritone A`
- `BaritoneB` → `Baritone A`
- `BaritoneC` → `Baritone A`
- `InventoryA` → `Inventory A`
- `Simulation` → `Simulation A`
- `VelocityD` → `Velocity A`
- `VelocityB` → `Velocity A`
- `VelocityC` → `Velocity A`
- `VelocityA` → `Velocity A`
- `FastBreakA` → `Fast Break A`
- `PhaseA` → `Phase A`
- `HitboxA` → `Hitboxes A`
- `KillAuraB` → `Kill Aura A`
- `KillAuraD` → `Kill Aura A`
- `KillAuraE` → `Kill Aura A`
- `KillAuraG` → `Kill Aura A`
- `KillAuraC` → `Kill Aura A`
- `KillAuraF` → `Kill Aura A`
- `KillAuraH` → `Kill Aura A`
- `AimB` → `Aim A`
- `AimC` → `Aim A`
- `AimA` → `Aim A`
- `AnchorAuraA` → `Kill Aura A`
- `CrystalAuraA` → `Kill Aura A`
- `AutoClickerA` → `Autoclicker A`
- `AutoClickerC` → `Autoclicker A`
- `AutoClickerD` → `Autoclicker A`
- `AutoClickerE` → `Autoclicker A`
- `AutoClickerB` → `Autoclicker A`
- `ReachA` → `Reach A`
- `RaycastA` → `Reach A`

---

## Summary

- Windfall has **60 checks**
- Found **42 new checks** across competitors that Windfall doesn't have

## Recommendations

1. Review generated skeleton files in `src/main/java/io/windfall/anticheat/core/check/impl/`
2. Implement detection logic based on competitor reference
3. Tune thresholds and buffer values for each check
4. Register new checks in `CheckManager.java`
5. Add config entries to `config.yml`
6. Test on live server before enabling punishable mode
