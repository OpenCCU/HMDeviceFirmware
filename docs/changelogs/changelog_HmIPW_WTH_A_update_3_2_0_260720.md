## [HmIPW_WTH_A_update_3_2_0_260720.tgz](https://raw.githubusercontent.com/OpenCCU/HMDeviceFirmware/master/HmIPW/HmIPW_WTH_A_update_3_2_0_260720.tgz)
Required CCU firmware version: &#8805; 3.81.5<br/>
<sub>sha256: 8ff3fb098bc1d18af163da032b054fa42d471fb7a0e48333ae9690395fc61384</sub>

C H A N G E L O G
-----------------

Please note: Only use the firmware file in connection with the current software-version
of the CCUx!

Device: HmIPW-WTH-A - Homematic IP Wired Wall Thermostat with Humidity Sensor

Company: eQ-3, Maiburger Str. 29, 26789 Leer, Germany


Version 3.2.0 - 2026-04-20
--------------------------------------------------------------
Version
  Application:      3.2.0
  Bootloader:       1.14.0
  BootloaderWired:  1.6.0
  Library:          1.94.0

** Bugfix
   * In connection with a switching actuator, the device sends target level 0 in the
     "On" state (30.5).
   * After a communication fault between the wall thermostat and FAL has been rectified,
     the antenna symbol was continues flashing.
   * The hygrostat mode (2-point control with actuator) was operates in cooling mode
	 inverted.
   * The antenna symbol continued to flash even though radio communication with the
     floor heating controller had been restored.

** Inprovement
   * Extension of the Heating Controller Mode frame to include the information
	 Heating/Cooling.
	 If a communication failure prevents the wall thermostat from being informed about a
	 heating/cooling mode change, the floor heating controller can use the additional
	 information in the Heating Controller Mode frame to check whether the devices are
	 synchronized in terms of mode. If not, the floor heating controller will inform the
	 wall thermostat again.


Version 3.0.2 - 2024-04-08
--------------------------------------------------------------

** Bugfix
   * Symbol display for heating / cooling is missing if an actuator link exists.
      With the new FW version it is now possible to operate the two-point control
      depending on the operating mode (heating / cooling). Here, the symbol should also
      be shown on the display accordingly.
   * The Encoder-Button response without backlight "Off", only worked every second time.
   * The "Heating Controller Mode" frame was sent several times.
      The "Heating Controller Mode" telegram was sent cyclically to each channel of the
      FAL. It is sufficient if the telegram is sent to the FAL only once.
   * Boosttime was set in Party-Status-Info-Frame even if boost was not active.
   * Boot flag is reset prematurely.
      If a time info request is sent after a restart, the boot flag must not be missing
      in the regular status frame. If no response is sent from the access point to the
      time info request after a restart, the boot flag must not be reset in the status
      until the status frame has been acknowledged.
   * The device send no DEC telegram to link partners if a new link partner was
      previously added or removed.
   *  Instead of a conditional switch command the device should send a level command to
      linked switch actuators. This allows the actuator to be deactivated directly by
      the wall thermostat
   * Emergency shutdown at 30°C during cooling.
      Cooling is also active when the set temperature is greater than 30.0°C
   * Hysteresis for 2-point control with switching actuator does not work as specified.
      The hysteresis was not evaluated correctly for the humidity. The resolution
      should be 1%. However, it actually had a resolution of 2%.

** Improvement
   * The automatic switchover from manu-mode to auto-mode after a restart following
     receipt of the first time-info telegram should be deactivated.
   * The "Heating Controller Mode" frame was sent several times.
      The "Heating Controller Mode" telegram was sent cyclically to each channel of the
      FAL. It is sufficient if the telegram is sent to the FAL only once.
   * Instead of a conditional switch command the device should send a level command to
     linked switch actuators. This allows the actuator to be deactivated directly by the
     wall thermostat.
   * The cooling profile factory setting is set to 28°C.

** New Feature
    * Implementation of the "Heating controller 2 bit field" parameter in list 1 for
      channel 5
       The parameter values COOLING_ENABLE and HEATING_ENABLE were added for channel 5
       (Actuator link partner). This makes it possible to deactivate cooling or heating
       in the respective mode.


Version 2.8.010 - 2023-03-17
--------------------------------------------------------------

** First release


--- END OF FILE ---