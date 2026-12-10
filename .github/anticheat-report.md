# Windfall Anti-Cheat Monitor Report

**Generated:** 2026-12-10 11:57:04 UTC

---

## Windfall Current Checks

**Total: 60 checks**

### Combat
- `windfall.combat.fastheal` — Fast Heal A
- `windfall.combat.hitboxes` — Hitboxes A
- `windfall.combat.crystal` — Crystal A
- `windfall.combat.aim` — Aim A
- `windfall.combat.autoclicker` — Autoclicker A
- `windfall.combat.multiinteract` — Multi Interact A
- `windfall.combat.killaura` — Kill Aura A
- `windfall.combat.macro` — Macro A
- `windfall.combat.selfinteract` — Self Interact A
- `windfall.combat.backtrack` — Backtrack A
- `windfall.combat.reach` — Reach A
- `windfall.combat.interactcursor` — Interact Cursor
- `windfall.combat.swordblock` — Sword Block A
- `windfall.combat.criticals` — Criticals A

### Movement
- `windfall.movement.invalidplacecursor` — Invalid Place Cursor
- `windfall.movement.airliquidbreak` — Air Liquid Break
- `windfall.movement.fastbreak` — Fast Break A
- `windfall.movement.scaffoldsupport` — Scaffold Support
- `windfall.movement.farbreak` — Far Break A
- `windfall.movement.noslow` — NoSlow A
- `windfall.movement.farplace` — Far Place A
- `windfall.movement.positionbreak` — Position Break
- `windfall.movement.motion` — Motion A
- `windfall.movement.rotationplace` — Rotation Place
- `windfall.movement.velocity` — Velocity A
- `windfall.movement.step` — Step A
- `windfall.movement.simulation` — Simulation A
- `windfall.movement.speed` — Speed A
- `windfall.movement.baritone` — Baritone A
- `windfall.movement.sprint` — Sprint B
- `windfall.movement.scaffold` — Scaffold A
- `windfall.movement.fly` — Fly A
- `windfall.movement.multiplace` — Multi Place
- `windfall.movement.elytra` — Elytra A
- `windfall.movement.timer` — Timer A
- `windfall.movement.multibreak` — Multi Break
- `windfall.movement.rotationbreak` — Rotation Break A
- `windfall.movement.nofall` — NoFall A
- `windfall.movement.wrongbreak` — Wrong Break
- `windfall.movement.invalidplace` — Invalid Place A
- `windfall.movement.positionplace` — Position Place
- `windfall.movement.airliquidplace` — Air Liquid Place
- `windfall.movement.illegalmove` — Illegal Move
- `windfall.movement.noswing` — No Swing A
- `windfall.movement.groundspoof` — Ground Spoof A
- `windfall.movement.phase` — Phase A
- `windfall.movement.gravity` — Gravity
- `windfall.movement.invalidbreak` — Invalid Break A

### Packet
- `windfall.packet.exploit` — Exploit A
- `windfall.packet.vehicle` — Vehicle A
- `windfall.packet.crash` — Crash A
- `windfall.packet.bad` — Bad Packets A
- `windfall.packet.chat` — Chat A
- `windfall.packet.transaction` — Transaction A
- `windfall.packet.cheststealer` — Chest Stealer A
- `windfall.packet.creative` — Creative A
- `windfall.packet.brand` — Client Brand A
- `windfall.packet.sprint` — Sprint A
- `windfall.packet.order` — Packet Order A

---

## Competitor Analysis

### Grim

**Missing from Windfall (1 checks):**

