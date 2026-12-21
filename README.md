# Sony Alpha 7 V (ILCE-7M5) Firmware Analysis — CXD90201 / BIONZ XR2

## Overview

Static analysis of the decrypted Sony Alpha 7 V (ILCE-7M5) firmware (Ver. 2.00, CXD90201 / 5th-gen BIONZ XR2 SoC, decrypted via `CXD90201_k0`) reveals a unified cross-line application codebase shared between Alpha bodies and upcoming Cinema Line models (such as FX5 / FX6 II).

---

## 1. Native Hardware Codec Engine (BO_ID_CODEC_XOCN & Dual MCODEC)

Unlike 4th-gen CXD90057 bodies — where internal X-OCN RAW required an external Xilinx Zynq FPGA coprocessor, as seen in BURANO MPC-2610 — the 5th-gen CXD90201 SoC integrates native X-OCN and dual media codec pipelines directly on-chip:

- **Dual Hardware Codecs** (`AdjChkConfig.so` / `libInfraAvbbc.so`): exposes two independent hardware codec blocks (`MCODEC_0` and `MCODEC_1`).
- **New Light X-OCN Profiles** (`appFw.so` & `scenario/AVBB_SCN_START_VIDEO.so`):
  - `BO_ID_CODEC_XOCN`
  - `SELECT_CODEC_X_OCN_LT` (standard X-OCN Light)
  - `SELECT_CODEC_X_OCN_LL1` & `SELECT_CODEC_X_OCN_LL2` (newly introduced ultra-light 16-bit RAW tiers designed for CFexpress Type A bandwidth)
- **Pro Broadcast & Audio Formats** (`appFw.so` / `libmpr.so`):
  - `CODEC_CATEGORY_XAVC_MXF` & `CODEC_CATEGORY_XAVC_MPEG_HD_MXF`
  - `SELECT_CODEC_XAVC_I` / `SELECT_CODEC_XAVC_L` / `SELECT_CODEC_MPEG_HD_422`
  - `8K420HL`, ProRes references, and legacy studio HDCAM SR (SSTP) 10/12-bit 4:4:4 RGB / DCI XYZ profiles (`P_HQ_2048_1080_444RGB12`, `P_HQ_2048_1080_444XYZ`) in `libmpr.so`
  - `IS_RECORD_32BIT_FLOAT_WAV_REC_ENABLE` (32-bit float audio recording support)
- **Still X-OCN Compression** (`appFw.so`): high-speed lossless compressed RAW still modes map to the X-OCN engine internally (`STILL_RAW_FORMAT_XOCN`, `STILL_XOCN_CONT_SHOOTING`, `STILL_XOCN_HQ`).

---

## 2. Hidden Open Gate & Cinema Sensor Scan Modes (`appFw.so`)

The sensor scan mode table in `appFw.so` includes full-sensor 3:2 Open Gate and cinema crop modes alongside standard 16:9 modes:

- `IMAGER_SCANMODE_FF_5K_3_2` — Full-Frame 3:2 Open Gate readout
- `IMAGER_SCANMODE_FF_5K_17_9` & `IMAGER_SCANMODE_FF_5K_16_9`
- `IMAGER_SCANMODE_FF_CROP_4_5K_17_9` & `IMAGER_SCANMODE_FF_CROP_4_5K_16_9`
- `IMAGER_SCANMODE_FF_CROP_3_8K_16_9`
- `IMAGER_SCANMODE_S35_3_2K_16_9`

Also present are Cinema Line quick-menu tabs (`QUICK_MENU_LAST_TAB_PROJECT`, `QUICK_MENU_LAST_TAB_TC_MEDIA`, `QUICK_MENU_LAST_TAB_AUDIO`, `QUICK_MENU_LAST_TAB_MONITORING`) and `BKID_APP_EXTERN_ASPECT_RATIO_PROCAM`.

---

## 3. Hidden Cinema Monitoring Tools (`appFw.so`)

`appFw.so` contains full Cinema Line monitoring and exposure features that are disabled via model feature flags on the ILCE-7M5:

- **Customizable False Color**: supports both preset and manual IRE threshold levels (`FALSE_COLOR_LEVEL_MANUAL`, `FALSE_COLOR_LEVEL_PRESET`), on-screen color scale (`FALSE_COLOR_COLOR_SCALE_ENABLE`), and individual toggles for 8 color bands (BLUE, CYAN, GREEN, LIGHT_BLUE, LIGHT_PINK, ORANGE, PINK, PURPLE).
- **Anamorphic De-squeeze**: 1.3× and 2.0× de-squeeze (`EXTERN_VAL_DE_SQUEEZE_DISP_1_3X`, `2_0X`) independently configurable for the LCD monitor (`EXTERN_DE_SQUEEZE_LCD_MONITOR_ON`) and HDMI output (`DE_SQUEEZE_DISP_HDMI_ON`).
- **Shutter Angle & Pro Timecode**: degree-based shutter angle control (`BKID_APP_SETTING_SHUTTER_ANGLE`) and full timecode generator modes (FREERUN/RECRUN, PRESET/REGEN/CLOCK, DF/NDF).

---

## 4. Low-Level Sensor Driver Findings (`libsencore.so` / `libInfraAvbbc.so`)

While `appFw.so` and `scenario/*.so` include the high-level UI/state definitions for X-OCN (LL1/LL2/LT) and `IMAGER_SCANMODE_FF_5K_3_2`, scanning the low-level sensor and dataflow libraries (`libsencore.so`, `libInfraAvbbc.so`, `dataflowInfraFramework.so`) confirms that **no X-OCN or 5K 3:2 Open Gate sensor readout/timing tables are compiled into the ILCE-7M5 sensor driver**.

Consequently, internal X-OCN RAW recording and 5K 3:2 Open Gate **cannot** be enabled on the ILCE-7M5 via a simple `appFw.so` menu flag patch alone, as the underlying sensor register tables are specific to Cinema Line hardware.

Software-level overlay tools in `appFw.so` — such as False Color or Anamorphic De-squeeze — do not depend on sensor readout timing tables and are therefore much better candidates for future UI/flag research.

---

## 5. USB Service Mode Architecture (Senser v2 / `libsencore.so` / `libJiritsu.so`)

Analysis of the USB service stack (PID=`0x336`, Senser v2) explains why the initial handshake succeeds (`Auth OK!!`) while privileged memory commands (`readMemory`, `HASP`, `Backup`) are rejected on CXD90201:

- **Core Service Daemon** (`/bin/sen.elf` & `/lib/libsencore.so`): handles incoming USB service packets (`ParseCheck(SenserPacket const*)`, `SendResponse(SenserPacket*, PacketData*)`, `RECV_SENSER_PACKET`, `SEND_SENSER_PACKET`) and mode switching (`CUsbSvc::check_forced_senser_mode()` in `libInfraUsbCmn.so`).
- **Command Dispatcher** (`/lib/libJiritsu.so`): executes parsed service commands via `Jiritsu::CParserControl::ExecuteSenserCommand(OsalPacket*, ...)`.
- **Privilege Tiers** (`JET_AUTHENTICATION` & `IB_AUTH`): while the basic session handshake (`COMPLETE_AUTHENTICATION`) passes, privileged operations (`Read_Hasp`, `Regist_HaspId`, `Reset_Hasp`, and direct RAM access) are gated behind `JET_AUTHENTICATION` / `IB_AUTH` checks backed by TrustZone (`libsecvlt.so` / `libteec.so`).

---

## 6. Linux Kernel OSS & TrustZone Storage Architecture (`cemmc-init` / `cryptoram`)

Cross-referencing the decrypted ILCE-7M5 (Ver. 2.00) userland binaries with the official Sony/Socionext Linux OSS kernel packages (`ILCE-7M5_Ver200`) clarifies the hardware security boundaries of the CXD90201 SoC:

### Inline eMMC Hardware Encryption (`cemmc-init` / OP-TEE)

