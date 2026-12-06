# Windfall Anti-Cheat Monitor Report

**Generated:** 2026-12-06 04:44:25 UTC

---

## Windfall Current Checks

**Total: 60 checks**

### Combat
- `windfall.combat.swordblock` — Sword Block A
- `windfall.combat.hitboxes` — Hitboxes A
- `windfall.combat.multiinteract` — Multi Interact A
- `windfall.combat.backtrack` — Backtrack A
- `windfall.combat.interactcursor` — Interact Cursor
- `windfall.combat.macro` — Macro A
- `windfall.combat.autoclicker` — Autoclicker A
- `windfall.combat.aim` — Aim A
- `windfall.combat.reach` — Reach A
- `windfall.combat.crystal` — Crystal A
- `windfall.combat.selfinteract` — Self Interact A
- `windfall.combat.fastheal` — Fast Heal A
- `windfall.combat.criticals` — Criticals A
- `windfall.combat.killaura` — Kill Aura A

### Movement
- `windfall.movement.groundspoof` — Ground Spoof A
- `windfall.movement.airliquidbreak` — Air Liquid Break
- `windfall.movement.positionbreak` — Position Break
- `windfall.movement.timer` — Timer A
- `windfall.movement.fly` — Fly A
- `windfall.movement.airliquidplace` — Air Liquid Place
- `windfall.movement.sprint` — Sprint B
- `windfall.movement.invalidplace` — Invalid Place A
- `windfall.movement.multibreak` — Multi Break
- `windfall.movement.motion` — Motion A
- `windfall.movement.speed` — Speed A
- `windfall.movement.illegalmove` — Illegal Move
- `windfall.movement.invalidbreak` — Invalid Break A
- `windfall.movement.velocity` — Velocity A
- `windfall.movement.noslow` — NoSlow A
- `windfall.movement.scaffoldsupport` — Scaffold Support
- `windfall.movement.fastbreak` — Fast Break A
- `windfall.movement.scaffold` — Scaffold A
- `windfall.movement.phase` — Phase A
- `windfall.movement.step` — Step A
- `windfall.movement.elytra` — Elytra A
- `windfall.movement.multiplace` — Multi Place
- `windfall.movement.farbreak` — Far Break A
- `windfall.movement.wrongbreak` — Wrong Break
- `windfall.movement.simulation` — Simulation A
- `windfall.movement.nofall` — NoFall A
- `windfall.movement.noswing` — No Swing A
- `windfall.movement.invalidplacecursor` — Invalid Place Cursor
- `windfall.movement.farplace` — Far Place A
- `windfall.movement.baritone` — Baritone A
- `windfall.movement.rotationbreak` — Rotation Break A
- `windfall.movement.rotationplace` — Rotation Place
- `windfall.movement.gravity` — Gravity
- `windfall.movement.positionplace` — Position Place

### Packet
- `windfall.packet.bad` — Bad Packets A
- `windfall.packet.chat` — Chat A
- `windfall.packet.crash` — Crash A
- `windfall.packet.brand` — Client Brand A
- `windfall.packet.cheststealer` — Chest Stealer A
- `windfall.packet.sprint` — Sprint A
- `windfall.packet.creative` — Creative A
- `windfall.packet.vehicle` — Vehicle A
- `windfall.packet.order` — Packet Order A
- `windfall.packet.transaction` — Transaction A
- `windfall.packet.exploit` — Exploit A

---

## Competitor Analysis

### Grim

**Missing from Windfall (1 checks):**