- `movement` **InvalidPlaceFace** → `windfall.movement.invalid place face`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/scaffolding/InvalidPlaceFace.java`

**Matched with existing Windfall checks:**

- `InvalidInteractCursor` → `Interact Cursor`
- `MultiInteractA` → `Multi Interact A`
- `SelfInteract` → `Self Interact A`
- `MultiInteractB` → `Multi Interact A`
- `Reach` → `Reach A`
- `MultiActionsB` → `Multi Interact A`
- `MultiActionsA` → `Multi Interact A`
- `MultiActionsC` → `Multi Interact A`
- `MultiActionsD` → `Multi Interact A`
- `MultiActionsE` → `Multi Interact A`
- `MultiActionsF` → `Multi Interact A`
- `MultiActionsG` → `Multi Interact A`
- `Baritone` → `Baritone A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderN` → `Packet Order A`
- `PacketOrderJ` → `Packet Order A`
- `PacketOrderG` → `Packet Order A`
- `PacketOrderM` → `Packet Order A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderI` → `Packet Order A`
- `PacketOrderF` → `Packet Order A`
- `PacketOrderK` → `Packet Order A`
- `PacketOrderL` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderO` → `Packet Order A`
- `PacketOrderH` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `PacketOrderP` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `ExploitA` → `Exploit A`
- `ExploitB` → `Exploit A`
- `WrongBreak` → `Wrong Break`
- `PositionBreakB` → `Position Break`
- `RotationBreak` → `Rotation Break A`
- `FastBreak` → `Fast Break A`
- `FarBreak` → `Far Break A`
- `NoSwingBreak` → `No Swing A`
- `MultiBreak` → `Multi Break`
- `PositionBreakA` → `Position Break`
- `AirLiquidBreak` → `Air Liquid Break`
- `InvalidBreak` → `Invalid Break A`
- `FlightA` → `Fly A`
- `CrashF` → `Crash A`
- `CrashB` → `Crash A`
- `CrashD` → `Crash A`
- `CrashH` → `Crash A`
- `CrashC` → `Crash A`
- `CrashE` → `Crash A`
- `CrashG` → `Crash A`
- `CrashI` → `Crash A`
- `CrashA` → `Crash A`
- `VehicleA` → `Vehicle A`
- `VehicleE` → `Vehicle A`
- `VehicleF` → `Vehicle A`
- `VehicleD` → `Vehicle A`
- `VehicleB` → `Vehicle A`
- `Phase` → `Phase A`
- `GroundSpoof` → `Ground Spoof A`
- `SprintA` → `Sprint A`
- `SprintC` → `Sprint B`
- `SprintE` → `Sprint B`
- `SprintG` → `Sprint B`
- `SprintF` → `Sprint B`
- `SprintB` → `Sprint B`
- `SprintD` → `Sprint B`
- `AimDuplicateLook` → `Aim A`
- `AimModulo360` → `Aim A`
- `NoFall` → `NoFall A`
- `Post` → `No Swing A`
- `ClientBrand` → `Client Brand A`
- `ChatC` → `Chat A`
- `ChatD` → `Chat A`
- `ChatB` → `Chat A`
- `ChatA` → `Chat A`
- `ElytraF` → `Elytra A`
- `ElytraI` → `Elytra A`
- `ElytraG` → `Elytra A`
- `ElytraB` → `Elytra A`
- `ElytraA` → `Elytra A`
- `ElytraD` → `Elytra A`
- `ElytraE` → `Elytra A`
- `ElytraH` → `Elytra A`
- `ElytraC` → `Elytra A`
- `AirLiquidPlace` → `Air Liquid Place`
- `MultiPlace` → `Multi Place`
- `FabricatedPlace` → `Invalid Place Cursor`
- `FarPlace` → `Far Place A`
- `PositionPlace` → `Position Place`
- `RotationPlace` → `Rotation Place`
- `InvalidPlaceCursor` → `Invalid Place Cursor`
- `DuplicateRotPlace` → `Rotation Place`
- `VehicleTimer` → `Timer A`
- `NegativeTimer` → `Timer A`
- `Timer` → `Timer A`
- `TimerLimit` → `Timer A`
- `TickTimer` → `Timer A`
- `NoSlow` → `NoSlow A`

### TruthfulAC

**Missing from Windfall (24 checks):**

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
- `packet` **BadPacketV** → `windfall.packet.bad packet v`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketV.java`
- `packet` **BadPacketP** → `windfall.packet.bad packet p`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketP.java`
  - `POST_WINDOW_MS = 80L`
- `packet` **BadPacketU** → `windfall.packet.bad packet u`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketU.java`
- `packet` **BadPacketQ** → `windfall.packet.bad packet q`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketQ.java`
- `packet` **BadPacketZ** → `windfall.packet.bad packet z`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketZ.java`
- `packet` **BadPacketF** → `windfall.packet.bad packet f`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketF.java`
- `packet` **BadPacketL** → `windfall.packet.bad packet l`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketL.java`
- `packet` **BadPacketR** → `windfall.packet.bad packet r`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketR.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketN** → `windfall.packet.bad packet n`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketN.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacket8** → `windfall.packet.bad packet8`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket8.java`
  - `MAX_DIG_DIST = 6.0D`