- The eMMC inline crypto engine (`cxd,crypt_emmc_init`) operates in AES-XTS mode (supporting 128-bit and 256-bit dual-key pairs) with split Secure (`xts_s_pclk`) and Non-Secure (`xts_ns_pclk`) APB clock domains.
- During boot and Snapshot Boot (SSB) resume, the kernel driver communicates via OP-TEE with two Trusted Applications so that storage decryption keys never enter Linux kernel RAM:
  - **XTS Controller Pseudo-TA**: `7e592a35-4637-054a-62b1-746ec079ea63` (handles `CRYPT_EMMC_PTA_CMD_INIT` and `CRYPT_EMMC_PTA_CMD_SETKEY`).
  - **Key Derivation / Setup TA** (`KEYSET_TA_UUID`): `99b6dcb3-c8ef-43a5-8db2-9776d0dddeef` (invoked via `TA_CMD_SETKEY_EMMC = 1` with zero userland parameters to derive and load hardware-bound storage keys directly inside TrustZone).

### DMA Crypto Accelerator (`cryptoram` / NETSEC)

- The `cryptoram` character driver (`/dev/...`, `CRYPTO_IOCTL_MAGIC = 'C'`) acts as a stateless DMA crypto co-processor built on top of the Socionext NETSEC engine (`NETSEC_DESC_RING_NO_ENC_RAW_TX/RX`).
- It accelerates AES (ECB/CBC/CTR/CCM/GCM), ChaCha20, and SHA-2/SHA-3 operations for userland libraries (`libsecvlt.so`), but holds no internal hardware keys — all keys must be supplied explicitly by the caller.

### TrustZone Userland Bridges

Direct OP-TEE sessions (`TEEC_OpenSession`) in userland are isolated to five core libraries:
- `libsecvlt.so` (Secure Vault)
- `libotp.so` (eFuse / OTP memory access)
- `libInfraCryptCore.so`
- `libbam_uipc.so` (Linux-to-RTOS IPC)
- `libseteec.so` / `libckteec.so`

---

## 7. Senser v2 Privilege Tiers & RSA Handshake (`libsencore.so` / NinThread)

Static analysis of `libsencore.so` (VA `0xC838` – `0x183DC`) reveals that USB service command elevation is governed by a standard asymmetric RSA challenge-response state machine rather than a simple boolean flag.

### 4-Step Challenge-Response (`NinThread` at VA=`0xC838`)

- Handles the `NIN_THREAD_HOP` → `STEP` → `JUMP` → `KICK` authentication sequence via `xxhop2` (`0x17964`), `xxstep2` (`0x17B38`), `xxjump2` (`0x17CEC`), and `xxkick2` (`0x178DC`).
- Uses OpenSSL (`RAND_bytes`, `EVP_sha256`, `EVP_PKEY_verify_recover` via `SEN_SSL_DecryptData_Using_RSA_PublicKey` at `0x18100`) to verify signatures against three bundled public RSA keys in `/share/data/`:
  - `key_A_public.json` (level: A, id: 1, product: ARES1 — Developer tier)
  - `key_B_public.json` (level: B, id: 2, product: 251HDslrDiadem — Senior service tier)
  - `key_C_public.json` (level: C, id: 3, product: 251HDslrDiadem — Standard service tier)

### Privilege Gating (`adjCodeLevel` at VA=`0x74058`)

- Successful RSA signature verification populates the global `adjCodeLevel` variable (A, B, or C), unlocking restricted handler groups (`pFunc_level_A/B/C`) such as direct physical memory read/write (`SenserIfSndPhys` / `SenserIfRcvPhys`, `dmm_alloc`), microcontroller access (`MiconAccessFunc`), and service calibration (`AdjustControlFunc`).
- Without a valid private-key signature matching `key_A/B/C_public.json`, sessions remain restricted to basic unprivileged endpoints (e.g., `ProductInfoFunc`).

---

## 8. Cross-Lineage Kernel Comparison (ILCE-7M5 vs. ILME-FX5 OSS)

A full byte-level SHA-256 comparison across the official Sony/Socionext Linux OSS kernel trees (`arch/arm64`, `cxd90xxx.dtsi` / `cxd90201_set*.dts`, `drivers/tee`, `drivers/usb`, `drivers/mtd`, `drivers/pci`, `drivers/media`) and custom Sony modules (`cemmc-init`, `cryptoram`, `ldec`, `sio`) between Sony Alpha 7 V (ILCE-7M5 Ver. 2.00) and Cinema Line ILME-FX5 confirms that both models share a **99.99% identical Linux kernel and hardware security architecture**:

- **Identical SoC & TrustZone Boundaries**: all Device Tree maps (`cxd90201_set*.dts`), kernel defconfigs (`cxd90201_*_defconfig`), inline eMMC crypto drivers (`cemmc-init` with identical OP-TEE TA UUIDs `7e592a35-...` and `99b6dcb3-...`), DMA crypto co-processor (`cryptoram`), and low-level register headers (`ldec`, `sio`) match byte-for-byte.
- **Single Kernel Source Diff** (`drivers/usb/gcore/usb_otgcore.c`, line 1606): across all compared kernel trees, only a single line differs. In ILME-FX5, the `usb_otgcore_select_port(port)` call inside the port-selection ioctl handler is commented out under internal ticket `[CPSW25-13366]` (noting that port routing on FX5 is bound directly per devnode rather than switched dynamically via ioctl).
- **Userland / Package Differences**: beyond the kernel, ILME-FX5 OSS updates the multimedia stack (GStreamer 1.26.3 vs. 1.18.6 on ILCE-7M5) and adds the Realtek 2.5GbE Ethernet driver (`R8125-ETHER-Driver`) alongside `libnftnl` for Cinema Line network workflows.

---

## 9. Low-Level Peripheral Bus & Hardware Decompressor (`sio` / `ldec`)

Analysis of the remaining custom Sony/Socionext kernel modules in the ILCE-7M5 / ILME-FX5 OSS packages maps out the low-level inter-chip serial bus and Snapshot Boot memory decompression blocks on CXD90201.

### Synchronous Serial I/O Controller (`sio` / `"cxd,sio"`)

- Implements a dual-channel (`D_CH_0`, `D_CH_1`) high-speed clocked SPI/serial bus supporting baud rates from 2,048 bps up to 12 Mbps (`PBL_SIO_BRATE_12M`), three chip-select lines (CS0–CS2), configurable clock polarity/phase, and a 256-byte hardware FIFO (`D_REG_DATABUF` at `0x100`, control registers `0x00`–`0x50`).
- Exposes both an early-boot kernel API (`pbl_sio_open`, `pbl_sio_write_buffer`, `pbl_sio_read_buffer`) for Primary Boot Loader (PBL) peripheral initialization and a userspace character-device ioctl interface (magic `'g'`, `SIO_MASTER_TRANSFER`) used by system services to communicate with external microcontrollers (Micon).

### Hardware LZ77 DMA Decompressor (`ldec` / `LZDECOMP`)

- A dedicated hardware decompression engine (MMIO offsets `0x00`–`0x44`) that unpacks LZ77-compressed data streams directly into 64-bit physical RAM (`LZDECOMP_DESTADDR DATAL/DATAH`, 32-byte aligned via `LDEC_CHECK_ALIGN = 0x1F`) with hardware SRAM buffering (`LZDECOMP_SRAMLIM = 0x00FC00FB`) and command queuing (`LZDECOMP_CMDQUELIM = 0x00000808`).
- Primarily accelerates memory image restoration during Snapshot Boot (SSB) resume cycles without CPU overhead.

---

## 10. Cinema Line NVRAM Identifiers (BKID), Properties & Remote Events (`appFw.so`)

Extracting the relocation and string-lookup tables in `appFw.so` (`.rodata` / `.data.rel.ro`, VA `0x3cbfbbc` – `0x69a87e0`) maps the exact non-volatile backup IDs (BKID), internal framework property IDs (PropID), and PTP/IP remote-control event codes (`EVENT_REMOTE_*`) governing the hidden Cinema Line tools.

### Shutter Angle (BKID / PropID / Remote Event)

- `BKID_APP_SETTING_SHUTTER_ANGLE`: `0x136f` (Memory Recall slot `BKID_APP_MR_SETTING_SHUTTER_ANGLE`: `0x105c`)
- Internal PropID: `0x021c667b` (referenced directly in UI/exposure controllers at `0x1982808`, `0x199d004`, `0x2639278`, `0x274ff18`)
- Remote Event Code: `EVENT_REMOTE_SHUTTER_ANGLE = 0x400000f`

### Anamorphic De-squeeze (BKID / PropID / Remote Event)

