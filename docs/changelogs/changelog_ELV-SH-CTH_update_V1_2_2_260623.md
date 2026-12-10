## [ELV-SH-CTH_update_V1_2_2_260623.tgz](https://raw.githubusercontent.com/OpenCCU/HMDeviceFirmware/master/ELV/ELV-SH-CTH_update_V1_2_2_260623.tgz)
Required CCU firmware version: &#8805; 3.91.1<br/>
<sub>sha256: d55b46edc51d2aecf86f7f70c9eb252cdc769791bcc9c695ac82044a0a98cb07</sub>

C H A N G E L O G
-----------------

Please note: Only use the firmware file in connection with the current software-version of the CCUx!

Device:      ELV-SH-CTH - ELV-SH-CTH

Company:     eQ-3, Maiburger Str. 29, 26789 Leer, Germany



Version 1.2.2 - 2026-06-23
--------------------------------------------------------------

** Bugfix
   * CH2 and CH3 do not send csc to linkpartner
   * Order of Datacontainer within Statustelegramm at Boot is wrong
   * The Cond_TX_Threshold_HI_LO parameters deviate from the specification

** Improvement
   * Parameter 0x22 LOW_BAT_HYSTERESIS fehlt in der Spec
   * FactoryReset : First Button Duration Takes Over 5200ms



Version 1.2.0 - 2026-04-16
--------------------------------------------------------------

** Bugfix
   * High humidity values not sent
   * Report linkpartner problem is send twice
   * CLONE - After dutycycle no csc is send

** Improvement
   * Reduce of status messages whenever possible



Version 1.0.10 - 2024-08-05
--------------------------------------------------------------

** Bugfix
   * No CSC after send to unreachable linkpartner
   * No report linkpartner problem
   * LED sequence at send command wrong



Version 1.0.8 - 2024-07-15
--------------------------------------------------------------

** Bugfix
   * AppSeqNo wrong in status info as answer for request
   * Sort of status info data container wrong



Version 1.0.6 - 2024-06-26
--------------------------------------------------------------

** Bugfix
   * Die Messung der Temperatur und Luftfeuchtigkeit erfolgt alle 1000 ms.
   * Bedingte Schatbefehle werden bei Temperatur und/oder LuftfeuchtigkeitsverÃ¤nderungen nicht gesendet.



Version 1.0.4 - 2024-06-12
--------------------------------------------------------------

** Bugfix
   * Parameter Liste 0 "CYCLIC_BIDI_INFO_MSG_DISCARD" wird nicht Ã¼bernommen



--- END OF FILE ---
