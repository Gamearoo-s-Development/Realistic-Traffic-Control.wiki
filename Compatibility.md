# Compatibility

## Minecraft versions

| Minecraft | Loader | Status | Current RTC version |
|-----------|--------|--------|---------------------|
| **1.12.2** | Forge **14.23.5.x** | **Stable** | **4.1.2** |
| **1.21.1** | NeoForge **21.1.x** | **Alpha** | **4.1.3** |

Version numbers can differ between Minecraft versions. **4.1.3** was **1.21.1-only**; updates may not ship for both at once. See [Version-Info](Version-Info).

**1.21.1 is Alpha.** Major features are available; Alpha is mainly testing and polish. Full release is targeted for early 2027 (then RTC **5.0.0**). Prefer **1.12.2** for normal play.

## Optional integrations

Full how-tos: [Integrations](Integrations)

| Mod | Purpose | Notes |
|-----|---------|-------|
| OpenComputers | Traffic Light Card — automate lights / signs from a computer | Optional on both Minecraft versions |
| ComputerCraft | Control box peripheral (`traffic_light_card`) | Optional on both Minecraft versions |
| Immersive Railroading | Trains trip relays and shunts | Where supported |
| Create | Create trains, recipes, movable traffic lights, sensors + Aeronautics; Ponders coming soon | **1.21.1** — [Create-Integration](Create-Integration) |

None of these are required for normal play.

## Vehicle mods and sensors

Sensors use entity class names from config. If a vehicle mod doesn’t trip sensors, add its entity class. See [Sensors-Guide](Sensors-Guide).

## Sign pack maker

- Web: https://signs.gamearoo.dev  
- Windows app: https://signs.gamearoo.dev/app/