- `BKID_APP_SETTING_DE_SQUEEZE_DISP`: `0x480`
- `BKID_APP_EXTERN_DE_SQUEEZE_DISP`: `0x1248` (PropID: `0x0200a0c7`, menu descriptor `0x0200a0fe`)
- `BKID_APP_EXTERN_DE_SQUEEZE_LCD_MONITOR`: `0x1aed` (PropID: `0x0204e72b` / `0x020036b1`)
- Enum Values: OFF (1.0×) = `0x01`, 1.3× = `0x02`, 2.0× = `0x00`
- Remote Event Code: `EVENT_REMOTE_DE_SQUEEZE_RATIO = 0x4000353`

### Pro Camera & Extended LUT Slots (BKID)

- `BKID_APP_EXTERN_ASPECT_RATIO_PROCAM`: `0x1816` (PropID: `0x021c62aa`)
- `BKID_APP_EXTERN_VIDEO_FORMAT_PROCAM`: `0x1817` (PropID: `0x021c6375`)
- `BKID_APP_EXTERN_SCAN_TYPE_PROCAM`: `0x1819`
- Extended 50-slot User LUT Table (`BKID_APP_USER_LUT_ATTR_OUTPUT_PROCAM0–49`): `0x157a` – `0x15aa` (with slot 49 at `0x11a8`), expanding beyond the standard 16-slot Alpha LUT limit.

### Configuration Architecture

No plain-text feature flags exist in `/etc` or `/share`; feature availability is resolved at runtime via compiled model capability tables and RTOS/NVRAM system properties.

---

## 11. Senser v2 Security Audit & Attack Surface Conclusions (`libsencore.so` / `libJiritsu.so`)

Decompilation and firmware-wide cross-referencing of the USB service authentication state machine (`libsencore.so`), command execution dispatcher (`libJiritsu.so`), and USB/PTP stack establish the final security boundaries of the CXD90201 service interface.

### Privilege Isolation & State Machine Integrity (`libsencore.so`)

- `WorkerThreadManager::onComplete` (`0xD3C4`) is the sole writer to `adjCodeLevel` (`0x74058`) and the active dispatch-table pointer (`pFunc`). Any validation failure across HOP (JSON key ID cross-check), STEP, or JUMP (SHA-256 + RSA `verify_recover`) forces `adjCodeLevel = 0` and `pFunc = NULL`, keeping `pFunc_level_A/B/C` unreachable.
- All buffer-copy paths across the handshake (`xxjump2` chunk accumulation, `SEN_SSL_DecryptData_Using_RSA_PublicKey`, `SEN_SSL_GenerateDigestData`, `xxkick`/`xxkick2`, and NinThread slot handling) are strictly bounded against heap/stack capacities and protected by stack canaries (`__stack_chk_fail`), ruling out memory-corruption RCE.

### External Command Dispatcher & OSAL Routing Boundary (`libJiritsu.so` / `adjstctl.elf`)

- `libJiritsu.so` does not import or read `adjCodeLevel` or `pFunc` directly; service commands are routed into `libsencore.so` via `dlsym("SenserCommandIf")` inside `Jiritsu::CParserControl::ExecuteSenserCommand` (`0x12D74`).
- `sym.jiritsu_init` (`0x74F0`) registers `fcn.0000C01C` as a synchronous OSAL message-queue callback on queue ID `0x016F0480`, backed by a 20-entry command descriptor table at `0x32050` (`JIRITSU_MOUNT`, `JIRITSU_FORMAT`, etc.). Within this table, `sym.adj_cmd_set_file` (`0x9AF0`, reached via `sym.cmd_high_capacity_send_file` at `0xB9B8`) writes incoming payload data to `/tmp/jiritsu/libJit.so` and loads it via `dlopen` **without an internal ELF signature check**.
- Firmware-wide binary and string scanning across rootfs confirms that no unauthenticated USB/PTP stack libraries (`libInfraPtpControl.so`, `libInfraUsbCmn.so`) interface with queue `0x016F0480`, and `appFw.so` references jiritsu solely for UI status labels (`procam_adjchk_jiritsu_text0..9`). Only `libsencore.so` (post-`adjCodeLevel` gating) and internal adjustment/scenario daemons (`/bin/adjstctl.elf`, `libInfraAdjMedia.so`, `AVBB_SCN_*.so`) send messages to `0x016F0480`, closing the unauthenticated RCE path.

### Identified Implementation Findings

- **Unbounded Signature Length Allocation** (Medium — DoS): in `xxstep2` (`0x17B38`), the 32-bit signature size `V` (`*(int *)(packet + 6)`) lacks an upper bound. NinThread allocates `operator_new(V)` and `xxjump2` (`0x17CEC`) allocates three VLA(`V`) buffers on the thread stack, allowing an oversized `V` to exhaust thread stack limits (SIGSEGV/SIGABRT of `/bin/sen.elf`).
- **Minor Packet & Entropy Observations** (Low / Info): `xxkick` (`0x178DC`) can over-read up to 8 bytes past the 0x208-byte packet buffer into internal tlog debug fields (never transmitted over USB and inaccessible without prior `adjCodeLevel` authentication); `xxstep2` hashes uninitialized stack tail bytes on truncated packets; and `FUN_001172b0` falls back to `srand`/`rand` for response sequence words if `RAND_bytes` fails (challenge binding remains protected by `RAND_bytes` + SHA-256/RSA).

### Overall Research Conclusion

The CXD90201 / BIONZ XR2 platform enforces strong cryptographic separation across both hardware (OP-TEE inline eMMC encryption, eFuse-backed TrustZone sessions) and USB service layers (asymmetric RSA challenge-response gating `adjCodeLevel`). Software-only privilege escalation over USB is mitigated by design, leaving userland UI/feature-flag research inside `appFw.so` (such as non-hardware-dependent Cinema Line monitoring overlays) as the primary viable path for customization.

---

## 12. Linux Kernel Driver Security Audit (`usb/gcore`, `cryptoram`, `ldec`, `sio`)

Source-level auditing of the custom Sony/Socionext kernel modules in the `ILCE-7M5_Ver200` OSS package (`drivers/usb/gcore/`, `drivers/usb/gadget/specific_gadget/`, `cryptoram.tar`, `ldec`, and `sio.tar`) and kernel configuration (`cxd90201_*_defconfig`) establishes the following kernel-space boundaries.

### Kernel Hardening Configuration (`cxd90201_set_defconfig`)

- `# CONFIG_ARM64_PAN is not set` across all `cxd90201` kernel configurations: hardware Privileged Access Never (PAN) is disabled, allowing kernel code to directly dereference user-space virtual addresses without triggering a fault.

### USB Gadget Core & Specific Gadgets (`usb_gcore_setup.c`, `usbg_sen`, `usbg_still`, `usbg_storage`, `usb_extcmd`)

- **Clean EP0 Control Transfer Handling**: all standard descriptor builders (`usb_gcore_desc.c`) and Microsoft OS Descriptor handlers (`setup_get_ms_descriptor`) strictly clamp response lengths using `min(ctrl->wLength, ...)` within the 512-byte `EP0_BUFSIZE` allocation.
- **Function Driver Isolation**: `usbg_storage` explicitly disables vendor control requests (`.vendor = NULL`), `usbg_still` restricts EP0 class requests to bounded status/reset operations, and `usbg_sen` (`core_vendor`) performs an exact 8-byte `memcmp` against pre-registered SETUP descriptors without reading EP0 data phases. No unauthenticated USB EP0 memory-corruption or kernel-infoleak vectors exist in the gadget stack.

### `cryptoram` DMA Crypto Driver (`crypto_handle.c`, `crypto_ioctl.c`)

