The connection between the Mobile nodes and the base node will be done using BLE. Both mobile nodes will advertise their accelerometer and gyroscope data, and then the base node will filter for these devices and collect the data. This advertising data will be update at 30Hz (default for Zephyr). This should be quick enough for our uses as the user should not change activity at a rate faster than this.

This will then be processed using python and uploaded using MQTT to a TagoIO dashboard.

## Packet Structure
<html><body>
<!--StartFragment-->

1 | 2 | 3 | 4 | 5 | 6 | 7
-- | -- | -- | -- | -- | -- | --
Thingy:52 Node ID | X_accel | Y_accel | Z_accel | X_gyro | Y_gyro | Z_gyro

<!--EndFragment-->
</body>
</html>

# Message Protocol Diagram
![SmartSelect_20230511_230049_Samsung Notes](https://github.com/ethanvdv/Volsung-Obsidian/assets/70505118/895e68da-4871-48cd-b8a2-14638cc1118d)

  