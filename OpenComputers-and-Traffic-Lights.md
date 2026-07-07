Realistic Traffic Control provides OpenComputers integration via the `traffic_light_card` component (Traffic Light Card item), allowing you to control paired traffic lights remotely.

# Tier Limits
Each tier has a limit on how many traffic lights you can pair to a card. By default, these limits are:

| Tier | Max Slots |
|------|-----------|
| 1    | 20        |
| 2    | 144       |
| 3    | 384       |
| Creative | 2,147,483,647 |

These slot limits are configurable in the mod config (`trafficLightCardT1Capacity`, `trafficLightCardT2Capacity`, `trafficLightCardT3Capacity`).

# Adding/Removing Traffic Lights and Sensors
To add/remove a traffic light, hold the card and right click the traffic light.

This card can also pair traffic sensors by right clicking the sensor block with the card (up to 20 sensors via right-click; the OpenComputers `pairSensor` API allows up to 8).

Pedestrian buttons are paired only through the OpenComputers API (`pairPedButton(...)`), not by right-clicking.

# OpenComputers Methods
Once you have added all of your traffic lights to your card, place the card in the appropriate slot within the computer. You will be able to access it from the `components` API by the name `traffic_light_card` or by its UUID assigned by OpenComputers. These are the following callbacks:

| Method Name      | Return Type | Description | Uses Power |
|------------------|-------------|-------------|------------|
| `listBlockIDs()` | `array` of `long` | Gets a list of paired traffic light positions as `long` IDs | false |
| `listBlockPos()` | `array` of `{x,y,z}` arrays | Gets a list of paired traffic light positions as coordinates | false |
| `states`         | `table` | Available bulb/state names. Called like a property, not a method. | false |
| `setState(x:int, y:int, z:int, state:string, active:boolean, flash:boolean)` OR <br /> `setState(id:long, state:string, active:boolean, flash:boolean)` | `success:boolean[, errorMessage:string]` | Sets a bulb state on a paired traffic light. | true |
| `clearStates(x:int, y:int, z:int)` OR <br /> `clearStates(id:long)` | `success:boolean[, errorMessage:string]` | Clears all active states of the traffic light. | true |
| `getStates(x:int, y:int, z:int)` OR <br /> `getStates(id:long)` | `success:boolean[, errorMessageOrStates:table]` | Returns a table where the key is the state and the value contains `active` and `flash`. | true |
| `pairSensor(x:int, y:int, z:int)` OR <br /> `pairSensor(id:long)` | `success:boolean, message:string` | Pairs/unpairs a traffic sensor to this card (max 8 from OC). | false |
| `listSensors()` | `array` of `{x,y,z}` arrays | Lists paired sensors. | false |
| `isSensorTripped(x:int, y:int, z:int[, width:int[, height:int[, length:int]]])` OR <br /> `isSensorTripped(id:long[, width:int[, height:int[, length:int]]])` | `boolean` | Returns whether a sensor volume is currently tripped. Defaults: `width=-1`, `height=sensorScanHeight`, `length=1`. | false |
| `pairPedButton(x:int, y:int, z:int)` OR <br /> `pairPedButton(id:long)` | `success:boolean, message:string` | Pairs/unpairs a pedestrian button to this card (max 8 from OC). | false |
| `listPedButtons()` | `array` of `{x,y,z}` arrays | Lists paired pedestrian buttons. | false |
| `pressPedButton(x:int, y:int, z:int)` OR <br /> `pressPedButton(id:long)` | `success:boolean, message:string` | Triggers a paired pedestrian button as if it was pressed. | true |
| `changeBulb(x:int, y:int, z:int, oldBulb:string, newBulb:string)` OR <br /> `changeBulb(id:long, oldBulb:string, newBulb:string)` | `success:boolean, message:string` | Replaces a bulb type on a paired traffic light (advanced use). | true |

## Approach directions

Many intersections group traffic lights by **approach direction** (the direction traffic is coming from): `north`, `south`, `east`, or `west`. Short aliases `n`, `s`, `e`, and `w` are also accepted.

The direction for each paired light is resolved from its configured approach facing, or from block rotation when no approach is configured. See [Traffic-Light-Frames](Traffic-Light-Frames).

Use the direction-based methods below when you want to control **all paired lights for one approach** at once (for example, every northbound signal head), instead of iterating individual light IDs.

| Method | Return Type | Description | Uses Power |
|--------|-------------|-------------|------------|
| `listDirections()` | `array` of `string` | Returns directions that have paired lights, e.g. `{"north","west"}` | false |
| `listPairedLights()` | `array` of `{x,y,z,id,direction}` tables | Returns each paired light with coordinates, position id, and approach direction | false |
| `listBlockPosByDirection(direction:string)` | `array` of `{x,y,z}` arrays | Positions of paired lights for one approach direction | false |
| `setStateForDirection(direction:string, state:string, active:boolean, flash:boolean)` | `success:boolean, message:string` | Sets a bulb on **all** paired lights for that direction. Skips lights that do not have the bulb. | true |
| `clearStatesForDirection(direction:string)` | `success:boolean, message:string` | Powers off all paired lights for that direction | true |
| `getStatesForDirection(direction:string)` | `success:boolean, table` | Bulb states keyed by paired light position id (`long`) for that direction | true |
| `changeBulbForDirection(direction:string, oldBulb:string, newBulb:string)` | `success:boolean, message:string` | Swaps a bulb type on all paired lights for that direction (advanced use) | false |

## Power Usage
Note that some methods use power. The amount of power used is configurable in the mod config via `trafficLightCardDrawPerBlock`.

Currently, energy draw is calculated using the *squared* distance between the computer and the traffic light:

$$\text{draw} = \text{trafficLightCardDrawPerBlock} \times \text{distance}^2$$

Default `trafficLightCardDrawPerBlock` is `0.01`.

## Examples

Copy-paste scripts: [OC-Examples](OC-Examples)