### Sony Alpha 7 V (`ILCE-7M5`) Firmware Analysis (`CXD90201` / BIONZ XR2)

Static analysis of the decrypted **Sony Alpha 7 V (`ILCE-7M5`)** firmware (`Ver. 2.00`, `CXD90201` / 5th-gen BIONZ XR2 SoC, decrypted via `CXD90201_k0`) reveals a unified cross-line application codebase shared between Alpha bodies and upcoming Cinema Line models (such as FX5 / FX6 II).

#### 1. Native Hardware Codec Engine (`BO_ID_CODEC_XOCN` & Dual `MCODEC`)
Unlike 4th-gen `CXD90057` bodies (where internal X-OCN RAW required an external Xilinx Zynq FPGA coprocessor, as seen in BURANO `MPC-2610`), the 5th-gen **`CXD90201`** SoC integrates native X-OCN and dual media codec pipelines directly on-chip:
* **Dual Hardware Codecs (`AdjChkConfig.so` / `libInfraAvbbc.so`):** Exposes two independent hardware codec blocks (`MCODEC_0` and `MCODEC_1`).
* **New Light X-OCN Profiles (`appFw.so` & `scenario/AVBB_SCN_START_VIDEO.so`):**
  * `BO_ID_CODEC_XOCN`
  * `SELECT_CODEC_X_OCN_LT` (standard X-OCN Light)
  * `SELECT_CODEC_X_OCN_LL1` & `SELECT_CODEC_X_OCN_LL2` (newly introduced ultra-light 16-bit RAW tiers designed for CFexpress Type A bandwidth)
* **Pro Broadcast & Audio Formats (`appFw.so` / `libmpr.so`):**
  * `CODEC_CATEGORY_XAVC_MXF` & `CODEC_CATEGORY_XAVC_MPEG_HD_MXF`
  * `SELECT_CODEC_XAVC_I` / `SELECT_CODEC_XAVC_L` / `SELECT_CODEC_MPEG_HD_422`
  * `8K420HL`, `PRORES` references, and legacy studio HDCAM SR (`SSTP`) 10/12-bit `4:4:4` RGB / DCI XYZ profiles (`P_HQ_2048_1080_444RGB12`, `P_HQ_2048_1080_444XYZ`) in `libmpr.so`
  * `IS_RECORD_32BIT_FLOAT_WAV_REC_ENABLE` (32-bit float audio recording support)
* **Still X-OCN Compression (`appFw.so`):** High-speed lossless compressed RAW still modes map to the X-OCN engine internally (`STILL_RAW_FORMAT_XOCN`, `STILL_XOCN_CONT_SHOOTING`, `STILL_XOCN_HQ`).

#### 2. Hidden Open Gate & Cinema Sensor Scan Modes (`appFw.so`)
The sensor scan mode table in `appFw.so` includes full-sensor 3:2 Open Gate and cinema crop modes alongside standard 16:9 modes:
* **`IMAGER_SCANMODE_FF_5K_3_2`** — Full-Frame 3:2 Open Gate readout
* `IMAGER_SCANMODE_FF_5K_17_9` & `IMAGER_SCANMODE_FF_5K_16_9`
* `IMAGER_SCANMODE_FF_CROP_4_5K_17_9` & `IMAGER_SCANMODE_FF_CROP_4_5K_16_9`
* `IMAGER_SCANMODE_FF_CROP_3_8K_16_9`
* `IMAGER_SCANMODE_S35_3_2K_16_9`
* Cinema Line quick-menu tabs (`QUICK_MENU_LAST_TAB_PROJECT`, `QUICK_MENU_LAST_TAB_TC_MEDIA`, `QUICK_MENU_LAST_TAB_AUDIO`, `QUICK_MENU_LAST_TAB_MONITORING`) and `BKID_APP_EXTERN_ASPECT_RATIO_PROCAM`.

#### 3. Hidden Cinema Monitoring Tools (`appFw.so`)
`appFw.so` contains full Cinema Line monitoring and exposure features disabled via model feature flags on `ILCE-7M5`:
* **Customizable False Color:** Supports both preset and manual IRE threshold levels (`FALSE_COLOR_LEVEL_MANUAL`, `FALSE_COLOR_LEVEL_PRESET`), on-screen color scale (`FALSE_COLOR_COLOR_SCALE_ENABLE`), and individual toggles for 8 color bands (`BLUE`, `CYAN`, `GREEN`, `LIGHT_BLUE`, `LIGHT_PINK`, `ORANGE`, `PINK`, `PURPLE`).
* **Anamorphic De-squeeze:** `1.3x` and `2.0x` de-squeeze (`EXTERN_VAL_DE_SQUEEZE_DISP_1_3X`, `2_0X`) independently configurable for the LCD monitor (`EXTERN_DE_SQUEEZE_LCD_MONITOR_ON`) and HDMI output (`DE_SQUEEZE_DISP_HDMI_ON`).
* **Shutter Angle & Pro Timecode:** Degree-based shutter angle control (`BKID_APP_SETTING_SHUTTER_ANGLE`) and full timecode generator modes (`FREERUN`/`RECRUN`, `PRESET`/`REGEN`/`CLOCK`, `DF`/`NDF`).

#### 4. Low-Level Sensor Driver Findings (`libsencore.so` / `libInfraAvbbc.so`)
While `appFw.so` and `scenario/*.so` include the high-level UI/state definitions for `X-OCN` (`LL1`/`LL2`/`LT`) and `IMAGER_SCANMODE_FF_5K_3_2`, scanning the low-level sensor and dataflow libraries (**`libsencore.so`**, **`libInfraAvbbc.so`**, **`dataflowInfraFramework.so`**) confirms that **no `XOCN` or `5K 3:2` Open Gate sensor readout/timing tables are compiled into the `ILCE-7M5` sensor driver**.
* Consequently, internal X-OCN RAW recording and 5K 3:2 Open Gate cannot be enabled on `ILCE-7M5` via a simple `appFw.so` menu flag patch alone, as the underlying sensor register tables are specific to Cinema Line hardware.
* Software-level overlay tools in `appFw.so` (such as False Color or Anamorphic De-squeeze) do not depend on sensor readout timing tables and are much better candidates for future UI/flag research.

#### 5. USB Service Mode Architecture (`Senser v2` / `libsencore.so` / `libJiritsu.so`)
Analysis of the USB service stack (`PID=0x336`, `Senser v2`) explains why initial handshake succeeds (`Auth OK!!`) while privileged memory commands (`readMemory`, `HASP`, `Backup`) are rejected on `CXD90201`:
* **Core Service Daemon (`/bin/sen.elf` & `/lib/libsencore.so`):** Handles incoming USB service packets (`ParseCheck(SenserPacket const*)`, `SendResponse(SenserPacket*, PacketData*)`, `RECV_SENSER_PACKET`, `SEND_SENSER_PACKET`) and mode switching (`CUsbSvc::check_forced_senser_mode()` in `libInfraUsbCmn.so`).
* **Command Dispatcher (`/lib/libJiritsu.so`):** Executes parsed service commands via `Jiritsu::CParserControl::ExecuteSenserCommand(OsalPacket*, ...)`.
* **Privilege Tiers (`JET_AUTHENTICATION` & `IB_AUTH`):** While basic session handshake (`COMPLETE_AUTHENTICATION`) passes, privileged operations (`Read_Hasp`, `Regist_HaspId`, `Reset_Hasp`, and direct RAM access) are gated behind `JET_AUTHENTICATION` / `IB_AUTH` checks backed by TrustZone (`libsecvlt.so` / `libteec.so`).
