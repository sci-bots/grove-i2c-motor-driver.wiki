These notes describe the process to configure the latest ESP32 pump driver.

1. Set up Conda environment according to [here][conda-env], which includes
   required firmwares, host Python and MicroPython packages.
1. Install MicroPython development tools according to [here][micropython-tools].
1. Flash the [atmega8.hex][atmega8] file from the [releases page][releases] of
   the [`base-node` GitHub repository][base-node] to each Grove I2C motor
   driver board using the ISP header.
     - Firmware is also available at `%CONDA_PREFIX%\share\platformio\bin\base-node\atmega8\firmware.hex`
1. Follow the instructions below (taken from [here][micropython-flash]) to push
   the MicroPython libraries `lib` directory, the `app` directory, and the
   `boot.py` file to the ESP 32 using the `mpy-repl-tool` package:
   ```sh
   # Bootstrap with code
   python -m there ls
   # Copy files to `build` directory.
   Copy-Item -Recurse .\app\* -Destination build\app
   Copy-Item -Recurse .\lib\* -Destination build\lib
   # Add Sci-Bots Conda-packaged MicroPython libraries.
   cmd /C robocopy "$env:CONDA_PREFIX/share/platformio/micropython-lib" build/lib /s
   copy boot.py build
   python -m there push -r build /
   ```
1. Plug each Grove I2C motor driver board into the M5Core one at a time and
   execute the [initialize function][initialize-function] to set the respective I2C address,
   default pin modes and states, and optionally a UUID field.
     - Note that the UUID field is slightly glitchy on the atmega8, where it
       seems, every other bite is written as zero. However, this should still
       be sufficient to uniquely identify a given board.
     - Example (to execute on ESP32 MicroPython environment, see [here][1] for
       the configuration fields that may be passed to
       `grove_i2c_motor.initialize()`):
     ```
    import grove_i2c_motor as gm

    grove_motor = gm.BaseDriver(i2c, addr=70)
    gm.initialize(grove_motor, i2c_address=<new address>)
    gc.collect()
     ```
1. Launch the pump UI Jupiter notebook.
1. Modify the list of pumps and valves to indicate the appropriate I2C address,
   and output pin for each pump and valve.


## See also

 - [Honeywell SSC Series][honeywell] MicroPython driver, with [usage
   example][honeywell-example]


[atmega8]: https://github.com/sci-bots/base-node/releases/download/v0.16.1/atmega8.hex
[releases]: https://github.com/sci-bots/base-node/releases/tag/v0.16.1
[base-node]: https://github.com/sci-bots/base-node
[conda-env]: https://github.com/sci-bots/esp32-pump-driver#create-conda-ui-development-environment
[micropython-tools]: https://github.com/sci-bots/esp32-pump-driver#install-requirements
[micropython-flash]: https://github.com/sci-bots/esp32-pump-driver#flash-micropython-to-esp32-board
[honeywell-example]: https://github.com/sci-bots/honeywell-ssc#usage
[honeywell]: https://github.com/sci-bots/honeywell-ssc
[grove-i2c-motor-init]: https://github.com/sci-bots/grove-i2c-motor-driver/blob/357523db1994326d9fa916fe6bf55c2b3b3dfe5a/micropython-src/grove_i2c_motor/__init__.py#L10-L42
[1]: https://github.com/sci-bots/base-node/blob/14a7fab44a5551d93812b163ca9cc29db4087b3d/micropython-src/base_node/__init__.py#L102
[initialize-function]: https://github.com/sci-bots/grove-i2c-motor-driver/blob/4f73a499c2299bc9e74796ef0b04913818b3e6fd/micropython-src/grove_i2c_motor/__init__.py#L10-L42