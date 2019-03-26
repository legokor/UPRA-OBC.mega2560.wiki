# Specification

1. **Provide System Time** (HW timer)
1. **GPS Module Handling**
   1. Read NMEA messages via UART
   1. Configure GPS module via UART
   1. Parse NMEA messages (time, lat, long, altitude, GPS fix)
1. **Measure PCB temperature**
1. **Measure External temperature** (optional)
1. **BUZZER**
1. **UPRA BUS**
   1. **MICL** - CAN based bus for control
       1. Configure CAN controller (SPI)
       1. Build MICL messages
       1. Parse MICL messages
   1. **SICL** - UART based bus for large data and legacy
       1. Build SICL messages
       1. Parse SICL messages
1. **Diagnostics** - UART
   1. Send diagnostic messages
   1. Parse special control commands
   1. Diagnostics Mode
1. **SD Card handling**
   1. Configure SD Card (SPI)
   1. FAT file system
   1. Data log creation
   1. Store and read system configuration
   1. SD Card management via Diagnostics
      1. Download logs
      1. Save Configuration
      1. Clear/Format SD Card
1. **Collect Housekeeping Data**
   1. Parse HK messages on UPRA BUS
   1. Store HK data on SD Card
1. **TCTM Messages**
   1. Identify TC messages from COM
   1. Reroute TC messages to subsystems
   1. Build TM messages to COM
1. **Operation**
   1. INIT MODE
   1. NORMAL MODE
   1. BEACON MODE
   1. SAFE MODE
   1. DIAGNOSTIC MODE

***

[Detailed Specification](https://github.com/legokor/UPRA-OBC.mega2560/wiki/Detailed-Specification)