- **Unrestricted Physical Address DMA Primitive** (High — Post-Root Kernel Physical R/W): `load_crypto_ko.sh` only runs `insmod /usr/kmod/crypto_ram.ko` (no `chmod`), so `/dev/crypto_ram0` is created with `0600` (`root:root`) permissions via devtmpfs. Inside `crypto_handle_set_crypto_param`, user-supplied 64-bit physical addresses (`src_phys_addr` and `dst_phys_addr`) are only checked against the 35-bit AXI bus ceiling (`BIT_ULL(35)` / `0x800000000`), with no validation that the range belongs to allocated user DMA (`dmm`) buffers. During `CRYPTO_IOCTL_EXECUTE`, the driver translates these addresses via `PHYS_TO_VA` and triggers NETSEC hardware DMA with caller-supplied keys (e.g., AES-CTR with a zero key), providing an arbitrary physical memory read/write primitive once root execution is achieved.
- **Kernel Memory & Slot Leaks** (Low): in `crypto_aead_request` and `crypto_skcipher_request`, allocation failures in `aead_request_alloc()` / `skcipher_request_alloc()` return `-ENOMEM` directly without freeing the previously allocated `tfm` (`crypto_alloc_aead` / `crypto_alloc_skcipher`). Additionally, session slots (id `0..31` in `id_handle.info`) are not tied to `struct file`, leaking slots permanently if a process exits without calling `CRYPTO_IOCTL_EXIT`.

### `ldec.ko` Hardware Decompressor (`ldec_drv.c`)

- **Arbitrary Physical Kernel Write** (High — Post-Root Kernel Physical Write): the `ldec` driver (`/dev/ldec`) is registered via `misc_register` without a `.mode` field, so devtmpfs creates the device node with default `0600` (`root:root`) permissions. The `ioctl(LDEC_DECOMPRESS)` handler accepts a 64-bit physical address `param.dst_phys` (`mem_st_adr <= dst_phys <= mem_st_adr + mem_size`) without verifying that the range belongs to a user DMA buffer (`dmm`). The driver writes this address directly into the `LZDECOMP_DESTADDR` hardware register and decompresses an LZ77 stream into it, providing an arbitrary physical kernel write primitive once root execution is achieved.

### `sio` Serial Controller Driver (`sio_lin.c`)

- **Direct User-Space Pointer Dereference in ioctl** (Low / Medium — TOCTOU & Local DoS): in `unlocked_ioctl` (`SIO_MASTER_TRANSFER`), the driver casts `arg` directly to `struct sio_xfer *` and dereferences `xfer->count`, `xfer->tx`, and `xfer->rx` without `copy_from_user`. While transfer length is safely bounded (`1 <= count <= 0x100` in `sio_is_xmit_size_over`), the absence of `CONFIG_ARM64_PAN` allows direct user-pointer dereferencing to succeed on valid addresses — introducing a TOCTOU race between NULL checks and `copy_from_user`/`copy_to_user` — while crashing the kernel if an invalid or unmapped pointer is passed.

---

## 13. PTP/IP Control Stack Audit (`libInfraPtpControl.so` & `libInfraRemote.so`)

Static disassembly of `libInfraPtpControl.so` and `libInfraRemote.so` (covering standard USB/PTP PC Remote handling, the PTP/IP network transport layer, and the UPnP/HTTP remote stack) identifies the following security boundaries and memory-safety findings.

### Pre-Auth Heap Buffer Overflow via IPv6 Client Address (`PtptSocketContainer`, Medium / High — CWE-122)

- Upon accepting an incoming PTP/IP TCP connection (port 15740 over Wi-Fi or USB-Ethernet), `PtptConnMgrThread::GetConnectedSocketContainer` (`0x1C1F0`) retrieves the peer IP string via `PtptThreadBase::GetIpAddr` (`0x14F20` / PLT `0xE970`) and allocates a fixed `0x44`-byte (68-byte) `PtptSocketContainer` object (`operator new(0x44)` at `0x1C228`).
- Inside `PtptSocketContainer::PtptSocketContainer(char*, unsigned int)` (`0x19E60`), only 17 bytes (`[this + 0x21 .. this + 0x31]`) are zeroed for an IPv4 string, followed by an unbounded `memcpy(this + 0x21, ip_str, strlen(ip_str))` (`0x19EC4`–`0x19EE0`).
- When a client connects over IPv6 (where a standard address string spans 24–39 characters, or up to 45 characters with a `%interface` zone ID), `memcpy` overwrites internal object fields starting at `+0x32` and overflows past the `0x44`-byte heap chunk once the IP string exceeds 35 bytes. Because this occurs during socket setup prior to `PtptConnMgrThread::procWaitInitCommand` (`0x1D780`), no authentication is required; however, payload bytes are constrained to valid IPv6 address characters (`[0-9a-fA-F:.%]`), limiting impact to heap metadata corruption / DoS rather than arbitrary binary code execution.

### Pre-Auth Heap Buffer Overflow via `Init_Event_Request` Event Length (`PtptConnMgrThread::receiveInitEventRequest`, Medium / High — CWE-122)

- During PTP/IP `Init_Event_Request` handling, the 4-byte event length (`w21`) is read from the socket (`fcn.0000e390` → `0x15C50`) and passed to `OnReadCmp` (`0x1A03C`), which calls the registered transport callback with `w1 = w21`. The data is read into a 68-byte `PtptSocketContainer` object (`operator new(0x44)` at `0x1D2F0`).
- There is **no check that `w21 <= 68`** before the read. If a client sends `w21 > 68`, the read overflows the heap chunk, resulting in a Pre-Auth Heap Overflow. Unlike the IPv6 vector, `w21` is an arbitrary 32-bit value, making this a more powerful primitive (potential RCE or heap corruption/DoS).

### PTP/IP Session Authentication & Data-Phase Bounds

- `PtptConnMgrThread::procWaitInitCommand` (`0x1D780`–`0x1D80C`) enforces a 3-step Sony Access Authentication handshake before accepting PTP operation requests.
- All other unchecked `memcpy` (`0xDA00`) call sites in `libInfraPtpControl.so` are properly bounded: `PtptMultiSessionCallBackWrapper::_OnReadCmp` (`0x1FAD4`) clamps incoming read lengths against the allocated buffer capacity (`[this + 0x38]`), and `PtptIpEe::PictureHeader` (`0x12550`) copies a fixed `0x38`-byte Live View header.

### `libInfraRemote.so` (PTP/IP and HTTP Remote Stack)

Static analysis of `libInfraRemote.so` (PTP/IP, UPnP, HTTP streaming) found no memory-safety vulnerabilities in the audited functions:

- `ContentHandlerImpl::Open` (`0xA6BE8`): no `strcpy`/`sprintf`/`memcpy`; `pPath` is passed to a virtual validation method (`vtable[0x18]`) that checks the path relative to `DocRoot`.
- `InfraRemoteDebugCmd::exec` (`0x9A58`): only copies argument pointers and uses `strcmp` for command comparison; no overflow.
- `actionRequestFirmwareUpdateCheck` (`0x96A58`): firmware update mode is gated by `MrpwSessionManager::IsSessionOpened(sessionId)` (`0xAC368`), which is called before any update transition, preventing unauthenticated firmware update triggers.

---

## 14. Firmware Update Signature Verification (`libupdatersec.so` / TrustZone RSA-3072)

Disassembly of the SD-card firmware update pipeline (`libcryptfileinputupdaterapi.so` and `libupdatersec.so`) confirms that firmware image authenticity is enforced by OP-TEE TrustZone prior to decryption or flash programming.

### Update Pipeline Sequence (`Updater::CFirmwareDecrypter::DecryptFromFile`, `0x4B60`)

1. `parseFirmwareHeader` (`0x3D28`) / `getUpdateFirmwareHeader_autodetect` (`0x39E0`) identifies the package type (`setfirm` for camera body firmware or `lensfirm` for E-mount lenses) and extracts metadata offsets.
2. `loadFirmwareContents` (`0x3E6C`) reads the 16-byte IV (`0x3FA8`) and the `0x180`-byte (384-byte) RSA-3072 signature (`0x403C`), allocates the payload buffer via `CFirmwareHandler::allocateBuffer`, and loads the encrypted firmware blob into memory.
3. `verifyFirmwareSignature` (`0x44D8`) → `verifyFirmwareSignature_setfirm` (`0x420C`) invokes `VerifySignature` (`0x426C`, imported from `libsecvlt.so` / OP-TEE Secure Vault) over the signed header and payload descriptor (size + `0x10`). Execution halts immediately with "Signature Verification Error" (`0x50B5`) and throws a C++ exception (`__cxa_throw`) unless `VerifySignature` returns 0.
4. Only after signature verification succeeds does `decryptFirmware` (`0x48C4`) invoke `iCrypt_DecryptData` (via `libsecvlt.so`) followed by `checkSumAndRemoveBlockHeader` (`0x48E0`).

