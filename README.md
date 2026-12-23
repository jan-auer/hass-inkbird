# INKBIRD for Home Assistant, with brief IAM-T1 reads

A copy of Home Assistant's built-in INKBIRD integration that reads the
**IAM-T1** air-quality monitor with a short Bluetooth connection every few
minutes, instead of keeping it connected all the time.

## Why

The IAM-T1 only sends its readings to a connected client, so the built-in
integration keeps it connected around the clock. Through an ESPHome Bluetooth
proxy that empties its two AA batteries in about 50 days, while INKBIRD rates
them for 18 months or more. This version connects briefly, asks for the
current reading, and disconnects. It reads once per measurement, and the
IAM-T1 gets a **Sampling interval** setting (1, 2, 5 or 10 minutes) to choose
how often the sensor measures, and a **CO2 calibration** setting for the offset
it adds to its CO2 readings.

Everything else is the built-in integration unchanged: same name, same
devices and entities, same setup. Other INKBIRD models behave exactly as
before.

The change is in the bundled `inkbird-ble` library, on the `iam-t1-poll`
branch of [jan-auer/inkbird-ble](https://github.com/jan-auer/inkbird-ble/tree/iam-t1-poll),
meant to go upstream. Once Home Assistant ships it, remove this repository.

## Install

Add this repository to the Marketplace as a custom integration repository,
install it, confirm that it replaces the built-in INKBIRD integration, and
restart Home Assistant. Existing INKBIRD devices and their history stay as
they are.

Home Assistant warns at every start that a custom integration replaces a
built-in one; that is expected.

## Going back to the built-in integration

Remove it in the Marketplace and restart Home Assistant. The built-in
integration takes over the same devices and entities.

## Contents

- `custom_components/inkbird/`: Home Assistant 2026.12.2's `inkbird`
  integration (Apache-2.0, see `LICENSE.md`).
- `custom_components/inkbird/inkbird_ble/`: the `inkbird-ble` library
  (MIT, see its `LICENSE`), 1.7.1 plus the IAM-T1 change.