- `packet` **BadPacketT** → `windfall.packet.bad packet t`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketT.java`
  - `WINDOW_MS = 10_000L`
  - `SERVER_WINDOW_MS = 15_000L`
  - `GRACE = 3`
- `packet` **BadPacketO** → `windfall.packet.bad packet o`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketO.java`
- `packet` **BadPacket5** → `windfall.packet.bad packet5`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket5.java`
- `packet` **BadPacketB** → `windfall.packet.bad packet b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketB.java`
  - `MAX_FLYING_STREAK = 20`
- `packet` **BadPacketM** → `windfall.packet.bad packet m`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketM.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketY** → `windfall.packet.bad packet y`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketY.java`
- `packet` **BadPacket6** → `windfall.packet.bad packet6`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket6.java`
- `movement` **ScaffoldFace** → `windfall.movement.scaffold face`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldFace.java`
  - `FLAG_BUFFER = 5.0D`
  - `REPEAT_TICKS = 20`
  - `clickedId = data.getWorldCache().getBlockId(clicked.getX(), clicked.getY(), clicked.getZ())`
- `movement` **ScaffoldMotion** → `windfall.movement.scaffold motion`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldMotion.java`
  - `HISTORY_TICKS = 24`
  - `WINDOW_TICKS = 16`
  - `FLAG_BUFFER = 4.0D`
- `movement` **ScaffoldReach** → `windfall.movement.scaffold reach`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldReach.java`
  - `JITTER = 0.25D`
  - `FLAG_BUFFER = 4.0D`
  - `faceX = clicked.getX() + 0.5D + face.getModX() * 0.5D`
- `movement` **ScaffoldRotation** → `windfall.movement.scaffold rotation`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldRotation.java`
  - `EXPANSION = 0.10D`
  - `FLAG_BUFFER = 6.0D`
  - `targetX = clicked.getX() + face.getModX()`

**Matched with existing Windfall checks:**

- `CrystalAuraA` → `Kill Aura A`
- `AnchorAuraA` → `Kill Aura A`
- `KillAuraH` → `Kill Aura A`
- `KillAuraC` → `Kill Aura A`
- `KillAuraB` → `Kill Aura A`
- `KillAuraD` → `Kill Aura A`
- `KillAuraF` → `Kill Aura A`
- `KillAuraG` → `Kill Aura A`
- `KillAuraE` → `Kill Aura A`
- `HitboxA` → `Hitboxes A`
- `AutoClickerC` → `Autoclicker A`
- `AutoClickerE` → `Autoclicker A`
- `AutoClickerA` → `Autoclicker A`
- `AutoClickerD` → `Autoclicker A`
- `AutoClickerB` → `Autoclicker A`
- `AimB` → `Aim A`
- `AimA` → `Aim A`
- `AimC` → `Aim A`
- `ReachA` → `Reach A`
- `RaycastA` → `Reach A`
- `SprintA` → `Sprint A`
- `SprintB` → `Sprint B`
- `BadPacketK` → `Bad Packets A`
- `BadPacketA` → `Bad Packets A`
- `BadPacketH` → `Bad Packets A`
- `BadPacketE` → `Bad Packets A`
- `BadPacketG` → `Bad Packets A`
- `BadPacketI` → `Bad Packets A`
- `BadPacketD` → `Bad Packets A`
- `BadPacketJ` → `Bad Packets A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `InvalidA` → `Invalid Place Cursor`
- `CrasherA` → `Crash A`
- `TimerA` → `Timer A`
- `BReachA` → `Reach A`
- `BFlyA` → `Fly A`
- `BSpeedA` → `Speed A`
- `PhaseA` → `Phase A`
- `FastBreakA` → `Fast Break A`
- `MovementCheckSupport` → `Phase A`
- `BaritoneC` → `Baritone A`
- `BaritoneA` → `Baritone A`
- `BaritoneB` → `Baritone A`
- `VelocityC` → `Velocity A`
- `VelocityA` → `Velocity A`
- `VelocityD` → `Velocity A`
- `VelocityB` → `Velocity A`
- `GroundSpoofE` → `Ground Spoof A`
- `GroundSpoofC` → `Ground Spoof A`
- `GroundSpoofG` → `Ground Spoof A`
- `GroundSpoofB` → `Ground Spoof A`
- `GroundSpoofF` → `Ground Spoof A`
- `GroundSpoofD` → `Ground Spoof A`
- `InventoryA` → `Inventory A`
- `Simulation` → `Simulation A`

### Arrow

**Missing from Windfall (6 checks):**