### Pre-Verification Integer Wrap Observation (Low — Local Updater DoS)

Inside `loadFirmwareContents` (`0x40BC`–`0x40C4`), the 32-bit payload size read from the unverified `BODYDATA.DAT` header (`[this + 0x234]`) undergoes a 32-bit addition (`add w1, w1, 0x10`) before calling `CFirmwareHandler::allocateBuffer`. An oversized header value (`>= 0xFFFFFFF0`) wraps to 0–15 bytes; because the subsequent read-length calculation (`0x40EC`–`0x40F4`) performs the identical 32-bit wrap (`add w2, w2, 0x10`), this does not cause a heap buffer overflow, resulting only in a local updater error / DoS on a crafted `BODYDATA.DAT` placed on the SD card. The header itself is signed (RSA-3072 via `SKD_Verify`) and verified before `firmware_size` is read, so this value cannot be attacker-controlled without a valid Sony private key.

---

## 15. Electronic Shutter Flash Sync Architecture (`appFw.so` & `WBI2` Cross-Comparison with `ILCE-1M2`)

Cross-referencing the decrypted Sony Alpha 1 II (`ILCE-1M2` Ver. 4.00, `CXD90057_k8`) and Alpha 7 V (`ILCE-7M5` Ver. 2.00, `CXD90201_k0`) firmware images reveals that electronic shutter flash synchronization is controlled via a unified `FeatureManager` capability flag rather than a hardcoded RTOS lockout.

### Feature Manager Capability Flag (`appFw.so`)

- Parameter: `PRM_FEATURE_MANAGER_shutter_type_elec_strobe_flash` (internal property ID `0x1b18`, backed by global state byte at `0x93d48d0` via getter `0x02cbae1c`).
- Enum Values:
  - `0` = `TYPE_SHUTTER_TYPE_ELEC_STROBE_FLASH_NO_RESTRICTION` (`ILCE-1M2`)
  - `1` = `TYPE_SHUTTER_TYPE_ELEC_STROBE_FLASH_FIXED_OFF` (`ILCE-7M5`)
- When set to `1`, mutual-exclusion (`haita`) rules (`PRM_HAITA_external_flash_mode_status_shutter_type_elec_strobe_flash`, `PRM_HAITA_setting_still_shutter_type_setting_px_shift_multi_shoot_shutter_type_elec_strobe_flash`) force external strobe control off whenever `STILL_SHUTTER_TYPE_ELECTRONIC` is active.

### Initialization & Setter Patch Points (`ILCE-7M5` Ver. 2.00 `lib/appFw.so`)

- **Default Constructor** (`VA 0x01a5653c`): `20 00 80 52` (`mov w0, #1`) → `00 00 80 52` (`mov w0, #0`).
- **Capability Setter** (`VA 0x029546b8`, inside `0x029546a4` after querying board capability `0x420a`): `34 1c 00 12` (`and w20, w1, #0xff`) → `14 00 80 52` (`mov w20, #0`).
- Patching both instructions forces getter `0x02cbae1c` to return `0` (`NO_RESTRICTION`) across all 38 UI and `haita` call sites.

### BIONZ XR2 RTOS Sync Pipeline (`WBI2` / `part_3`)

- Decompressing the LZ77-packed `WBI2` image confirms that the imaging processor executes standard X-sync hotshoe triggers (`PID_SET_HOTSHOE_STROBE`, `PID_SET_STROBE_MODE`) and reports the base sync threshold via `NID_XSYNC_SHUT_SPEED` (`0x000020A6`, bridged via `infra_wrapper_imaging::detail::convert_xsync_shut_speed_notify`) without an electronic-shutter trigger block.
- **Practical Readout Constraint**: unlike `ILCE-1M2` (~4 ms stacked Exmor RS readout enabling 1/200 s X-sync), `ILCE-7M5` full-frame sensor readout (~12–15 ms) physically limits clean single-pulse X-sync without rolling-shutter banding to shutter speeds of **1/50 s or slower** (or **1/60 s** with short-duration studio/portable strobes such as Godox AD100Pro at partial power), while shorter speeds transition into HSS via `FUNC_set_ss_range_flash_shooting_min_not_xsync_for_haita`.

---

## 16. Dual Conversion Gain HDR (`DUAL_GAIN_SHOOTING` / DCG-HDR) Architecture (`appFw.so` & `WBI2`)

Static analysis of `appFw.so` and the decompressed BIONZ XR2 RTOS image (`WBI2`, `part_3`, 314.7 MB unpacked) on the **Sony Alpha 7 V (`ILCE-7M5` Ver. 2.00)** clarifies why hardware DCG-HDR is restricted to mechanical-shutter stills and cannot be force-enabled in electronic-shutter or `MOVIE` modes via userland patches.

### Shared Cinema Line UI & ISO Cap Rules (`appFw.so`)

- `appFw.so` includes full UI/NVRAM definitions (`BKID_APP_SETTING_DUAL_GAIN_SHOOTING`, `BKID_APP_MR_SETTING_DUAL_GAIN_SHOOTING`, `EVENT_REMOTE_DUAL_GAIN`) alongside mutual-exclusion (`haita`) ISO ceiling rules (`PRM_HAITA_model_diff_iso_sensitivity_max_in_*_dual_gain_shooting_on`) intended for Cinema Line bodies with dedicated Dual Gain Output (DGO) sensor modes.
- When `DUAL_GAIN_SHOOTING` is active in movie gamma profiles, `appFw.so` caps maximum sensitivity at:
  - **ISO 3200** (S-Log2, S-Log3, Flexible ISO)
  - **ISO 500** (HLG3, S-Cinetone)
  - **ISO 400** (ITU709, HLG2)
  - **ISO 250** (HLG1, Cine2)

### Absence of RTOS / Sensor Driver Support (`WBI2`)

- Searching the decompressed `WBI2` RTOS image confirms there are **no `PID_SET_DUAL_GAIN*` command handlers** and no dual-gain readout modes defined in the sensor scan-mode table (`IMAGER_SCANMODE_*`).
- On `ILCE-7M5`, simultaneous LCG + HCG dual-gain merging into a 16-bit linear frame is coupled directly to the mechanical-shutter still sensor timing inside `WBI2`, whereas electronic-shutter stills and all `MOVIE` scan modes fall back to high-speed 14/12-bit single-gain readout tables. Consequently, forcing `DUAL_GAIN_SHOOTING` in `appFw.so` will not activate hardware DCG-HDR in video or silent shutter modes.
# Sony A7 V (ILCE-7M5 / BIONZ XR2) — Firmware 2.00 Static Analysis

Результаты статического анализа распакованных разделов официальной прошивки **Sony ILCE-7M5 (A7 V) Ver. 2.00** (платформа **BIONZ XR2 / CXD90201**, ядро Linux 5.15.179).

> **Дисклеймер:** Данный репозиторий носит исключительно исследовательский характер. Оригинальные бинарные образы прошивки и проприетарные файлы Sony в репозитории не публикуются. На текущий момент публичных методов установки модифицированных прошивок (Fastboot / No-Fastboot) для камер на базе BIONZ XR2 нет.

---

# Sony A7 V (ILCE-7M5 / BIONZ XR2) — Firmware 2.00 Static Analysis

Findings from static reverse-engineering of unpacked partitions from the official **Sony ILCE-7M5 (A7 V) Ver. 2.00** firmware (**BIONZ XR2 / CXD90201** platform, Linux 5.15.179 kernel).

> **Disclaimer:** This repository is for educational and research purposes only. No proprietary Sony firmware binaries or extracted images are hosted here. Currently, there are no publicly available methods (Fastboot or No-Fastboot) to flash modified firmware onto BIONZ XR2 cameras.

---

## 1. Memory Card Speed Limit Check (`rootfs/lib/libmpr.so`)

The media transfer rate validation logic (SD / CFexpress Type A) follows the exact same architecture as previous-generation BIONZ XR cameras (such as the Sony A7 IV):

