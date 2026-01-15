# bluetooth-tools

Linux command line tools that can headlessly manage pairing and connecting to Bluetooth devices.

## install

You can run `./install` to set up the bluetooth-autopair, ready to pair a device, and bluetooth-autoconnect running as a systemd service.

The script currently only supports debian systems.

Alternatively, follow the instructions below

## bluetooth-autopair

A command line utility that automatically pairs and trusts bluetooth devices given the address of the Bluetooth device.

### Installation

* Use your package manager to install the required packages, e.g., `sudo apt-get install python3 python3-pydbus python3-gi bluez`
* Copy the `com.codeweirdo.bluetooth.autopair.conf` file to `/etc/dbus-1/system.d/`
* Restart dbus with `sudo systemctl restart dbus`
* Copy the `bluetooth-autopair` script to `/usr/bin`

### Usage

Usage: bluetooth-autopair [-h] [--timeout TIMEOUT] [--pin PIN] address

Headless Bluetooth Pairing Utility

positional arguments:
  address            MAC address of the device (XX:XX:XX:XX:XX:XX)

options:
  -h, --help         show this help message and exit
  --timeout TIMEOUT  Scanning time in seconds (default: 10)
  --pin PIN          Pairing PIN or Passkey (default: 0000)

Simply run the script with the address of device you want to pair with

```sh
$ sudo bluetooth-autopair XX:XX:XX:XX:XX:XX
Targeting device path: /org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX
Scaning for device: /org/bluez/hci0/dev_XX_XX_XX_XX_XX_XX
Found device: DEVICE NAME (XX:XX:XX:XX:XX:XX)
Paired successfully.
Trusted successfully.
```

## bluetooth-autoconnect

A daemon that will try to reconnect to disconnected (previously paired and trusted) Bluetooth devices. This is meant to be run as a Linux service.

### Installation

* Use your package manager to install the required packages, e.g., `sudo apt-get install python3 python3-pydbus python3-gi bluez`
* Copy the `bluetooth-autoconnect` script to `/usr/bin`
* Copy the `bluetooth-autoconnect.service` service to `/etc/systemd/system`
* Run `systemctl daemon-reload` to load the service
* Run `systemctl enable bluetooth-autoconnect` to enable the service
* Run `systemctl start bluetooth-autoconnect` to start the service

## License

MIT License

Copyright (c) 2026 Nicholas Prozesky