- `combat` **AimH2** → `windfall.combat.aim h2`
  - Source: `src/main/java/me/arrow/checks/impl/combat/aimassist/AimH2.java`
- `combat` **LinearRegression** → `windfall.combat.linear regression`
  - Source: `src/main/java/me/arrow/checks/impl/combat/aimassist/aimassistUtil/LinearRegression.java`
  - `n = x.length`
  - `xbar = sumx / n`
  - `ybar = sumy / n`
- `movement` **Movement** → `windfall.movement.movement`
  - Source: `src/main/java/me/arrow/checks/impl/simulation/Movement.java`
- `packet` **VehicleSupport** → `windfall.packet.vehicle support`
  - Source: `src/main/java/me/arrow/checks/impl/misc/vehicle/VehicleSupport.java`
  - `sinceIceTicks = 1000`
- `movement` **FastBreakTracker** → `windfall.movement.fast break tracker`
  - Source: `src/main/java/me/arrow/checks/impl/misc/interact/FastBreakTracker.java`
  - `packetTime = System.nanoTime()`
  - `packetWorldName = worldName`
- `packet` **Suspicion** → `windfall.packet.suspicion`
  - Source: `src/main/java/me/arrow/checks/impl/suspicion/Suspicion.java`
  - `WINDOW_SIZE = 30`
  - `EVAL_INTERVAL = 10`
  - `NUM_FEATURES = 15`

**Matched with existing Windfall checks:**

- `BackTrackA` → `Backtrack A`
- `BackTrackB` → `Backtrack A`
- `KillauraA` → `Kill Aura A`
- `VelocityA` → `Velocity A`
- `VelocityB` → `Velocity A`
- `HitboxA` → `Hitboxes A`
- `AutoClickerC` → `Autoclicker A`
- `MacroA` → `Macro A`
- `MacroB` → `Macro A`
- `AutoClickerG` → `Autoclicker A`
- `AutoClickerH` → `Autoclicker A`
- `AutoClickerF` → `Autoclicker A`
- `AutoClickerD` → `Autoclicker A`
- `AutoClickerB` → `Autoclicker A`
- `AimG` → `Aim A`
- `AimF` → `Aim A`
- `AimB` → `Aim A`
- `AimA` → `Aim A`
- `AimD` → `Aim A`
- `AimH` → `Aim A`
- `AimC` → `Aim A`
- `AimE` → `Aim A`
- `ReachA` → `Reach A`
- `ExploitA` → `Exploit A`
- `ExploitB` → `Exploit A`
- `VehicleA` → `Vehicle A`
- `VehicleB` → `Vehicle A`
- `VehicleC` → `Vehicle A`
- `ScaffoldC` → `Scaffold A`
- `ScaffoldB` → `Scaffold A`
- `ScaffoldA` → `Scaffold A`
- `ScaffoldD` → `Scaffold A`
- `InventoryA` → `Inventory A`
- `FastBreakA` → `Fast Break A`
- `FastBreakB` → `Fast Break A`
- `InteractA` → `Multi Interact A`
- `InteractC` → `Multi Interact A`
- `InteractD` → `Reach A`
- `TimerA` → `Timer A`
- `TimerC` → `Timer A`
- `TimerB` → `Timer A`
- `GroundB` → `Ground Spoof A`
- `GroundC` → `Ground Spoof A`
- `GroundA` → `Ground Spoof A`
- `IllegalMoveC` → `Illegal Move`
- `IllegalMoveB` → `Phase A`
- `SpeedB` → `Speed A`
- `SpeedA` → `Speed A`
- `OmniSprintA` → `Sprint A`
- `MotionD` → `Motion A`
- `MotionB` → `Motion A`
- `MotionE` → `Motion A`
- `MotionA` → `Motion A`
- `FlyA` → `Fly A`
- `GravityA` → `Gravity`
- `GravityB` → `Gravity`
- `GravityC` → `Gravity`
- `ElytraB` → `Elytra A`
- `ElytraA` → `Elytra A`
- `GravityD` → `Gravity`
- `FlyB` → `Fly A`

---

## Summary

- Windfall has **60 checks**
- Found **31 new checks** across competitors that Windfall doesn't have

## Recommendations

1. Review generated skeleton files in `src/main/java/io/windfall/anticheat/core/check/impl/`
2. Implement detection logic based on competitor reference
3. Tune thresholds and buffer values for each check
4. Register new checks in `CheckManager.java`
5. Add config entries to `config.yml`
6. Test on live server before enabling punishable mode