* **`RateCheck::GetMediaTransferRateInh`** (`0x1445ec`, size `0x274`) — primary validation method checking whether the inserted card meets the required speed grade for the selected `movieRecParam`. Populates the inhibition bitmask (`mpr::InhBit`) and a boolean recording-allowed flag.
* **Speed Threshold Comparison Helper** (`0x1445cc`, size `0x20`, 8 AArch64 instructions) — compares the card's rated speed against the passed threshold `w0`:
  * `0x50` (80) — soft warning (`InhBit = 0x800`, recording allowed)
  * `0x78` (120) — soft warning (`InhBit = 0x1000`, recording allowed)
  * `0x190` (400) + media type check (`w1 == 4`, CFexpress Type A) — hard block (`InhBit = 0x2000`)
  * `0x258` (600) + media type check (`w1 == 4`) — hard block (`InhBit = 0x4000`)
  * `0x546` (1350) — hard block (`InhBit = 0x8000`)
  * `0xa8c` (2700) — hard block (`InhBit = 0x8000`)
* **`mpr::CheckMovieRecParam`** (`0xf450c`, size `0x6b4`) — validates only that the mode index falls within table bounds (`0..21`) and that `FrameRate` / `VQuality` enum values are valid, with no hardcoded camera-model locks.

---

## 2. Video Profile Table `VideoParamComb` (`rootfs/lib/libmpr.so`)

Located at virtual address **`0x36e1c8`**, this table defines **22 video profiles** (indices `0..21`, 24 bytes per entry). Because `libmpr.so` is shared across the BIONZ XR2 camera lineup, it includes reserved entries for higher-end models:

| Index | Codec | Resolution | Aspect Ratio | Chroma / Depth | GOP | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `00` | H.264 | 3840×2160 (UHD 4K) | 16:9 | 4:2:0 8-bit | Long-GOP | Stock |
| `01` | H.264 | 1920×1080 (FHD) | 16:9 | 4:2:0 8-bit | Long-GOP | Stock |
| `02` | H.264 | 3840×2160 (UHD 4K) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `03` | H.264 | 1920×1080 (FHD) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `04` | H.265 | 7680×4320 (8K) | 16:9 | 4:2:0 10-bit | Long-GOP | Reserved (8K bodies) |
| `05` | H.265 | 3840×2160 (UHD 4K) | 16:9 | 4:2:0 10-bit | Long-GOP | Stock |
| `06` | H.265 | 1920×1080 (FHD) | 16:9 | 4:2:0 10-bit | Long-GOP | Stock |
| `07` | H.265 | 3840×2160 (UHD 4K) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `08` | H.265 | 1920×1080 (FHD) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `09` | H.264 | 3840×2160 (UHD 4K) | 16:9 | 4:2:2 10-bit | All-Intra | Stock (XAVC S-I) |
| `10` | H.264 | 1920×1080 (FHD) | 16:9 | 4:2:2 10-bit | All-Intra | Stock (XAVC S-I) |
| `11` | H.264 | 1280×720 (HD) | 16:9 | 4:2:0 8-bit | Long-GOP | Proxy |
| `12` | H.264 | 4096×2160 (DCI 4K) | 17:9 | 4:2:2 10-bit | All-Intra | Reserved (DCI 4K) |
| `13` | H.265 | 7680×4320 (8K) | 16:9 | 4:2:2 10-bit | Long-GOP | Reserved (8K bodies) |
| `14–18` | MPEG-2 | 1280×720 – 1920×1080 | 16:9 / 4:3 | 4:2:0 / 4:2:2 8-bit | Long-GOP | Legacy / service profiles |
| `19–20` | H.264 | 1280×720 (HD) | 16:9 | 4:2:2 10-bit | All-Intra / Long | Proxy |
| `21` | RAW | 4096×2160 (DCI 4K) | 17:9 | 4:2:2 16-bit | All-Intra | External RAW |

*Note:* There are no native **3:2 (OpenGate)** aspect ratio entries in the stock 22-entry table.

---

## 3. Menu Logic & Model Restrictions (`rootfs/lib/appFw.so`)

The main stripped application binary `appFw.so` controls mode availability and crop rules via an internal validator table (`VAL_HAITA_model_diff` / `VAL_FEATURE_MANAGER`, strings located around `0x50e5800`–`0x50e6500`):

* `VAL_apscmode_limit_for_4k_*` (`NO_LIMIT`, `AUTO_TO_ON`, `OFF`) — enforces APS-C / Super35 crop behavior in 4K.
* `VAL_HAITA_is_exclusion_angle_of_view_quality_ff_framerate_50_60_*` / `100_120_*` — mutual-exclusion flags blocking Full Frame (`ff`) readout at high frame rates.
* `VAL_frame_rate_4k_120fps_100fps_availability_*` and `VAL_frame_rate_8k_30fps_availability_*` — model-specific availability flags.
* Confirmed camera image sensor identifier: **`_TYPE_IMAGER_MODEL_IMX910`**.

---

## 4. IMX910 Sensor Readout Geometry (`part_5/cpapp-b.bin`)

The companion processor firmware `cpapp-b.bin` contains the sensor driver classes (`Camera::Imager::IMX910::C_ImagerCtrl_IMX910`, `ImagerDrvParam_IMX910`) and a structured readout window table (`0xc0b738`–`0xc15b58`, stride `0x328` bytes per profile):

* **`7008 × 4672`** — Full-frame 3:2 readout (32.74 MP, stills and full-sensor 3:2 capture).
* **`7008 × 3942`** — Full-width 16:9 readout (7K oversampling used for uncropped 4K up to 60p).
* **`4608 × 2590`** — Central APS-C / Super35 1.52x crop in 16:9 (used for 4K 100p/120p).
* **`4608 × 3072`** — APS-C 3:2 crop (14.15 MP).

### Feasibility of Uncropped 4K 120p & 3:2 OpenGate
1. **Uncropped 4K 120p:** Unlike the IMX410 sensor in the A7 IV (which featured a dedicated `3504×1972` line-skipped full-width readout mode), the `IMX910` driver table in `cpapp-b.bin` contains no half-width/line-skipped full-frame readout profiles. Only the `4608×2590` crop geometry is defined for 120 Hz operation, meaning bypassing the menu flag in `appFw.so` alone cannot enable uncropped 4K 120p.
2. **3:2 OpenGate:** At the hardware driver level, the sensor supports full-area **`7008 × 4672` (3:2)** readout and `cpapp-b.bin` scaler tables include **`3840 × 2560` (3:2)** dimensions, providing the underlying hardware capability for a future 3:2 OpenGate mod once a BIONZ XR2 patching/flashing method becomes available.
# Sony A7 V (ILCE-7M5 / BIONZ XR2) — Firmware 2.00 Static Analysis

Findings from static reverse-engineering of unpacked partitions from the official **Sony ILCE-7M5 (A7 V) Ver. 2.00** firmware (**BIONZ XR2 / CXD90201** platform, Linux 5.15.179 kernel).

> **Disclaimer:** This repository is for educational and research purposes only. No proprietary Sony firmware binaries or extracted images are hosted here. Currently, there are no publicly available methods (Fastboot or No-Fastboot) to flash modified firmware onto BIONZ XR2 cameras.

---

## 1. Memory Card Speed Limit Check (`rootfs/lib/libmpr.so`)

The media transfer rate validation logic (SD / CFexpress Type A) follows the exact same architecture as previous-generation BIONZ XR cameras (such as the Sony A7 IV):

* **`RateCheck::GetMediaTransferRateInh`** (`0x1445ec`, size `0x274`) — primary validation method checking whether the inserted card meets the required speed grade for the selected `movieRecParam`. Populates the inhibition bitmask (`mpr::InhBit`) and a boolean recording-allowed flag.
* **Speed Threshold Comparison Helper** (`0x1445cc`, size `0x20`, 8 AArch64 instructions) — compares the card's rated speed against the passed threshold `w0`:
  * `0x50` (80) — soft warning (`InhBit = 0x800`, recording allowed)
  * `0x78` (120) — soft warning (`InhBit = 0x1000`, recording allowed)
  * `0x190` (400) + media type check (`w1 == 4`, CFexpress Type A) — hard block (`InhBit = 0x2000`)
  * `0x258` (600) + media type check (`w1 == 4`) — hard block (`InhBit = 0x4000`)
  * `0x546` (1350) — hard block (`InhBit = 0x8000`)
  * `0xa8c` (2700) — hard block (`InhBit = 0x8000`)