- `movement` **InvalidPlaceFace** → `windfall.movement.invalid place face`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/scaffolding/InvalidPlaceFace.java`

**Matched with existing Windfall checks:**

- `Baritone` → `Baritone A`
- `VehicleF` → `Vehicle A`
- `VehicleD` → `Vehicle A`
- `VehicleB` → `Vehicle A`
- `VehicleA` → `Vehicle A`
- `VehicleE` → `Vehicle A`
- `ElytraE` → `Elytra A`
- `ElytraA` → `Elytra A`
- `ElytraF` → `Elytra A`
- `ElytraC` → `Elytra A`
- `ElytraI` → `Elytra A`
- `ElytraG` → `Elytra A`
- `ElytraB` → `Elytra A`
- `ElytraH` → `Elytra A`
- `ElytraD` → `Elytra A`
- `MultiInteractA` → `Multi Interact A`
- `MultiInteractB` → `Multi Interact A`
- `SelfInteract` → `Self Interact A`
- `InvalidInteractCursor` → `Interact Cursor`
- `Reach` → `Reach A`
- `NegativeTimer` → `Timer A`
- `TickTimer` → `Timer A`
- `TimerLimit` → `Timer A`
- `VehicleTimer` → `Timer A`
- `Timer` → `Timer A`
- `RotationBreak` → `Rotation Break A`
- `FarBreak` → `Far Break A`
- `PositionBreakA` → `Position Break`
- `NoSwingBreak` → `No Swing A`
- `InvalidBreak` → `Invalid Break A`
- `MultiBreak` → `Multi Break`
- `WrongBreak` → `Wrong Break`
- `PositionBreakB` → `Position Break`
- `FastBreak` → `Fast Break A`
- `AirLiquidBreak` → `Air Liquid Break`
- `FlightA` → `Fly A`
- `NoSlow` → `NoSlow A`
- `ExploitB` → `Exploit A`
- `ExploitA` → `Exploit A`
- `MultiActionsE` → `Multi Interact A`
- `MultiActionsB` → `Multi Interact A`
- `MultiActionsA` → `Multi Interact A`
- `MultiActionsF` → `Multi Interact A`
- `MultiActionsD` → `Multi Interact A`
- `MultiActionsC` → `Multi Interact A`
- `MultiActionsG` → `Multi Interact A`
- `AimDuplicateLook` → `Aim A`
- `AimModulo360` → `Aim A`
- `FabricatedPlace` → `Invalid Place A`
- `DuplicateRotPlace` → `Rotation Place`
- `FarPlace` → `Far Place A`
- `AirLiquidPlace` → `Air Liquid Place`
- `RotationPlace` → `Rotation Place`
- `MultiPlace` → `Multi Place`
- `PositionPlace` → `Position Place`
- `InvalidPlaceCursor` → `Invalid Place Cursor`
- `CrashF` → `Crash A`
- `CrashH` → `Crash A`
- `CrashD` → `Crash A`
- `CrashB` → `Crash A`
- `CrashA` → `Crash A`
- `CrashI` → `Crash A`
- `CrashE` → `Crash A`
- `CrashG` → `Crash A`
- `CrashC` → `Crash A`
- `PacketOrderM` → `Packet Order A`
- `PacketOrderG` → `Packet Order A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderO` → `Packet Order A`
- `PacketOrderP` → `Packet Order A`
- `PacketOrderK` → `Packet Order A`
- `PacketOrderI` → `Packet Order A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderN` → `Packet Order A`
- `PacketOrderJ` → `Packet Order A`
- `PacketOrderF` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderH` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `PacketOrderL` → `Packet Order A`
- `NoFall` → `NoFall A`
- `ChatB` → `Chat A`
- `ChatC` → `Chat A`
- `ChatA` → `Chat A`
- `ChatD` → `Chat A`
- `SprintD` → `Sprint A`
- `SprintC` → `Sprint A`
- `SprintE` → `Sprint A`
- `SprintA` → `Sprint A`
- `SprintF` → `Sprint A`
- `SprintG` → `Sprint A`
- `SprintB` → `Sprint B`
- `ClientBrand` → `Client Brand A`
- `Post` → `No Swing A`
- `GroundSpoof` → `Ground Spoof A`
- `Phase` → `Phase A`

### TruthfulAC

**Missing from Windfall (24 checks):**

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
- `combat` **LagB** → `windfall.combat.lag b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagB.java`
  - `MIN_REACH_TO_TRIGGER = 3.1D`
  - `WINDOW_MS = 8000`
  - `MIN_DESYNC_HITS = 3`
