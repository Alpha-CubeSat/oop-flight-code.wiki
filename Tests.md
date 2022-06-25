# Nanoracks Tests

## Fault
* Trigger fault by heating temperature sensor outside of normal range.
* Monitor voltage of burn wire mosfet gate pin.
* Ensure fault is reported in Normal Report.

## Low Power
* Ensure CubeSat enters a low power mode when voltage is less than 3.75V.
* Ensure CubeSat exits a low power mode when voltage is greater than 3.9V.
* Monitor voltage of burn wire mosfet gate pin.

## Power off CubeSat
* Monitor voltage of burn wire mosfet gate pin.

## Burn Sequence
* Send command to fire before arm/deployment mode command.
* Send command to arm before deployment mode command.
* Ensure arm command times out if fire command is not received in designated time.

## Command
* Send command with incorrect format.