* **`mpr::CheckMovieRecParam`** (`0xf450c`, size `0x6b4`) — validates only that the mode index falls within table bounds (`0..21`) and that `FrameRate` / `VQuality` enum values are valid, with no hardcoded camera-model locks.

---

## 2. Video Profile Table `VideoParamComb` (`rootfs/lib/libmpr.so`)

Located at virtual address **`0x36e1c8`**, this table defines **22 video profiles** (indices `0..21`, 24 bytes per entry). Because `libmpr.so` is shared across the BIONZ XR2 camera lineup, it includes reserved entries for higher-end models:

| Index | Codec | Resolution | Aspect Ratio | Chroma / Depth | GOP | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `00` | H.264 | 3840×2160 (UHD 4K) | 16:9 | 4:2:0 8-bit | Long-GOP | Stock |
| `01` | H.264 | 1920×1080 (FHD) | 16:9 | 4:2:0 8-bit | Long-GOP | Stock |
| `02` | H.264 | 3840×2160 (UHD 4K) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `03` | H.264 | 1920×1080 (FHD) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `04` | H.265 | 7680×4320 (8K) | 16:9 | 4:2:0 10-bit | Long-GOP | Reserved (8K bodies) |
| `05` | H.265 | 3840×2160 (UHD 4K) | 16:9 | 4:2:0 10-bit | Long-GOP | Stock |
| `06` | H.265 | 1920×1080 (FHD) | 16:9 | 4:2:0 10-bit | Long-GOP | Stock |
| `07` | H.265 | 3840×2160 (UHD 4K) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `08` | H.265 | 1920×1080 (FHD) | 16:9 | 4:2:2 10-bit | Long-GOP | Stock |
| `09` | H.264 | 3840×2160 (UHD 4K) | 16:9 | 4:2:2 10-bit | All-Intra | Stock (XAVC S-I) |
| `10` | H.264 | 1920×1080 (FHD) | 16:9 | 4:2:2 10-bit | All-Intra | Stock (XAVC S-I) |
| `11` | H.264 | 1280×720 (HD) | 16:9 | 4:2:0 8-bit | Long-GOP | Proxy |
| `12` | H.264 | 4096×2160 (DCI 4K) | 17:9 | 4:2:2 10-bit | All-Intra | Reserved (DCI 4K) |
| `13` | H.265 | 7680×4320 (8K) | 16:9 | 4:2:2 10-bit | Long-GOP | Reserved (8K bodies) |
| `14–18` | MPEG-2 | 1280×720 – 1920×1080 | 16:9 / 4:3 | 4:2:0 / 4:2:2 8-bit | Long-GOP | Legacy / service profiles |
| `19–20` | H.264 | 1280×720 (HD) | 16:9 | 4:2:2 10-bit | All-Intra / Long | Proxy |
| `21` | RAW | 4096×2160 (DCI 4K) | 17:9 | 4:2:2 16-bit | All-Intra | External RAW |

*Note:* There are no native **3:2 (OpenGate)** aspect ratio entries in the stock 22-entry table.

---

## 3. Menu Logic & Model Restrictions (`rootfs/lib/appFw.so`)

The main stripped application binary `appFw.so` controls mode availability and crop rules via an internal validator table (`VAL_HAITA_model_diff` / `VAL_FEATURE_MANAGER`, strings located around `0x50e5800`–`0x50e6500`):

* `VAL_apscmode_limit_for_4k_*` (`NO_LIMIT`, `AUTO_TO_ON`, `OFF`) — enforces APS-C / Super35 crop behavior in 4K.
* `VAL_HAITA_is_exclusion_angle_of_view_quality_ff_framerate_50_60_*` / `100_120_*` — mutual-exclusion flags blocking Full Frame (`ff`) readout at high frame rates.
* `VAL_frame_rate_4k_120fps_100fps_availability_*` and `VAL_frame_rate_8k_30fps_availability_*` — model-specific availability flags.
* Confirmed camera image sensor identifier: **`_TYPE_IMAGER_MODEL_IMX910`**.

---

## 4. IMX910 Sensor Driver & Readout Geometry (`part_5/cpapp-b.bin`)

The companion processor firmware (`cpapp-b.bin`, ARMv7 Thumb-2, base load address `0x0ae00000`) manages the sensor via the **SLVS-EC** interface (`Camera::Imager::ArgoSlvsecDriver`, `C_ImagerCtrl_IMX910` vtable at `0xcb2e64`, `ImagerDrvParam_IMX910` vtable at `0xcb6000`).

### Sensor Readout Windows (`0xc0b738`–`0xc15b58`, stride `0x328` bytes)
* **`7008 × 4672`** — Full-frame 3:2 readout (32.74 MP, stills and full-sensor 3:2 capture).
* **`7008 × 3942`** — Full-width 16:9 readout (7K oversampling used for uncropped 4K up to 60p).
* **`4608 × 2590`** — Central APS-C / Super35 1.52x crop in 16:9 (used for 4K 100p/120p).
* **`4608 × 3072`** — APS-C 3:2 crop (14.15 MP).

### Hardware Feasibility Analysis
1. **Uncropped 4K 120p:** Unlike the IMX410 sensor in the A7 IV (which included a dedicated `3504×1972` line-skipped full-width readout mode), the `IMX910` driver tables (`CSDrvParam` / base register init at `0xdf85b4`) contain no half-width/line-skipped full-frame readout profiles. Only the `4608×2590` crop geometry is defined for 120 Hz operation, meaning bypassing the menu flag in `appFw.so` alone cannot enable uncropped 4K 120p.
2. **Porting IMX410 (A7 IV) Line-Skipping Profiles:** Direct porting of sensor readout tables from the A7 IV is not viable. Line skipping is executed on-die via sensor-specific I2C/SPI register sets; the partially stacked `IMX910` uses a different silicon architecture, SLVS-EC M-PHY lane configuration, PDAF pixel layout (`CamcoreDrvFrameDualpdParam`), and microsecond-level XVS exposure timing tables (`ECDrvParam`).
3. **3:2 OpenGate:** At the hardware driver level, the sensor supports full-area **`7008 × 4672` (3:2)** readout and `cpapp-b.bin` scaler tables include **`3840 × 2560` (3:2)** dimensions, providing the underlying hardware capability for a future 3:2 OpenGate mod once a BIONZ XR2 patching/flashing method becomes available.
---

## 17. Senser v2 USB Command Registry & Descriptor Analysis (`libsencore.so` / CXD90201)

Static analysis of the ILCE-7M5 service command registry identified a structured command table containing **57 entries**, located in the Ghidra analysis image around `0x0069A000`.

### Command Table Structure

- Total entries: **57**
- Record stride: **0x48 bytes (72 bytes)**
- Command-name field: `+0x00` through `+0x3F` (64 bytes, null-padded ASCII)
- Descriptor field: `+0x40` through `+0x47` (8 bytes)
- Final entry: `WRITE`, at `0x0069AFC0`
- Its descriptor begins at `0x0069B000`.

### Identified Command Groups

| Descriptor prefix | Representative commands |
|---|---|
| `C6 09 1C 93` | `LOG_READ`, `MEM_WRITE`, `C_DIAG` |
| `32 02 66 90` | `ADJSTART`, `ADJEND`, `VIDEOLEVEL`, `PANELWB`, `DDS_DEBUG` |
| `0C 03 68 80` | `SET_AVCE_PARAM`, `EXEC_ECHO_BACK`, `GET_HW_LOG` |
| `A5 06 64 00` | `SET_DIAG_MODE`, `SET_DATA_AREA`, `SET_DATA`, `GET_DATA` |
| `5F 02 3D 00` | `SEN_MODE`, `FCT_MODE`, `DBG_MODE`, `HASP`, `RAM_READ`, `RAM_WRITE` |
| `66 01 3E 00` | `READ`, `WRITE` |

### Security Interpretation

The registry confirms that the firmware contains handlers or command identifiers associated with memory operations, diagnostic functions, calibration, and service modes.

However, the presence of a command name in this table does **not** establish that the command is remotely accessible, that it is enabled on every device, or that its execution is permitted in an unauthenticated session.

The meaning of the eight-byte descriptors has not yet been conclusively established. Their byte patterns should not be interpreted as privilege flags until the registration and dispatch code is traced.