- `combat` **LagA** → `windfall.combat.lag a`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagA.java`
  - `MAX_ATTACK_AGE_TICKS = 40`
  - `BACKTRACK_TOLERANCE = 0.45D`
  - `HARD_CEILING = 7.5D`
- `combat` **LagC** → `windfall.combat.lag c`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagC.java`
  - `MIN_SAMPLES = 20`
  - `MIN_CORRELATION = 0.85D`
  - `PING_BIN_COUNT = 4`
- `packet` **BadPacketM** → `windfall.packet.bad packet m`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketM.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketQ** → `windfall.packet.bad packet q`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketQ.java`
- `packet` **BadPacket6** → `windfall.packet.bad packet6`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket6.java`
- `packet` **BadPacketY** → `windfall.packet.bad packet y`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketY.java`
- `packet` **BadPacketO** → `windfall.packet.bad packet o`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketO.java`
- `packet` **BadPacketP** → `windfall.packet.bad packet p`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketP.java`
  - `POST_WINDOW_MS = 80L`
- `packet` **BadPacketU** → `windfall.packet.bad packet u`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketU.java`
- `packet` **BadPacketV** → `windfall.packet.bad packet v`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketV.java`
- `packet` **BadPacket5** → `windfall.packet.bad packet5`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket5.java`
- `packet` **BadPacketL** → `windfall.packet.bad packet l`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketL.java`
- `packet` **BadPacketT** → `windfall.packet.bad packet t`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketT.java`
  - `WINDOW_MS = 10_000L`
  - `SERVER_WINDOW_MS = 15_000L`
  - `GRACE = 3`
- `packet` **BadPacketN** → `windfall.packet.bad packet n`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketN.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketB** → `windfall.packet.bad packet b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketB.java`
  - `MAX_FLYING_STREAK = 20`
- `packet` **BadPacketF** → `windfall.packet.bad packet f`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketF.java`
- `packet` **BadPacket8** → `windfall.packet.bad packet8`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket8.java`
  - `MAX_DIG_DIST = 6.0D`
- `packet` **BadPacketZ** → `windfall.packet.bad packet z`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketZ.java`
- `packet` **BadPacketR** → `windfall.packet.bad packet r`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketR.java`
  - `POST_WINDOW_MS = 55L`

**Matched with existing Windfall checks:**

