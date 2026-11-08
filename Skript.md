# Skript

If you have Skript installed, you may use the following:

### Expressions

| Name | Expression | Examples | Since |
| :--- | :--- | :--- | :--- |
| **Vehicle** | `vxv vehicle` | `set {_car} to vxv vehicle with license plate "DF-4J-2R"` | 2.5.1 |
| | `%player%'s driven vxv vehicle` | `set {_car} to player's driven vxv vehicle` | 2.5.1 |
| | `new vxv vehicle with UUID %uuid% and owner %player%` | `set {_car} to new vxv vehicle with UUID "C4UQZJ" and owner player` | 2.5.4 |
| **License Plate** | ~~`{_car}'s license plate`~~ | Deprecated. | 2.5.1–2.5.5 |
| | `vehicle license plate` | `set {_lp} to vehicle license plate of (player's driven vxv vehicle)` | 2.5.6 |
| | | `set {_car}'s vehicle license plate to "RW-2K-7I"` | |
| **Vehicle Type** | `vehicle type` | `set {_type} to {_car}'s vehicle type` | 2.5.4 |
| **Vehicle UUID** | `vehicle UUID` | `set {uuid} to vehicle UUID of (player's driven vxv vehicle)` | 2.5.4 |
| **Vehicle Location** | `vehicle location` | `set {_type} to {_car}'s vehicle location` | 2.5.4 |
| **Owner's name** | `vehicle owner` | `set {_owner} to vehicle owner of (vxv vehicle with license plate "DF-4J-2R")` | 2.5.5 |
| **Vehicle Speed** | `vehicle speed` | `set {_licensePlate} to vehicle speed of (player's driven vxv vehicle)` | 2.5.5 |
| | | `add 0.5 to vehicle speed of (player's driven vxv vehicle)` | 2.5.6 |
| | | `set vxv vehicle speed of {_helicopter} to 3` | 2.5.6 |
| **Rotation Speed** | `vehicle rotation speed` | similar to vehicle speed | 2.5.6 |
| **Vehicle Health** | `vehicle health` | `set {_currentHealth} to {_car}'s vehicle health` | 2.5.6 |
| | | `set vehicle health of {_car} to 100` | |
| | | `remove 55.5 from {_car}'s vehicle health` / `add 0.5 to {_car}'s vehicle health` | |
| **Current Fuel** | `vehicle fuel level` | `set {_fuel} to {_car}'s vehicle fuel level` | 2.5.6 |
| | | `set vehicle fuel level of {_car} to 96` | |
| | | `remove 10 from {_car}'s vehicle fuel level` / `add 30 to ...` | |
| **Fuel Usage** | `vehicle fuel usage` | `set {_usage} to {_car}'s vehicle fuel usage` | 2.5.6 |
| | | `set vehicle fuel usage of {_car} to 0.5` | |

### Effects

| Name | Examples | Since |
| :--- | :--- | :--- |
| **Give vehicle** | `give vxv vehicle {_boat} to player`<br>`give {_player} vxv vehicle with license plate "DF-4J-2R"` | 2.5.1 |
| **Spawn vehicle** | `spawn vxv vehicle {_car} at location {_loc}`<br>`spawn vxv vehicle with license plate "DF-4J-2R" at {_loc}` | 2.5.1 |
| **Despawn vehicle** | `despawn vxv vehicle {_car}` | 2.5.4 |
| **Delete vehicle** | `delete vxv vehicle {_car}` | 2.5.4 |
| **Mount vehicle** | `make player mount vxv vehicle {_car}` | 2.5.4 |
| **Teleport vehicle** | `teleport vxv vehicle {_car} to location {_loc}` | 2.5.4 |
| ~~**Edit license plate**~~ | ~~`edit license plate of a vxv vehicle {_car} to "DF-4J-2R"`~~ (Deprecated from 2.5.6, use expression instead) | 2.5.4–2.5.5 |
| **Add rider/member** | `add {_player} as a rider of the vehicle {_car}`<br>`add player {_offlinePlayer} as a member to vxv vehicle {_car}` | 2.5.5 |
| **Remove rider/member** | `remove {_player} as a rider of the vehicle {_car}`<br>`remove player {_offlinePlayer} as a member from vxv vehicle {_car}` | 2.5.5 |
| **Block/Unblock braking** | `block vehicle breaking of vxv vehicle {_car}`<br>`unblock vehicle breaking of license plate "MT-12-34"` | 2.5.6 |
| **Block/Unblock friction** | `block vehicle friction of {_car}`<br>`unblock vehicle friction of license "MT-12-34"` | 2.5.6 |