The next verification target is the code that consumes these records and resolves command identifiers into executable handlers.

---

## 18. `adjCodeLevel` and Service Dispatch Architecture (`libsencore.so`)

Further analysis of `libsencore.so` identified the relationship between the Senser v2 authentication workflow, the active service dispatch table, and the `adjCodeLevel` state.

### Relevant Functions

| Function | VA | Observed role |
|---|---:|---|
| `NinThread` | `0xC838` | Receives and processes Senser v2 authentication commands |
| `WorkerThreadManager::onComplete` | `0xD3C4` | Processes authentication completion and updates service state |
| `Usb::onCompleteAuthenticationEv` | `0xDE3C` | Authentication completion event |
| `CmdDecode` | `0x17560` | Command decoding |
| `xxkick2` | `0x178DC` | KICK-stage processing |
| `xxhop2` | `0x17964` | HOP-stage processing |
| `xxstep2` | `0x17B38` | STEP-stage processing |
| `xxjump2` | `0x17CEC` | JUMP-stage processing |
| `SEN_SSL_GenerateRandomData` | `0x17F48` | Random-data generation |
| `SEN_SSL_GenerateDigestData` | `0x17F80` | Digest generation |
| `SEN_SSL_DecryptData_Using_RSA_PublicKey` | `0x18100` | RSA public-key verification/recovery operation |

### Authentication State

The analyzed code connects the HOP, STEP, JUMP, and KICK stages with the service authentication workflow.

The crypto-related imports include OpenSSL functions for random generation, SHA-256 digest operations, and RSA public-key processing.

The `WorkerThreadManager::onComplete` function updates service-related state, including:

- `appType`
- `pFunc`
- `adjCodeLevel`
- `terminal_change_function_is_disabled`

The observed code associates `pFunc` with level-specific dispatch tables (`pFunc_level_A`, `pFunc_level_B`, and `pFunc_level_C`) and uses the completion parameters to select the resulting service state.

### Important Distinction

A successful basic USB authentication event does not establish that the session has obtained a privileged service level.

This distinction is consistent with the previously observed device log: the initial Senser authentication reported success, while subsequent HASP, Backup, and memory-access operations failed.

The exact mapping between every authentication result, privilege level, and individual command still requires complete cross-reference analysis of the dispatch-table consumers.

---

## 19. Ghidra ELF Import and Address-Mapping Validation (`elf_c370800_full.elf`)

A separate forensic examination of the Ghidra project `elf_c370800_full.elf` identified an important limitation in the current analysis image.

### ELF Header Findings

The inspected image has the following header values:

- ELF class: ELF64
- Byte order: little-endian
- Machine: AArch64 (`183`)
- ELF type: `ET_REL` (`1`)
- Entry point: `0`
- Program-header offset: `0`
- Section-header offset: `0xA5D7F8`
- Section-header entry size: `64`
- Section count: `41`
- Section-name string-table index: `40`

The ELF is therefore a relocatable object rather than a conventional executable image with program headers.

### Ghidra Memory Blocks

The current Ghidra project reports:

| Block | Start | Size |
|---|---:|---:|
| `_elfHeader` | `0x00000000` | `0x40` |
| `unallocated_0` | `0x00000000` | `0xA5D7B8` |
| `_elfSectionHeaders` | `0x00000000` | `0xA40` |

The block sizes add up to the expected total image length, but this arithmetic alone does not establish the original file-offset mapping.

The bytes currently exposed through `_elfSectionHeaders` do not resemble a valid ELF section-header table: the first section does not decode as a valid `SHT_NULL` entry, and the resulting offsets and sizes are implausible.

### Analysis Limitation

The current Ghidra import should not yet be treated as a verified representation of the original ELF layout.

In particular:

- The apparent section-header block mapping remains unverified.
- The absence of executable memory permissions and recognized instructions is not proof that the original file contains no executable code.
- The command-table addresses are useful within the current analysis image, but should be cross-checked against the original file and its actual load or relocation model before being treated as runtime addresses.

The next step is to reconstruct the file-offset mapping and validate section headers independently against the original ELF bytes.

---

## 20. USB Service Access: Current Evidence and Remaining Questions

The combined Senser v2 and command-registry findings provide a more precise picture of the service interface.

### Established Observations

1. The firmware contains a structured registry of 57 service command records.
2. The registry includes diagnostic, calibration, mode-selection, memory-related, and logging command names.
3. `libsencore.so` contains a multi-stage authentication workflow involving HOP, STEP, JUMP, and KICK processing.
4. Authentication completion is connected to the active service dispatch state and `adjCodeLevel`.
5. A successful basic authentication event does not guarantee that privileged memory or backup operations will succeed.
6. The eight-byte command descriptors have not yet been fully decoded.

### Remaining Research Questions

- Which function consumes the 57-entry command table?
- How are the eight-byte descriptors interpreted?
- Where are individual command handlers registered?
- Which handler groups are available at each service level?
- How does `libJiritsu.so` route commands into `libsencore.so`?
- Which checks are performed between command decoding and the final handler invocation?
- Does the same command registry exist in other CXD90201-based products, and which entries differ by model?

### Current Conclusion

The available evidence supports a separation between command identification, authentication state, and final command execution.

The existence of a command identifier is not equivalent to permission to execute it. A reliable explanation of the service interface therefore requires tracing the complete path from USB packet reception through command parsing, authentication-state evaluation, handler selection, and response generation.

All findings in this section are based on static analysis. No modified firmware, authentication bypass, or device-side privilege escalation has been demonstrated.
---

## 21. MEM_WRITE Dispatcher — Potential Arbitrary 64-bit Write Vulnerability

### 21.1. Executive Summary

Static analysis of `elf_c370800.elf` identified a potentially security-critical memory-write operation associated with the `MEM_WRITE` command.

| Attribute | Finding |
|---|---|
| Command | `MEM_WRITE` |
| Command ID | `0x04F0` |
| Service ID | `0x931C09C6` |
| Candidate dispatcher | `0x13CB0` |
| Target register | `X21` |
| Write width | 8 bytes |
| Observed validation | NULL-pointer check |
| RAM-range validation | Not yet demonstrated |
| Server-side authorization | Not yet demonstrated |
| Overall status | High-priority vulnerability candidate |

The analyzed instruction flow reportedly performs an eight-byte write using an address held in `X21`. The currently identified validation appears limited to a NULL check.

If the address is request-controlled and no additional validation exists in the caller or surrounding dispatcher, this could constitute an arbitrary 64-bit write primitive.

### 21.2. Related Command Registry

The investigation identified a command-table representation in `elf_13a0f000.elf`.

- Eight copies of the `[service ID, command ID, name]` records were found.
- Six copies were located in `segment_0`.
- Two copies were located in `segment_1`.
- The `MEM_WRITE` record was identified as:
  - Service ID: `0x931C09C6`
  - Encoded command value: `0x800304F0`

The command-table cross-reference scan returned no direct XREFs. The examined switch tables covering `0x4001–0x4043` and `0x8001–0x8005` did not establish dispatch for this record.

Consequently, the command registry and the actual dispatcher must be treated as separate findings.

### 21.3. Binary Identification and Exclusions

| Binary | Investigation result |
|---|---|
| `myftm` | Not identified as the dispatcher; candidate address resolved outside a recognized memory block |
| `elf_13a0f000.elf` | Contains service/command/name records; direct dispatch not established |
| `elf_c370800_full.elf` | Raw image containing the `MEM_WRITE` string/record at `0x0069A040`; this location is not executable in the current Ghidra mapping |
| `elf_c370800_raw.elf` | Raw image; analysis incomplete |
| `subcpu2.bin` | Raw ARM64-related memory image in the current project; no matching `MEM_WRITE` or service identifiers found in the examined byte orders |
| `elf_c370800.elf` | Contains the candidate dispatcher at `0x13CB0` |

The results do not support treating `myftm`, `elf_13a0f000.elf`, or `subcpu2.bin` as the confirmed `MEM_WRITE` dispatcher.

### 21.4. Potential Security Impact

If the following conditions are all true:

1. `X21` is derived from externally supplied request data.
2. The write operation is reachable through the `MEM_WRITE` request.
3. No upstream or downstream validation constrains the destination address.
4. The dispatcher can be reached without an appropriate server-side authorization check.

Then
---