- `FastBreakA` → `Fast Break A`
- `PhaseA` → `Phase A`
- `AutoClickerA` → `Autoclicker A`
- `AutoClickerC` → `Autoclicker A`
- `AutoClickerE` → `Autoclicker A`
- `AutoClickerB` → `Autoclicker A`
- `AutoClickerD` → `Autoclicker A`
- `HitboxA` → `Hitboxes A`
- `KillAuraD` → `Kill Aura A`
- `KillAuraH` → `Kill Aura A`
- `KillAuraB` → `Kill Aura A`
- `KillAuraC` → `Kill Aura A`
- `KillAuraF` → `Kill Aura A`
- `KillAuraG` → `Kill Aura A`
- `KillAuraE` → `Kill Aura A`
- `AimA` → `Aim A`
- `AimB` → `Aim A`
- `AimC` → `Aim A`
- `ReachA` → `Reach A`
- `CrystalAuraA` → `Kill Aura A`
- `AnchorAuraA` → `Kill Aura A`
- `BFlyA` → `Fly A`
- `BReachA` → `Reach A`
- `BSpeedA` → `Speed A`
- `MovementCheckSupport` → `Phase A`
- `VelocityD` → `Velocity A`
- `VelocityC` → `Velocity A`
- `VelocityA` → `Velocity A`
- `VelocityB` → `Velocity A`
- `BaritoneC` → `Baritone A`
- `BaritoneB` → `Baritone A`
- `BaritoneA` → `Baritone A`
- `GroundSpoofG` → `Ground Spoof A`
- `GroundSpoofC` → `Ground Spoof A`
- `GroundSpoofD` → `Ground Spoof A`
- `GroundSpoofB` → `Ground Spoof A`
- `GroundSpoofF` → `Ground Spoof A`
- `GroundSpoofE` → `Ground Spoof A`
- `InventoryA` → `Inventory A`
- `Simulation` → `Simulation A`
- `RaycastA` → `Reach A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `TimerA` → `Timer A`
- `InvalidA` → `Invalid Place A`
- `CrasherA` → `Crash A`
- `SprintA` → `Sprint A`
- `SprintB` → `Sprint B`
- `BadPacketH` → `Bad Packets A`
- `BadPacketE` → `Bad Packets A`
- `BadPacketI` → `Bad Packets A`
- `BadPacketA` → `Bad Packets A`
- `BadPacketD` → `Bad Packets A`
- `BadPacketG` → `Bad Packets A`
- `BadPacketJ` → `Bad Packets A`
- `BadPacketK` → `Bad Packets A`

### Arrow

**Missing from Windfall (6 checks):**

- `packet` **Suspicion** → `windfall.packet.suspicion`
  - Source: `src/main/java/me/arrow/checks/impl/suspicion/Suspicion.java`
  - `WINDOW_SIZE = 30`
  - `EVAL_INTERVAL = 10`
  - `NUM_FEATURES = 15`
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

**Matched with existing Windfall checks:**

- `VelocityA` → `Velocity A`
- `VelocityB` → `Velocity A`
- `AutoClickerH` → `Autoclicker A`
- `AutoClickerC` → `Autoclicker A`
- `MacroB` → `Macro A`
- `AutoClickerB` → `Autoclicker A`
- `AutoClickerD` → `Autoclicker A`
- `MacroA` → `Macro A`
- `AutoClickerF` → `Autoclicker A`
- `AutoClickerG` → `Autoclicker A`
- `HitboxA` → `Hitboxes A`
- `KillauraA` → `Kill Aura A`
- `BackTrackB` → `Backtrack A`
- `BackTrackA` → `Backtrack A`
- `ReachA` → `Reach A`
- `AimA` → `Aim A`
- `AimE` → `Aim A`
- `AimF` → `Aim A`
- `AimB` → `Aim A`
- `AimH` → `Aim A`
- `AimG` → `Aim A`
- `AimC` → `Aim A`
- `AimD` → `Aim A`
- `IllegalMoveB` → `Phase A`
- `IllegalMoveC` → `Illegal Move`
- `SpeedA` → `Speed A`
- `OmniSprintA` → `Sprint A`
- `SpeedB` → `Speed A`
- `MotionB` → `Motion A`
- `MotionE` → `Motion A`
- `MotionD` → `Motion A`
- `MotionA` → `Motion A`
- `GroundA` → `Ground Spoof A`
- `GroundB` → `Ground Spoof A`
- `GroundC` → `Ground Spoof A`
- `GravityB` → `Gravity`
- `ElytraA` → `Elytra A`
- `FlyB` → `Fly A`
- `FlyA` → `Fly A`
- `GravityC` → `Gravity`
- `ElytraB` → `Elytra A`
- `GravityD` → `Gravity`
- `GravityA` → `Gravity`
- `VehicleB` → `Vehicle A`
- `VehicleA` → `Vehicle A`
- `VehicleC` → `Vehicle A`
- `ExploitB` → `Exploit A`
- `ExploitA` → `Exploit A`
- `InventoryA` → `Inventory A`
- `TimerB` → `Timer A`
- `TimerC` → `Timer A`
- `TimerA` → `Timer A`
- `ScaffoldC` → `Scaffold A`
- `ScaffoldB` → `Scaffold A`
- `ScaffoldA` → `Scaffold A`
- `ScaffoldD` → `Scaffold A`
- `FastBreakB` → `Fast Break A`
- `FastBreakA` → `Fast Break A`
- `InteractA` → `Multi Interact A`
- `InteractD` → `Reach A`
- `InteractC` → `Multi Interact A`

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