> [!WARNING]
> Up to 2.5.5, any object could be given as a parameter to any effect – if it wasn't a vehicle, a warning message was sent to console.
>
> Since 2.5.6, Vehicle type has been added and effects strictly only allow vehicles to be used as parameters. This will foolproof your code so it does not break, but may initially result in some errors while reloading skripts.

### Events

| Name | Expression | Parameters | Since |
| :--- | :--- | :--- | :--- |
| **Horn Use** | `on horn use:` | `event-player` (driver)<br>`event-text` (license plate) | 2.5.1 |
| **Tank Shoot** | `on tank shoot:` | `event-player` (driver)<br>`event-text` (license plate) | 2.5.1 |
| **Trunk Open** | `on vehicle trunk open:` | `event-player`<br>`event-text` (license plate) | 2.5.1 |
| **Vehicle Enter** | `on vxv vehicle enter:` | `event-player`<br>`event-text` (license plate) | 2.5.1 |
| **Vehicle Leave** | `on vxv vehicle leave:` | `event-player`<br>`event-text` (license plate) | 2.5.1 |
| **Vehicle Pick Up** | `on vehicle pick up:` | `event-player`<br>`event-text` (license plate) | 2.5.1 |
| **Vehicle Place** | `on vehicle place:` | `event-player`<br>`event-text` (license plate)<br>`event-location` (placement loc.) | 2.5.1 |
| **Voucher Use** | `on vehicle voucher use:` | `event-player`<br>`event-text` (uuid) | 2.5.1 |
| **Region Enter** | `on vehicle region enter:` | `event-player` (driver)<br>`event-text` (entered region) | 2.5.1 |
| **Region Leave** | `on vehicle region leave:` | `event-player` (driver)<br>`event-text` (left region) | 2.5.1 |

### Conditions

| Name | Examples | Since |
| :--- | :--- | :--- |
| ~~**isVehicle**~~ | ~~`if {_object} is (not) an vxv vehicle:`~~ (Deprecated) | 2.5.5–2.5.5 |
| **isOccupied** | `if the vehicle {_car} is (not) occupied:` | 2.5.5 |
| **isOwner** | `if player is (not) the vehicle owner of {_car}:` | 2.5.5 |
| **isRider** | `if player is (not) a vehicle rider of {_car}:` | 2.5.5 |
| **canRide** (= owner OR rider) | `if {_p} can/cannot ride [vxv] vehicle {_car}:` | 2.5.5 |
| **isDrivingVehicle** | `if player {_p} is (not) driving an vxv vehicle` | 2.5.6 |
| **isInsideVehicle** | `if player is (not) inside vxv vehicle:`<br>`if player {_p} is (not) seated in an vxv vehicle:` | 2.5.6 |
| **isBrakingBlocked** | `if vxv vehicle breaking of vehicle {_car} is (not) blocked:`<br>`if vehicle breaking of license plate "MT-12-34" is (not) blocked:` | 2.5.6 |
| **isFrictionBlocked** | `if vxv vehicle friction of vehicle {_car} is (not) blocked:`<br>`if vehicle friction of license plate "MT-12-34" is (not) blocked:` | 2.5.6 |