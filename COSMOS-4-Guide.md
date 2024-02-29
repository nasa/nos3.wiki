_Note, this information is out of date, and only applies to older versions of NOS3_

## Running COSMOS

Once NOS3 is launched, the cFS flight software and the COSMOS _NOS3 Launcher_ will start.

![NOS3 COSMOS Launcher](https://raw.githubusercontent.com/wiki/nasa/nos3/img/NOS3-COSMOS-Launcher.png)

COSMOS may command cFS to send telemetry back to COSMOS by:

1. From the _NOS3 Launcher_, open the COSMOS _Command and Telemetry Server_ and enter:
  1. --config `nos3_cmd_tlm_server.txt`
  2. --system `nos3_system.txt`
  3. For the _MISSION_INT_ interface, the _Connected?_ attribute should read `true`
    ![COSMOS Command and Telemetry Server](https://raw.githubusercontent.com/wiki/nasa/nos3/img/COSMOS-CNT-Server.png)
2. From the _NOS3 Launcher_, open the COSMOS _Command Sender_ under _Commanding and Scripting_ and enter:
  1. In the _Command Sender Options_ Window: --system `nos3_system.txt`
  2. In the _Command Sender_ Window, select _Target_ to be `CFS`
  3. Select _Command_ to be `TO_ENABLE_OUTPUT_CC`
  4. Click `Send`
    ![COSMOS Command Sender, Enabling Telemetry](https://raw.githubusercontent.com/wiki/nasa/nos3/img/Command-Sender.png)
3. Notice under the _COSMOS Command and Telemetry Server_ Window that the following data fields update:
  1. `Bytes Tx` and `Cmd Pkts` should change from 0 to a positive number
  2. `Bytes Rx` and `Tlm Pkts` should start counting up as telemetry is received
    ![COSMOS C&T Server, Bytes Transmitted and Received](https://raw.githubusercontent.com/wiki/nasa/nos3/img/COSMOS-CNT-BytesRx.png)
4. From the _NOS3 Launcher_, open the COSMOS _Packet Viewer_ under _Telemetry_
  1. In the _Packet Viewer Options_ Window: --system `nos3_system.txt`
  2. In the _Packet Viewer_ Window, select _Target_ to be `CFS`
  3. Select _Packet_ to be `CFE_EVS_PACKET`
  4. Scroll to see the _MESSAGE_ field live updates (line 16)
  5. Telemetry packets may be viewed for other apps, once they are commanded to send telemetry
  6. Application telemetry fields which are stale are displayed in fuscia
    ![COSMOS Packet Viewer, CFEEVSPACKET](https://raw.githubusercontent.com/wiki/nasa/nos3/img/COSMOS-PacketViewer.png)
