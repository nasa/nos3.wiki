NOS3 provides a baseline set of generic components in order to provide an example reference mission on which to build and develop additional tools and technologies.

## Component Information
High level reference information has been compiled for the various components.
Note that it is assumed telemetry messages are also within range without the 0x1XXX indicating a command.
* Attitude Determination and Control System (ADCS)
  - Protocol(s): N/A
  - MSGID range: 0x1940 - 0x194F
  - Perf_ID Range:
* Camera - Arducam
  - Protocol(s): I2C and SPI
  - MSGID range: 0x18C8 - 0x18CA
  - Perf_ID range: 
* CCSDS File Delivery Protocol
  - Protocol(s): CFDP and UDP
  - MSGID range: 
  - Perf_ID Range: 
* Coarse Sun Sensors (CSS)
  - Protocol(s): I2C
  - MSGID range: 0x1910 - 0x1911
  - Perf_ID range: 
* CryptoLib
  - Protocol(s): N/A
  - MSGID range: 0x1915 - 0x1916
  - Perf_ID range: 
* Electrical Power System (EPS)
  - Protocol(s): I2C
  - MSGID range: 0x191A - 0x191B
  - Perf_ID range:
* Fine Sun Sensors (FSS)
  - Protocol(s): SPI
  - MSGID range: 0x1920 - 0x1921
  - Perf_ID range:
* Global Positioning System (GPS) - Novatel OEM615
  - Protocol(s): streaming UART
  - MSGID range: 0x1870 - 0x1871
  - Perf_ID range:
* Inertial Measurement Unit (IMU)
  - Protocol(s): CAN
  - MSGID range: 0x1925 - 0x1926
  - Perf_ID range: 
* Magnetometer
  - Protocol(s): SPI
  - MSGID range: 0x192A - 0x192B
  - Perf_ID range:
* Radio
  - Protocol(s): Sockets
  - MSGID range: 0x1930 - 0x1931
  - Perf_ID range: 
* Reaction Wheel
  - Protocol(s): UART
  - MSGID range: 0x1992 - 0x1993
  - Perf_ID range: 
* Sample
  - Protocol(s): UART
  - MSGID range: 0x18FA - 0x18FB
  - Perf_ID range: 
* Star Tracker
  - Protocol(s): SpaceWire
  - MSGID range: 0x1935 - 0x1936
  - Perf_ID range: 
* Torquers
  - Protocol(s): PWM via HWLIB's TRQ commands
  - MSGID range: 0x193A - 0x193B
  - Perf_ID range:

