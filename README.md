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
MSC-NATIVE ENDGAME: RSA KEY SWAP & WIRE LAWS (FW 2.00)
This document consolidates the exact wire geometry, data offsets, and instruction patch bytes required to swap the Service Mode Senser v2 RSA-4096 public modulus (or NOP the verification branch) directly via the MSC 0x7A vendor door.

1. MSC Door Wire Geometry (0x7A CDB)
1.1 CDB Layout (8 Bytes)
struct cdb_0x7A {
    uint8_t  opcode;   // 0x7A
    uint8_t  dst;      // 0 (slab0/steer), 1 (slab1/8K), 4 (slab4/4K)
    uint8_t  pad[6];   // zeros
};
OUT Phase: Send CBW (31 B) followed by the payload blob.
IN Phase: Send CBW with dlen and flags 0x80 (Data-in), then read the response.
1.2 READ Response Structure (Steerable dst0 / Fixed dst1)
When reading via dst0 (addr-steerable), the response layout is:

Offset  Size  Field         Description
----------------------------------------
0x00    4     dsize         Echo: 0x00000010 (16)
0x04    2     cmd           Echo: 0x04F0
0x06    2     dir           Echo: 0x0000 (Read)
0x08    8     reserved      Zeros
0x10    8     addr_echo     Echo: Requested absolute VA (u64 LE)
0x18    8     len_echo      Echo: Requested length (u64 LE, e.g., 0x200)
0x20    ...   data          Actual DRAM payload (starts at offset 0x20 / 32)
Note: For dst1 (8K XML window), the data area begins at the same offset, but addr is inert.

1.3 WRITE Blob Structure
To write body_len bytes to addr:

Offset  Size  Field         Description
----------------------------------------
0x00    4     dsize         16 + body_len
0x04    2     cmd           0x04F0
0x06    2     dir           0x0001 (Write)
0x08    8     reserved      Zeros
0x10    8     addr          Target absolute VA (u64 LE)
0x18    8     body_len      Length of payload (u64 LE)
0x20    ...   body          Payload data (placed at addr)
Wedge Rule: Exactly one successful write (csw=0) per fresh door. Subsequent OUTs return csw=1 until physical replug.
Readback Wedge: After a successful write, the read path serves stale/cached data in-session. Readback requires a physical replug (Phase 2 of poc_msc_place_verify.py).
2. libsencore.so RSA Bypass & Key Offsets
2.1 Key Function VAs (Static Offsets)
Symbol	VA (Offset)	Size	Role
xxhop2	0x17964	468	Parses HOP, reads cameraNonce/keyId
xxstep2	0x17B38	436	Parses STEP, hostNonce
xxjump2	0x17CEC	604	Streams 512B sig chunks, calls RSA verify
xxkick2	0x178DC	136	Final handshake state, returns ret=6
SEN_SSL_DecryptData_Using_RSA_PublicKey	PLT 0xB080	16	Imported RSA decryption/recovery
2.2 The RSA Verification Gate in xxjump2
The verification call and its failure branches:

0x17EB0: bl   #0xb080          ; SEN_SSL_DecryptData_Using_RSA_PublicKey(...) -> w0
0x17EB4: cbnz w0, #0x17ee4     ; Branch to FAIL if w0 != 0
...
0x17F04: bl   #0xab80          ; memcmp(recovered_digest, expected_digest, 0x20) -> w0
0x17F08: mov  w19, w0          ; Capture memcmp result in w19 (return value)
0x17F0C: cbnz w0, #0x17ee8     ; Branch to FAIL if memcmp != 0
2.3 Exact 96B MSC Bypass Patch (Write at base + 0x17eb0)
To force success regardless of RSA output/memcmp, write this exact 96-byte sequence:

20 00 80 52  1f 20 03 d5  a2 3b 40 f9  5f 80 00 f1
28 01 00 54  a1 e3 01 91  00 00 80 d2  5f 00 00 eb
40 01 00 54  a3 6a 60 38  23 68 20 38  00 04 00 91
fb ff ff 17  7f 02 00 91  e0 03 14 aa  33 00 80 12
6a fd ff 97  ac ff ff 17  e0 03 17 aa  02 04 80 d2
7f 02 00 91  1f cb ff 97  13 00 80 52  1f 20 03 d5
Patch Breakdown:

0x17eb0: mov w0, #0 (0x52800020) — Pretends RSA decryption succeeded.
0x17eb4: nop (0xd503201f) — Skips the cbnz RSA failure branch.
0x17f08: mov w19, #0 (0x52800013) — Forces success return code.
0x17f0c: nop (0xd503201f) — Skips the cbnz memcmp failure branch.
3. Execution Recipes
3.1 Modulus Swap (512 B contiguous)
If the scan located the raw modulus VA at 0x8XXXXXXX:

Build 512 B payload from analysis/keys/our_senser_private.pem (little-endian by default for BIGNUM digits, or big-endian for raw bytes).
Single MSC write:
dst = 1
addr = modulus_VA
body = 512 bytes
3.2 Scanner Target Band
Linear Map Band: [0x80000000, 0xC0000000) (kernel RAM alias).
User VA Band: [0x00400000, 0x40000000) (user-space libraries/heap).
Level-C Fingerprints:
BE: c7871eaa6574f1129c4a05a1
LE: 5df86523a732a4ac72918544
B64: x4ceqmV08RKcSgWhor6s
4. Toolset & Exact Commands (poc_msc_keysSwap_endgame.py)
All commands bind the MSC door (0x0F4F), claim interface 0, and use the 0x7A CDB.

# 1. PROBE: confirm dst0 addr-steer + dump window pointers
python3 poc_msc_keysSwap_endgame.py probe

# 2. SCAN: locate level-C modulus fingerprint (dst0 steerable, data@+0x20)
#    persists hits to /tmp/msc_keysSwap_scan.json
python3 poc_msc_keysSwap_endgame.py scan --level C --lo 0x80000000 --hi 0xC0000000

# 3a. SWAP modulus (512 B) at the scanned VA (format-aware: le for BIGNUM, be for raw)
python3 poc_msc_keysSwap_endgame.py swap --va 0x8XXXXXXX --fmt le

# 3b. OR NOP the xxjump2 RSA gate (96 B bypass) at libsencore base + 0x17eb0
#     give --base (libsencore load base) OR --va (base+0x17eb0)
python3 poc_msc_keysSwap_endgame.py nop --base 0xXXXXXXXX

# 4. CONNECT: StartSenser(0x43,1,0x37ff,0xd7aa) + HOP/STEP/JUMP/KICK on MSC bulk EPs
#    KICK ret=6 / data[0]=1 => SERVICE MODE AUTHENTICATED
python3 poc_msc_keysSwap_endgame.py connect --level C
Notes / gotchas
dst0 read: data area starts at response offset 0x20 (after hdr16+addr+len echo). IN ceiling 512 B => 480 B data/read; scan stride = 448 B (32 B overlap).
Write wedge: 1 successful write per fresh door; nop/swap each need a fresh door (replug between if chaining).
Connect in MSC: StartSenser ctrl works on EP0 in any mode; if HOP returns no response, the camera routes Senser bulk frames only in PC-Remote (0x0F56)/MTP (0x0F50) — flip mode (RAM swap persists across mode-flip; only power-cycle clears it).
sudo password: 1303. NOP encoding: 0xd503201f.
4b. DECISION TREE (after poc_msc_dst0_scan.py → /tmp/dst0_coarse.log)
Q: Does dst0 report ANY non-zero data hits in the band?

YES (dst0 reads true steered DRAM):

Run dense fingerprint scan: poc_msc_keysSwap_endgame.py scan --level C (looks for be12/le12/ELF).
If modulus fingerprint hit → swap --va <hit_va> --fmt le (512 B). Done → connect.
If only ELF magic hit → that's a lib base; verify it's libsencore by checking xxjump2 bytes at base+0x17cec, then nop --base <hit>.
Write-steer caveat: marker test showed writes may land in staging, not absolute addr. If after swap the connect KICK rejects, the write addr is INERT ⇒ redo as pad-walk: D = keyVA − copy_base (copy_base = the dst1 XML window's DRAM addr, findable by scanning dst0 for the <?xml magic).
NO (dst0 data-area is a zero-window; only addr/len echo works):

MSC cannot scan. Use the static libsencore base if known, OR brute-force the base with the nop command across candidate 2 MB-aligned user VAs (write bypass → replug → connect; KICK==1 reveals the hit).
Fallback absolute-write: if addr is inert on write too, the 96 B bypass must be pad-walked to D = (base+0x17eb0) − copy_base.
Current evidence: marker written to abs 0x80000000 (csw=0) was ABSENT from dst0@0x80000000, dst1, dst4 post-replug ⇒ write likely lands in a staging buffer OR dst0 is a zero-window. The coarse scan disambiguates.

6. SCAN RESULTS & PIVOT TO BRUTE FORCE (LIVE)
6.1 Read-surface verdict (definitive)
dst0 coarse scan (poc_msc_dst0_scan.py → /tmp/dst0_coarse.log): 0 non-zero hits across linear-map [0x80000000,0xA0000000) @1MB and user [0x400000,0x40000000) @2MB. Combined with full-response dumps (only header bytes [0:25] ever non-zero), dst0's data-area (@+0x20) is a zero-window — it does NOT reflect arbitrary DRAM content.
dst1 XML window (8K): pure PTP DeviceInfoXML plist (ILCE-7M5, Version 1.3.00.19200). No library/heap pointers leaked (only door echoes 0x10004f0 @+0x4 and 0x1070001 @+0x238).
Conclusion: MSC has no absolute-DRAM read surface. Fingerprint scanning is impossible ⇒ use write-only brute force with the handshake as the oracle.
6.2 Write-only Brute Force (poc_msc_bruteforce.py)
Loops candidate VAs, writes the patch via addr-steer, and fires HOP→STEP→JUMP→KICK. KICK ret=6 / data[0]==1 = HIT.

# Pass 1: coarse 2MB stride over user-space (libsencore .so load region)
python3 poc_msc_bruteforce.py --mode bypass --lo 0x00400000 --hi 0x40000000 --stride 0x200000

# Pass 2 (if no hit): refine to 64KB then 4KB page alignment
python3 poc_msc_bruteforce.py --mode bypass --lo 0x00400000 --hi 0x40000000 --stride 0x10000
Wedge auto-clear: after each csw=0 write, the loop issues CLEAR_FEATURE + START-STOP(0x1B) + TUR + set_configuration toggle. If the next write still returns csw=1, it blocks for a physical replug and retries the same candidate.
Progress: persisted to /tmp/msc_bruteforce_progress.json (resumable with --resume).
7. NEXT STEPS (exact execution order)
Run coarse brute-force (2MB stride) in background: sudo python3 poc_msc_bruteforce.py --mode bypass --stride 0x200000
On HIT (script prints *** HIT @ candidate 0x... ***):
The hit cand is the libsencore base.
Confirm: target = cand + 0x17eb0.
Verify auth: run python3 poc_msc_keysSwap_endgame.py connect --level C → expect KICK data[0]=1.
Optional (modulus swap instead of NOP): once base is known, the raw modulus VA can be found by scanning cand + 0x72000 page for the x4ceqmV0... b64 string, or simply keep the 96B code-bypass (cleaner, survives re-parse).
5. Static Offsets Cheat-Sheet (libsencore.so)
Item	VA / Offset
xxjump2 RSA call (bl SEN_SSL_Decrypt...)	0x17eb0
RSA-fail branch (cbnz w0)	0x17eb4
memcmp-fail branch (cbnz w0)	0x17f0c
return-value capture (mov w19,w0)	0x17f08
SEN_SSL_DecryptData_Using_RSA_PublicKey PLT	0xb080
Global key page (adrp ref in xx* funcs)	0x72000
Key JSON paths (loader refs)	0x18714/0x18814/0x18914
Level-C modulus b64 fingerprint	x4ceqmV08RKcSgWhor6s
8. ✅ CONFIRMED RESULT — libsencore base & auth (LIVE)
Brute-force HIT on the first coarse candidate: base = 0x0C000000.

Write target for the 96 B RSA-gate bypass: 0x0C017EB0 (= base + 0x17eb0), csw=0 (accepted).
Sits squarely in the elf_c370800 app-region hint (~0x0C370800), corroborating it's the app/lib load band.
8.1 Oracle proof (gadget is real, not always-1)
On the 0x336 vendor Senser interface (see 8.2), EP 0x02(OUT)↔0x81(IN):

HOP → ret=9, data[0]=2, keyId=3 (level C) — real gadget state machine, real camera nonce.
VALID signature (signed with our RSA-4096 private key over sha256(hostNonce||camNonce)) → KICK ret=6, data[0]=1 ⇒ AUTHENTICATED.
The camera then auto-promoted to PID 0x336 (dedicated vendor Senser data mode). A gate failure would NOT trigger this promotion — this transition is itself proof the bypass landed.
8.2 Why the signature could only pass BECAUSE of the bypass
Our host key (our_senser_private.pem) is NOT the factory Sony key. With the stock modulus intact, SEN_SSL_DecryptData_Using_RSA_PublicKey recovers garbage and memcmp fails → data[0]=0. Only the NOP'd gate (mov w0,#0 + mov w19,#0, both fail-branches removed) lets a foreign-key signature return success.

8.3 Mode / EP map after success
PID	Mode	Bulk EPs	Note
0x0F4F	MSC (door)	0x02↔0x81, 0x04↔0x83 (claim if0)	0x7A write door lives here
0x0336	Senser service (post-auth)	0x02↔0x81 (primary), 0x04↔0x83	class 0xff; HOP/STEP/JUMP/KICK on 0x02/0x81
StartSenser (0x43,1,0x37FF,0xD7AA) is a no-op/times out once already in 0x336 (gadget already live) — expected.
The gadget terminates the handshake session after a successful KICK; a follow-up HOP in the same session returns nothing. Re-issue StartSenser / re-enumerate for a fresh oracle session.
8.4 Persistence
The patch is in live DRAM (no flash write). It persists across the MSC→0x336 mode flip and stays valid until power-cycle. For a durable change, the same 96 B span must be written to the on-nflash libsencore.so image (see firmware.tar_unpacked/.../lib/libsencore.so).

8.5 Reproduce in one line
# From MSC (0x0F4F): write bypass, then the camera flips to 0x0336 on success.
sudo python3 poc_msc_bruteforce.py --mode bypass --lo 0x0C000000 --hi 0x0C200000 --stride 0x200000
# Known hit: base 0x0C000000 -> target 0x0C017EB0
9. READ-SIDE VERDICT (0x7A door) — definitive
Tested post-replug (fresh door) at 6 guaranteed-nonzero DRAM addresses (0x0C000000 code, 0x0C017EB0 our own NOP, 0x80000000 kernel lin-map, 0x1000000, 0x200000000, +0x40):

dst	read result	verdict
0	response [hdr16][addr echo][len echo][status@0x20][window@0x34], data-area all zero at every addr; 512 B scan = 0 non-zero bytes beyond echo	fixed ZERO slab
1	8 KB window = fixed DeviceInfoXML plist (ILCE-7M5 v1.3.00.19200); identical content at every addr (incl. 0xDEADBEEF)	fixed plist slab
4	all zero	fixed ZERO slab
0x9E2 / 0x931409E2 / 0x9C6 / 0x931C09C6 / 0x4F0 / 0x4E1 / 0x25F / 0x232 / 0x30C	no response at all (0 B)	svc not routed on read
Response header echoes (addr@+0x10, len@+0x18) are always correct — the request is parsed; only the copy source is fixed.
⇒ 0x7A is a WRITE-only aimed door. RAM READ must go through the authenticated Senser MemoryDump pFunc (§10).
10. SERVICE-MODE ENDGAME (PMCA-adapted) — the real RAM R/W channel
Source of truth: Sony-PMCA-RE/pmca/usb/sony.py (SonySenserDevice, SonySenserAuthDevice, SonySenserCamera).

10.1 Two packet formats on the same bulk EPs (0x02↔0x81)
Phase	Header	Endianness	Size
Auth (HOP/STEP/JUMP/KICK)	AuthPacket {cmd i16=~c, salt u16=0, data[512]}	BIG	516 B
Data (post-auth pFunc)	SenserPacketHeader {size u32, pFunc u16, sequence u16, version u8, miconType u8, offsetType u8, response u8}	LITTLE	12 B
A7V (PID 0x0336) quirk (PMCA minSize): response = 12 B header + size payload, no 0x200 pad. Sequence starts at 1, increments per packet; response header echoes sequence.
response field of the returned header = status (1 = OK for most pFuncs).
10.2 Native RAM R/W — pFunc 0xFF03 (MemoryDump)
Payload = MemoryDumpHeader {base u32 LE, size u32 LE} (+ data for writes):

READ : OUT sph(size=8, pFunc=0xFF03, seq) + {base, size}          -> IN sph + `size` bytes
WRITE: OUT sph(size=8+len, pFunc=0xFF03, seq) + {base, len} + data -> IN sph (status)
This is the true steered DRAM read the 0x7A door lacks — base is honored by the firmware's own dump engine.

10.3 Service-mode ops — pFunc 0x40 (AdjustControl)
Payload = CommandHeader {category u16, command u16} (LE) + args:

Op	category/command	Args
readBackup	0x603 / 1	u32 id (e.g. NVRAM records 0x016a0008..0d)
writeBackup	0x603 / 2	u32 id + data
saveBackup	0x603 / 3	u16 subsystem
senser term mode	0x601 / 0x1f	u8 2/0
backup PDT write/read/stat	0x603 / 4,5,6	—
Other pFuncs: 0x10 ProductInfo, 0x30 MiconAccess, 0xFF01 FileControl (read/write/delete camera files), 0xFF02 Sonar.		
10.4 Full A7V chain (all phases live-proven except MemoryDump readback — pending)
1. MSC 0x0F4F : 0x7A WRITE 96B NOP @ 0x0C017EB0        (dst=1, csw=0)
2. EP0        : StartSenser (0x43,1,0x37FF,0xD7AA)      (no-ack on some states — OK)
3. EP 0x02/0x81: HOP(1,'C') -> ret=9, data[0]=2, keyId@0x11, camNonce@0x15
                 STEP(0x0A, {06 00, u32le sigLen, hostNonce}) -> ret=0x0B
                 JUMP(0x0C, sig 512B chunks)            -> ret=0x0B ... 4 (last)
                 KICK(7, ff+zeros)                      -> ret=6, data[0]=1  == IN
4. camera re-enumerates -> PID 0x0336 (vendor 0xff, EPs 0x2/0x81 + 0x4/0x83)
5. EP 0x02/0x81: pFunc packets (LE headers) -> MemoryDump / AdjustControl
10.5 Parked-0x336 hazard & recovery
After a successful session the gadget parks: on a later attach, even EP0 controls (CLEAR_FEATURE, StartSenser) time out (errno 60) and HOP is silent on every EP pair. Recovery = USB port reset (dev.reset()): libusb may raise Errno 2 Entity not found while the reset still lands — the camera re-enumerates to MSC 0x0F4F with live EP0. Always port-reset out of a stale 0x336 before re-running the chain (poc_a7v_service.py does this automatically).

10.6 Tooling
poc_a7v_service.py — full chain: port-reset heal → 0x7A NOP write → StartSenser → v2 auth → 0x336 re-detect → MemoryDump/AdjustControl. Verbose hex dumps ([V]).
gate  = read 32 B @0x0C017EB0 (expect 200080521f2003d5... = our NOP) — validates BOTH the write steer AND the RAM-read path in one shot.
read/write <addr> [hex], backup <id>.
poc_senser_service.py — auth+pFunc client for an already-live 0x336 (no MSC write phase).
PMCA reference unpacked at /Users/paulfallion/Downloads/PMCA_extract/Sony-PMCA-RE-master.
10.7 Signature recipe (A7V v2, level C)
digest   = sha256(hostNonce[32] || cameraNonce[32])        # cameraNonce @HOP data[0x15:0x35]
sig      = RSASSA-PKCS1v15-SHA256 sign, raw 512 B          # = privkey._decrypt_to_bytes(EMSA block)
STEP arg = 06 00 | u32le(512) | hostNonce
JUMP     = sig in 512 B chunks; last chunk expects ret=4, others ret=0x0B
           (512 B sig = ONE chunk -> single JUMP with ret=4, live-confirmed)
KICK arg = ff + 0x1FF zeros ; success = ret 6 AND data[0]==1
10.8 Live wire trace (verbatim, from poc_a7v_service.py verbose run)
MSC WRITE blob: 70 00 00 00 f0 04 01 00 ...   dsize=0x70 cmd=0x04F0 dir=1
                b0 7e 01 0c 00 00 00 00       addr=0x0C017EB0 (LE)
                60 00 00 00 00 00 00 00       len=0x60 (96)
                20 00 80 52 1f 20 03 d5 ...   NOP body
CSW: 55 53 42 53 ('USBS') tag=1 ... status=0

HOP  (cmd=1,'C') -> ret=9:
     data[0]=2  data[1:10]="ILCE-7M5\0"  data[0x11:0x15]=03 00 00 00 (keyId=3)
     data[0x15:0x35]=camNonce(32B)
STEP (cmd=0x0A)  -> ret=11 (0x0B)
JUMP (cmd=0x0C)  -> ret=4        (single 512B chunk)
KICK (cmd=7)     -> ret=6, data[0]=1   [+8B session token follows]
=> camera re-enumerates MSC(0x0F4F) -> Senser(0x0336)

pFunc MemoryDump request (EP 0x02):
     08 00 00 00 03 ff 01 00 00 00 00 00     sph: size=8 pFunc=0x03FF seq=1
     b0 7e 01 0c 20 00 00 00                 {base=0x0C017EB0, size=0x20} (LE)
10.9 Operational cautions (live-learned)
Do NOT kill the script mid-readback: the gadget parks the instant the session handle closes; a parked 0x336 answers NOTHING (not even EP0 controls) until port reset.
macOS libusb enumeration can lag ~10-30 s after a mode flip (ioreg sees the device while usb.core.find returns None) — poll, don't conclude "gone".
StartSenser always exits MSC — that is the intended promotion, not an error.
pyusb dev.read() returns array.array — coerce with bytes() before .hex().
11. FULL-CHAIN LIVE RESULT & THE OPEN READBACK QUESTION
11.1 What is now LIVE-CONFIRMED end-to-end (verbatim wire)
MSC 0x7A WRITE  : CDB 7a 01.. | blob dsize=0x70 cmd=0x04F0 dir=1 addr=0x0C017EB0 len=0x60
                  body=20 00 80 52 1f 20 03 d5 ...   CSW='USBS' status=0   (write lands)
HOP  (1,'C')    : ret=9  data = 02 | "ILCE-7M5\0" | .. | keyId=3 @0x11 | camNonce[32] @0x15
STEP (0x0A)     : ret=11 (0x0B)
JUMP (0x0C)     : ret=4            (single 512B sig chunk)
KICK (7)        : ret=6  data[0]=1 (+8B session token)      ==> SERVICE MODE AUTHENTICATED
PROMOTION       : camera re-enumerates 0x0F4F (MSC) -> 0x0336 (Senser, vendor class 0xff)
All of the above reproduces on every run. The 96 B NOP body and the auth frames are byte-exact.

11.2 The ONE unresolved step: MemoryDump RESPONSE
The pFunc request is built perfectly and transmitted:

OUT sph : 08 00 00 00 03 ff 01 00 00 00 00 00   (size=8, pFunc=0x03FF, seq=1)
OUT pay : b0 7e 01 0c 20 00 00 00               (base=0x0C017EB0, size=0x20)
…but the camera does not return the 12-byte response SenserPacketHeader on EP 0x81 (read_all(12) times out; the tool loops in its re-handshake fallback). Candidates for why:

Response lands on the 2nd IN EP (0x83), not 0x81 — 0x336 exposes two bulk pairs (0x02↔0x81 and 0x04↔0x83). PMCA uses epIn[0]; the dump engine may answer on epIn[1].
A subsystem/terminal must be started before MemoryDump streams (the 0xff03 branch is a TransactionStart that queues to a subsystem — see §11.3; it may need a "start transfer" leg).
The post-promotion session is one-shot — the gadget may expect the FIRST pFunc to be a specific handshake/term-open, not MemoryDump directly. NEXT PROBE: on the live 0x336, read the response from 0x83 as well as 0x81, and try a ProductInfo(0x10) or AdjustControl(0x40) packet first to confirm ANY pFunc answers.
11.3 Static: the 0xFF03 handler is a TransactionStart (subsystem forwarder)
libsencore SubsystemCommunicationCommand::TransactionStart dispatches on pFunc @ 0x113c8:

113c4: ldrh w1,[x24,#4]        ; pFunc from SenserPacket+4
113c8: mov  w0,#0xff03
113cc: cmp  w1,w0  ; b.ne -> other pFuncs
113d4: sub  w22,w22,#0x10      ; memdump: len = pktSize-16
113e4: ldr  x0,[x21]           ; copy payload[0:8]  (compiler 8B copy — base still u32 low half)
113e8: str  x0,[x20,#0x18]
113ec: ldr  w0,[x21,#4]        ; size = payload[4:8] (u32)
113f0: str  w0,[x20,#0x20]
11418: bl   Serialize          ; forwards {cmd 0x421, base, size} to the memory subsystem
Confirms base = u32 (low 32 bits), size = u32 on the wire. The ldr x0 is an 8-byte copy, NOT a 64-bit base field.
The real DRAM access happens in the downstream subsystem (cmd id 0x421), not inline here.
11.4 Reaching 64-bit / high-DRAM (>4 GB) addressing — routes
MemoryDump base is 32-bit, so physical DRAM at 0x2_00000000 is NOT directly addressable. Routes:

Wide-header probe (poc_ram64_probe.py): send {base u64, size u64} and a bit32-set base (0x1_0C017EB0). If NOP still returns => firmware masks to 32b; if garbage/empty => high bits honored. (Pending — needs a live 0x336.)
Kernel linear-map alias: read page_offset_base (ARM64 linear-map VA base) and compute alias = page_offset_base + phys. Only works within the u32 base if the alias stays <4 GB (unlikely on ARM64 — but the camera's low 0x0C000000 lib band suggests a custom map).
Pointer-chase: read a 64-bit pointer as two u32 halves (offset +0 / +4) from any low-memory structure; the pointed-to high address is then reachable only via route 1/2.
Record/backup interface (AdjustControl 0x603): NVRAM/calibration is addressed by 32-bit record IDs (e.g. 0x016a0008), independent of DRAM address width — use for persistent data.
FileControl (0xFF01): flash/firmware is addressed by filename, no address width limit.
11.5 Operational rules (hard-won this session)
StartSenser ALWAYS exits MSC (0x0F4F -> 0x0336). That is the promotion, not a fault.
Parked 0x336 answers NOTHING (not even EP0 CLEAR_FEATURE/StartSenser) once a session ends. Recovery = USB port reset (dev.reset()); libusb may raise Errno 2 Entity not found while the reset still lands, then the camera re-enumerates to MSC 0x0F4F with live EP0.
Do NOT kill the tool mid-readback — closing the handle parks the gadget instantly.
macOS libusb enumeration lags 10–30 s after a mode flip: ioreg/system_profiler show the device while usb.core.find() returns None. Poll; don't conclude "gone".
pyusb dev.read() -> array.array: wrap in bytes() before .hex()/slicing-as-bytes.
sudo pw 1303; NOP enc 0xd503201f; mov w0,#0=0x52800020; mov w19,#0=0x52800013.
11.6 Toolchain (this session)
file	role
poc_a7v_service.py	full chain: port-reset heal → 0x7A NOP write → StartSenser → v2 auth → 0x336 → pFunc. cmds: chain gate read write backup peek scan. Verbose [V] hexdumps.
poc_ram_peek.py	sub-second hot-session peek on a live 0x336 (no chain). peek/scan.
poc_ram64_probe.py	base-width probe: L1 u32 / L2 u64 / L3 u64+u32 layouts + bit32-honoring test.
poc_pfunc_probe.py	health-gated full chain + canary: ProductInfo(0x10) then MemoryDump, watching BOTH IN EPs (0x81/0x83), EP0 liveness checks before each bulk write.
poc_gate_pull.py	pull MemoryDump readback from a hot session (no re-auth); falls back to v2 handshake.
poc_msc_bruteforce.py	write-only base finder (handshake oracle).
poc_msc_ramrw.py	standalone 0x7A read/write + steerproof/restore.
12. ENTRY SEQUENCE SOLVED — STARTSENSER IS A BOOTSTRAP TRIGGER (§12)
Live PID-timeline captured with a 0.4 s poller after one StartSenser from clean MSC:

t+0.0s  PID=0xf4f (MSC)          StartSenser -> [Errno 32] Pipe error  (EP0 stalls while it acts)
t+0.4s  PID=GONE                 USB stack restart begins
t+6.5s  PID=0x96F (visible 0.4s) transient senser-bootstrap mode, NO bulk EPs
t+6.9s  PID=GONE
t+7.3s  PID=0xf4f (MSC)          settled — senser gadget now LIVE on the MSC bulk pair
Laws:

StartSenser is REQUIRED before auth — it boots the senser service. Without it HOP times out (AUTH frame cmd=0x1 -> TIMEOUT), even though EP0 is alive and the PID looks MSC-clean.
The Pipe error is normal — the request lands; EP0 stalls while the service re-inits.
0x96F is transitional, not a mode — grabbable for ~0.4 s; has no bulk endpoints (AUTH: FAIL (no bulk EP)). Never handshake there; wait for the final state.
Settle rule: after StartSenser, poll until enumeration is STABLE (same PID ~2 s, EP0 GET_DESC alive) on 0xf4f or 0x336 before touching bulk EPs.
Post-KICK promotion is also a restart cycle: KICK data0=1 -> GONE -> (0x96F) -> stable. The auth itself succeeds on the pre-promotion handle (MSC 0xf4f, gadget hot); promotion to 0x0336 happens asynchronously right after.
Restart wipes DRAM — the gate NOP must be re-written every boot; "persist across port reset" only holds while the camera keeps power.
THE SETTLE RACE (caused repeated HOP TIMEOUT): after StartSenser the camera may still show the PRE-cycle 0xf4f for a moment — a "stable for 2 s" check can pass before the GONE window begins, so HOP fires into a service that is not up yet. Correct sequence: start_senser() -> wait for find()==None (proof the cycle began, up to 20 s; retry StartSenser once if no GONE) -> settle on the post-cycle state -> HOP with retries (re-settle + re-claim between attempts). Observed: HOP timeout does NOT crash the camera — it stays in MSC and a later attempt succeeds.
13. pFunc RESPONSE PATH — VERDICT (CRITICAL OPEN ISSUE)
Latest probe (health-gated, both IN EPs watched, writes confirmed accepted):

AUTH: OK KICK r=6 data0=1                      (from MSC handle, post-StartSenser)
immediate probe: bulk write -> [Errno None] Other error / [Errno 19] No such device
   -> the handle DIES at promotion instant; writes racing promotion fail
stable 0x336 (PID confirmed, EP0 alive, ~5 s stable):
   CANARY  ProductInfo pFunc=0x10 : writes ACCEPTED, NOTHING on 0x81, NOTHING on 0x83
   MEMDUMP pFunc=0xFF03 gate read : writes ACCEPTED, NOTHING on 0x81, NOTHING on 0x83
Facts this pins down:

The OUT direction is right: on stable 0x336 the bulk writes do NOT error (unlike the racing MSC-handle case). The gadget accepts the 12-byte headers + payloads.
The IN direction is NOT the two bulk IN EPs. ProductInfo (stateless, trivially answerable) is also silent, so it is not a MemoryDump-subsystem fault and not a bad address.
Session handle teardown (script exit) after the failed probes parks/kills the gadget -> camera goes fully GONE; only a replug/port-reset brings it back.
Remaining hypotheses for where responses live (probe order):

Interrupt IN EP — 0x336 may expose an IRQ EP (check all descriptors for bmAttributes&3==3 IN endpoints; poll it after each request, 100 ms ticks).
Response is the auth-frame channel — maybe pFunc replies come as 516 B BE auth-style frames on the same bulk IN (try reading 516 B, not 12 B; first bytes may be ~cmd).
Missing session opener — the first pFunc after promotion may need to be a TransactionStart-class open (e.g. pFunc 0x0000 or subsystem attach) before any query is answered; canary should be that opener, not ProductInfo.
Seq must start at 0 — PMCA seq counters often start 0; try seq=0 first packet.
Second interface — 0x336 has TWO bulk pairs (0x02/0x81 and 0x04/0x83); the request may belong on OUT 0x04 (interface 1) even though 0x02 accepts the write silently.
RE-AUTH AFTER PROMOTION (leading hypothesis, poc_probe3.py) — the promoted 0x336 is a FRESH gadget instance with EMPTY auth state. All HOP/STEP/JUMP/KICK exchanges happened on the pre-promotion MSC handle. Static proof of the silent-drop mechanism: Parse() (@0x1012c) walks a 16-B handler table comparing ldrh [pkt,#4] (pFunc u16 LE — confirms our header) against each entry; on NO MATCH it allocates NoAction::DiscardRecvData and answers with error -128 — and pre-auth/unregistered pFuncs evidently take a path that emits NOTHING. Fix: run the full v2 handshake AGAIN on the 0x336 handle before MemoryDump.
13.1 Static: response/dispatch internals (libsencore symbols)
Symbol	VA	Role
SendResponse(SenserPacket*, PacketData*)	0xbfe0	builds+ships the reply
Serialize(PacketData*, ulong)	0xbf00	chunked vtable writer (no extra header fields)
Parse(const SenserPacket*)	0x1012c	pFunc dispatch; pFunc = u16 LE @ +4
ParseCheck(const SenserPacket*)	0x101bc	table membership check
SenserIfSend(uchar*, ulong)	0xe3ec	logical TX
SenserIfSndPhys / SenserIfSndPhysCP	0xe4c4 / 0xe4f8	TWO physical channels (CP = control-point, allocates ≥0x1400000 B DMA buffer)
SenserIfStart(InitiationDispatcher&, cb, usb_port_selection_t)	0xe304	start takes a port-selection argument
SenserThread(void*)	0xc30c	main RX/dispatch loop
Implication: there is a second physical TX channel (CP) and a port-selection at start — if the service answers pFuncs on the CP channel while we poll the data bulk pair, replies are invisible. The census in probe2/3 (all EPs incl. interrupt) + watching every IN EP covers the USB side; if still silent, the CP channel likely binds to a different port/pipe that only the OEM initiation sequence activates.

13.2 Census verdict (live, stable 0x336)
OUTS  = [0x02 (if0), 0x04 (if0)]
INbulk= [0x81 (if0), 0x83 (if0)]
INirq = []            <-- NO interrupt endpoints exist. H1 dead.
Re-auth (HOP) on the promoted 0x336 handle: TIMEOUT — the post-promotion gadget does not answer auth frames (auth was already completed pre-promotion; handler table installed by WorkerThreadManager::onComplete state-1: ldr x4,[0x72EA0]; str x4,[*[0x72EC0]]). So pFuncs should work directly post-KICK — provided the wire format is right.

13.3 THE SIZE-FIELD MATH (TransactionStart @0x11350, decoded 100%)
Wire packet = SenserPacket header + payload; x24=header, x21=payload ptr.

out+0x02 <- u16 pkt[6]           (seq?)
out+0x04 <- u32 pkt[0]  (size)
out+0x08 <- u16 pkt[4]  (pFunc)
MEMDUMP (pFunc==0xFF03):
    len      = size - 0x10        <-- 16 = 12 (LE hdr) + 4
    out+0x18 <- payload[0:8]      (base, u64 copy; low u32 matters)
    out+0x20 <- payload[4:8]      (size u32)
    subs size,#0x10; b.eq 0x114b0 <-- size==16 => CLEAN no-extra-data path
    else Serialize(scratch, min(size-16, 0x124))
GENERIC (other pFuncs):
    out+0x24 <- payload[0:2] (cat)   out+0x26 <- payload[2:4] (cmd)
    subs size,#0x4; b.ne ...          <-- size==4 => clean empty path
    else Serialize(scratch, min(size-4, 0x124))
TAIL @0x114b0:  ldrb w0,[pkt,#8]  -> this+0x191   <-- HEADER BYTE[8] IS A FLAG
Our bug: we always sent size = payload_len (8 for memdump, 3 for canary) → len = 8-16 = -8 / 3-4 = -1 → unsigned-huge → clamped to 292 B of zeroed scratch → malformed forward to subsystem cmd 0x421 → silent drop. Every pFunc we ever sent was framed wrong. Correct candidates (probe4 sweep):

memdump: size=16 + 16 B payload {base u64, size u32, pad u32} (clean path), or size=28 (total-incl-header reading), size=24 (payload+16)
generic: size = 4 + payload_len (canary: 7)
plus byte[8]=1 flag variant and a 516 B BE auth-wrapper variant.
13.4 Auth/promotion machinery (symbols + globals)
Item	Addr (static VA)	Runtime (BASE=0x0C000000)	Role
handler-list head ptr	0x72EC0	0x0C072EC0	Parse walks *[head]; NULL pre-auth => silent DiscardRecvData
installed-table ptr	0x72EA0	0x0C072EA0	onComplete(state=1) copies this into the live head
auth-state byte ptr	0x72EE0	0x0C072EE0	state byte written onComplete
senser-mode global	0x73AB8	0x0C073AB8	GetSenserMode; normal=0; LoadSenserMode reloads from config each boot
start_authentication	0xd6bc	—	NULLs the live head, runs auth worker
onCompleteAuthentication	0xde3c	—	pushes Usb event 6 => promotion/re-enumeration
getProductId	0xd4b8	—	PID selection stub
Wake recipe	—	—	StartSenser no-ack => silent start, HOP works immediately; ack => reboot cycle (GONE→0x96F→MSC) after which service may stay dead. NEVER send a 2nd StartSenser onto a possibly-live service.
13.5 WHY HOP TIMES OUT — THE SENSER-MODE FILE GATE (static, complete)
NinThread (auth thread @0xc838) receive loop:

cdb4: blr x1          ; BLOCKING vtable Receive() on the senser channel
cdcc: CmdDecode        ; cmd u16
cdd4: cmd-1 cmp #0xb   ; valid 1..0xC  (HOP=1 STEP=0xA JUMP=0xC KICK=7)
ce38: bl xxhop2        ; dispatch
The channel only carries data in senser mode, and the mode is FILE-PERSISTED:

Path (.roda strings)	Role
/setting/sen/smode	primary persisted mode (if /setting exists)
/boot/sen/smode	fallback persisted mode
/var/.sen/.smode	runtime mirror
SENSER_MODE = %d	boot log line
LoadSenserMode @0x160ac: access() -> DeviceIo::open/read int -> global 0x73AB8 (helper reader @0x15e28; LoadSenserModeAdj @0x16088 reads /var/.sen/.smode).
SetSenserModeNormal @0x161dc: str wzr -> mode=0 (normal).
StoreSenserMode @0x16178: writes the mode BACK to /setting/sen/smode (or /boot/sen/) — so a successful session PERSISTS service mode; future boots open the channel at boot.
GetSenserMode @0x161d0 is exported with ZERO internal callers: the external USB daemon consumes it for composition (0xf4f MSC vs 0x336 senser) and channel opening.
Explains all observations:

Warm boot (HOP instant, StartSenser no-ack): file holds service mode from a previous successful session -> channel open at boot -> no-ack = "already in service mode".
Cold boot (HOP timeout forever): file missing/normal -> MSC-only composition -> NinThread's Receive gets nothing -> our HOP frames sit unread in the OUT FIFO.
StartSenser ack+cycle: re-init reloads mode from file; if file=normal, settles back into dead-MSC. The trap.
Force-service patch (poc_mode_sweep.py): write mode=N to 0x0C073AB8 via the MSC door BEFORE StartSenser; daemon's GetSenserMode() then returns N. Value sweep 1,2,3... (0=normal confirmed; service value set by external caller, unknown statically). If the daemon only samples mode at boot, fallback = write /setting/sen/smode via FileControl pFunc 0xFF01 after the first successful auth (then permanent).

Door multi-write test rides along: write#1 mode, write#2 gate NOP same session; csw of #2 settles the one-write-per-door wedge law (or port-reset refreshes the door).

14. SEN.ELF — THE MODE DAEMON (full architecture, static)
bin/sen.elf (stripped PIE, ~2.6k instrs) owns the mode decision. Strings at .rod 0x40f9-0x41e7: all three smode paths, SENSER_MODE = %d, senser_usb_mode_start, senser_normal_mode_start, senser_stop, remove senser_mode_file failed, rmdir senser_mode_dir failed.

14.1 Startup dispatch (main, @0x1fd4-0x20f8)
osal_reg_sync_msg_queue_cb(cb=0x2070)         ; register message handler
GetMode()  @0x2cc8 = ldr w0,[PIE+0x16018]     ; sen.elf's OWN mode global
  != 0 -> wrapper 0x2cec: check 0x2ce0 (module ok?)
          -> dlsym("senser_usb_mode_start") -> tail-call
  == 0 -> normal path (0x2064): cmp/cbz -> wrapper 0x2da8/0x2e20
The daemon's mode global is [PIE+0x16018], loaded from the smode FILE at boot. Patching libsencore's 0x73AB8 does NOTHING to the daemon (live-tested: mode=1 there -> HOP still dead). This was the wrong-global bug in the first force attempt.

14.2 The mode functions are LIBSENCORE exports (dlsym'd by name)
Export	VA	Body
senser_usb_mode_start	0xbb2c	log; SenserIfStart(*[0x72F60], cb, port=0)
senser_normal_mode_start	0xbb68	log; SenserIfStart(x0, x1, port=1)
senser_stop	0xbba4	SenserIfStop(x0); log
Service vs normal = ONE immediate: mov w2,#0 @0xbb58 vs mov w2,#1 @0xbb98 (the port argument to SenserIfStart -> Usb::initialize_usb_interface(port_selection)). Warm boots prove port-0 binding coexists with MSC 0xf4f enumeration + working HOP.

14.3 Runtime message path (@0x2070 queue cb)
msg type 0 -> log -124 (invalid)
msg type 1 -> GetMode(); !=0: wrapper 0x2e20 + 0x2da8, else log -127 + abort
            -> osal_snd_sync_direct(msg 0x42=66)   <- likely "USB restart" = the cycle
The StartSenser vendor request (0x43/0x37FF/0xD7AA) constants are NOT in sen.elf — the USB daemon forwards it as queue message; sen.elf then flips mode/restarts USB.

14.4 Mode-file lifecycle (why cold boots die)
@0x2a60: access() x2 -> remove(smode) -> on fail log "remove senser_mode_file failed" -> rmdir(dir) -> log -> sync() -> mkdir(dir). The daemon DELETES the mode file (on stop/normalization), so every cold boot loads mode=0 -> normal port-1 binding -> NinThread channel dead -> HOP timeouts. Warm boots = file survived with service value.

14.5 Door wedge law (live-confirmed)
ONE write per boot: write#1 csw=0, write#2 csw=1 residue=0x80 (128) = zero bytes consumed. Port-reset does NOT refresh the door (residue proves rejection, not partial consumption). Only a power-cycle/replug gives a fresh door.
=> All patches must ride in ONE contiguous blob (span filled with original .text; file==runtime fidelity verified at gate continuation and GetSenserMode site).
14.6 THE ONE-WRITE ENDGAME BLOB (poc_one_write.py)
Span 0x0C00BB98 .. 0x0C017EB8 (~50 KB, all .text), two patches:

+0x0000 (0x0C00BB98): 22 00 80 52 -> 20 00 80 52   ; normal_mode_start: mov w2,#1 -> #0
+0xC318 (0x0C017EB0): 20 00 80 52 1f 20 03 d5      ; gate: mov w0,#1 ; nop
Effect: whichever mode path sen.elf takes at its next run, SenserIfStart binds port 0 (service) — HOP channel live — and JUMP verify always passes. Open question being tested: whether the StartSenser cycle re-runs sen.elf's main (if yes: patch -> StartSenser -> wake, same boot; if no: patch lands for next boot, and the file-delete routine means we should ALSO write the smode file once auth works, via FileControl 0xFF01, to make it permanent).

14.7 Wake-timing law (empirical)
Every successful HOP wake was INSTANT (<=5 s after settle). Failures were broken states (no write / double-trigger / late cycle / wrong global), never slow wakes. Poll windows: 30 s max per attempt (user law) — iterate values/triggers, don't camp.

14.8b Boot chain: init -> im.elf -> sen.elf (who decides what)
sbin/init/init2 reference sen/smode (boot-time file management).
bin/im.elf (52 KB stripped PIE) = boot predicate + self-relauncher:
open("/setting/sen/smode") -> read -> strncmp(tok@0x86b0)
  && open("/proc/udm/upm_bootmode") -> read -> strncmp(tok@0x86ca)
  -> fork + exec "...sr/bin/im.elf"   (self re-exec with mode args)
/proc/udm/upm_bootmode = kernel/gadget-selected USB boot mode — the second half of the service-mode decision. im.elf does NOT touch libsencore; it routes.
bin/sen.elf = the mode daemon (§14.1): file -> own global -> dlsym port-0/port-1.
Vendor constants 0x37FF/0xD7AA live in lib/appFw.so (main app; several handler sites) — appFw forwards the StartSenser request into the sen/im machinery (queue msg 1 + USB restart = the observed cycle). appFw itself never touches smode.
Consequence: the ONLY boot-time inputs to service mode are (a) the smode FILE and (b) /proc/udm/upm_bootmode. Our port patch (§14.6) hijacks the outcome of (a)+(b) at the libsencore level regardless of which path sen.elf takes.
14.8 Toolchain additions
file	role
poc_fresh_chain.py	strict chain: confirmed-CSW write, GONE-window wait, lazy trigger escalation, nowrite A/B mode
poc_mode_sweep.py	mode-global write @0x73AB8 + value sweep + door multi-write test
poc_one_write.py	single-blob endgame: port patch + gate NOP in one 0x7A write; fast 30 s HOP poll; memdump size=16 readback
poc_probe4.py	wire-format sweep (size=16/28/24, byte8 flag, BE516 wrapper) on both OUTs
poc_hop_watch.py	patient HOP wake poller + post-wake hunt
poc_portwake.py	final geometry: 4124 B blob (memcmp+decrypt PLT stubs + port), staged wake (#1 silent 30 s → #2 cycle 40 s), corrected memdump on both EP pairs
15. GATE FULLY DECODED + THE 4.1 KB ENDGAME BLOB
15.1 xxjump2 verify sequence (0x17EAC..0x17F18) — TWO fatal checks
17eac: str  xzr, [x29,#0x70]          ; out_len = 0
17eb0: bl   0xb080 <SEN_SSL_DecryptData_Using_RSA_PublicKey@plt>
17eb4: cbnz w0, 0x17ee4               ; !=0 -> FAIL (mov w19,#-2 + cleanup)
17eb8: ldr  x2, [x29,#0x70]           ; decrypted len (buffer pre-zeroed @0x17e18)
17ebc: cmp  x2, #0x20 ; b.hi FAIL     ; len>32 -> FAIL
17ec4..: copy x2 bytes x21 -> [x29,#0x78]
17ef8: mov x0,x23 ; mov x2,#0x20 ; bl 0xab80 <memcmp@plt>   ; memcmp(recv32, decrypted32)
17f08: mov w19,w0 ; cbnz w0, FAIL     ; mismatch -> FAIL
17f10: success cleanup (bl 0x17498) ; b 0x17da4
Success polarity = w0==0 (cbnz branches to fail). The decrypted-output memcmp is independently fatal: even with decrypt stubbed to return 0, the zeroed buffer != received signature unless memcmp is ALSO neutralized.

15.2 Encoding law (corrects §13 table)
mov w0,#0 = 0x52800000 (LE 00 00 80 52); 0x52800020 = mov w0,#1 (imm16 bit0); 0x52800001 = mov w1,#1. The old 50 KB blob's MOV_W0_FMT(1)=0x52800001 patched w1 and left the cbnz live -> undefined branch. NOP_BYPASS (96 B) was correctly built: nop the cbnz, let x2=0 skip the copy, run real memcmp but REPLACE mov w19,w0;cbnz with mov w19,#0;nop (result discarded).

15.3 PLT caller census -> global stub patches are safe
Stub	VA	Callers	Verdict
memcmp@plt	0xAB80	2: xxstep@0x17778 (STEP sig compare, csel 0/-2) + gate@0x17F04	stub -> mov w0,#0;ret bypasses STEP and JUMP compares
SEN_SSL_DecryptData_Using_RSA_PublicKey@plt	0xB080	1: gate@0x17EB0	stub -> mov w0,#0;ret; len stays 0, copy skipped
15.4 The 50 KB write likely CRASHED the door handler
49 952 B data stage completed, then CSW read [Errno 84] Overflow; camera restarted ("It restarted"); follow-up 96 B gate write got [Errno 5]; post-restart: PID 0xf4f, bulk 0x2/0x81 present, HOP write [Errno 60] (EP stall = service not running), 3 probes 0 B. => door handler probably copies into a bounded buffer; >~8 KB smashes it. Blob budget: keep <= ~8 KB. Post-restart HOP dead also means the restart did NOT leave a live service channel (mode file still normal; any DRAM patch gone or unused).

15.5 THE 4124 B BLOB (poc_portwake.py), span 0x0C00AB80..0x0C00BB9C
+0x0000 @0x0C00AB80: 00 00 80 52 c0 03 5f d6   ; memcmp@plt  -> mov w0,#0 ; ret
+0x0500 @0x0C00B080: 00 00 80 52 c0 03 5f d6   ; decrypt@plt -> mov w0,#0 ; ret
+0x0B18 @0x0C00BB98: 02 00 80 52               ; normal_mode_start: mov w2,#1 -> #0
Builder asserts: both stubs adrp-based (byte[3]==0x90), port site == 0x52800022. Gap fill = original file .text (file==runtime verified for this segment). Wake stages: write (strict CSW; csw=1/residue=128 => wedged, abort) -> StartSenser#1 silent, 30 s HOP poll -> if dead StartSenser#2 (cycle GONE->0x96F->GONE->MSC), 40 s poll -> on wake: HOP/STEP/JUMP/KICK (both sig compares now forced equal) -> 0x336 -> memdump size=16 framing {base u64, size u32, pad u32} on OUT 0x2/IN 0x81 then OUT 0x4/IN 0x83, reading back all four sites (expect 00008052c0035fd6 x2, 02008052 port, 74ccff9780010035 gate-original).

15.6 Live results + new laws (first successful 4.1 KB write)
Door budget: 4124 B body landed FIRST-TRY on fresh boot: clean 13 B CSW, csw=0 residue=0. The 50 KB write's [Errno 84] CSW overflow + subsequent camera hang = handler buffer overrun => keep blobs <= ~8 KB.
EACCES law (host-side): after StartSenser re-inits the gadget, macOS re-grabs the MSC LUN; bulk OUT/IN then fail [Errno 13] Access denied (NOT a timeout). Repair: diskutil unmountDisk force + eject + detach_kernel_driver + re-claim, fresh handle per probe. Distinguish: Errno 60 = device-side hang (gadget task dead; even dev.reset() times out and the handle goes zombie), Errno 13 = host-side claim loss (fixable without touching the camera).
Cycle = REAL reboot: StartSenser#2 trace GONE -> 0x96F (~2 s) -> GONE -> full reboot (~25 s) -> MSC. The 0x96F transient has no bulk EPs. Because it is a full reboot, DRAM patches do NOT survive the cycle — after any cycle, RE-FIRE the blob (door state post-cycle unknown; csw=1 => still wedged => patch gone for good this boot). poc_hopfix.py encodes: wait re-enum -> force-eject -> verbose claim -> HOP probe -> re-write + StartSenser#1 -> cycle escalation -> chain -> memdump.
Double-boot at power-on: camera enumerated twice on cold start (observed once) — treat first MSC appearance as possibly transient; confirm EP0 + let it settle ~3 s.
15.7 Boot-chain PIDs + the HOP-garbage door law
Full cold-boot PID chain: 0xfc6 (NEW — no bulk EPs, first-boot stage) -> 0x96f (cycle transient, no bulk EPs) -> 0xf4f (MSC). The user-visible "booted twice" = the 0xfc6 stage cycling. Never claim/handshake on 0xfc6/0x96f.
Claim law (macOS): per device INSTANCE, the FIRST claim_interface on a fresh handle succeeds; every later claim from a NEW handle in the same process returns [Errno 13] while IOUSBMassStorageResource (retain ~5) holds the interface. => claim ONCE, reuse that handle for all transfers; only re-find/re-claim when d.address/idProduct changes. (ENODEV = instance died; re-find.)
HOP-garbage law: in normal MSC mode the bulk OUT 0x2 is the MSC door; a 516 B BE auth frame written there is parsed as SCSI garbage and can STALL the handler (observed: HOP write accepted once, then IN Pipe error + OUT Errno 60 forever; subsequent CBWs time out). => Never HOP-probe before the door write. Correct order: write blob FIRST, then StartSenser, then HOP-probe (once the service binds port 0 the same EPs carry the real SenserIf channel and HOP is legal).
diskutil list external can be EMPTY while IONMASSStorageResource is still attached (no media/LUN registered) — eject is a no-op then; the claim-once law is the repair.
16. LIVE END-TO-END PROOF (hopfix6 run, 2026-12-23)
Full wire recipe proven on camera after one StartSenser power-cycle:

POST-CYCLE WRITE csw=0 (fresh door, 4124 B @0xc00ab80)
StartSenser#1 -> HOP ALIVE
HOP   cmd=0x1  -> ret=9   data="ILCE-7M5\0..." (keyId, 9 B)
      camNonce = 6e18ab3ef311ae14c9e7d5ff1475d6d8361f1f789b9969405d2607cbe8418486
hostNonce signed with analysis/keys/our_senser_private.pem (RSA-4096)
STEP  cmd=0xA  -> ret=0xB
JUMP  cmd=0xC  -> ret=4
KICK  cmd=0x7  -> ret=6   data0=0x01
CHAIN: OK  ->  post-auth PID=0x336 (OUTS 0x2/0x4, INs 0x81/0x83), claim ok attempt 1
Why CHAIN OK proves the blob landed: the gate (cbnz w0 -> FAIL) only passes when BOTH SEN_SSL_DecryptData_Using_RSA_PublicKey@plt (+0x500) and the memcmp@plt (+0x0000, covering xxstep@0x17778 AND xxjump2@0x17f04) return 0. Our stubs (00 00 80 52 c0 03 5f d6 = mov w0,#0; ret) force that. Port-site patch (02 00 80 52 @+0xB18) makes the service bind port 0 so the SAME EPs carry SenserIf post-promotion. => the auth chain succeeding is itself readback verification for all three patches.

... (осталось: 64 кб)

 [V] MSC alive at t+0s
    [V] external disks: ['disk4']
    [V]   unmountDisk force disk4: rc=0 Forced unmount of all volumes on disk4 was successful
    [V]   eject disk4: rc=0 Disk disk4 ejected
    [V] claim: ok (attempt 1)
    [V] firing blob 4124B @0xc00ab80
    [V] MSC WRITE @0xc00ab80 body=4124B CDB=7a 01 00 00 00 00 00 00 00 00 00 00
    [V] OUT hdr16: 16B
    [V]       +0000: 2c 10 00 00 f0 04 01 00 00 00 00 00 00 00 00 00  |,...............|
    [V] CSW: 13B
    [V]       +0000: 55 53 42 53 01 00 00 00 00 00 00 00 00  |USBS.........|
[*] WRITE csw=0 residue=0
    [V] StartSenser #1 fired
    [V] probe EPs OUT 0x2 / IN 0x81
    [V] IN drain: [Errno 60] Operation timed out
    [V] HOP frame out
    [V]   [post-write] *** HOP ALIVE probe#1 ret=9 keyId=3
[*] camNonce=a53b7b4b545a163ca1ee29069d908935e5b5c807e72f842121202e27a6a25007
    [V] AUTH frame cmd=0x1 -> ret=9 data[:16]=02 49 4c 43 45 2d 37 4d 35 00 58 c6 df d5 d3 4c
    [V] HOP: keyId=3 camNonce=5a202309aefc2f23f15526359932801760a1ff7ffb197b00fa16a9c7cdb0ce5e
    [V] hostNonce=8209bdcfa424e7271cbc8a40e4ca9bbd716d3c102f123504d5bdd3f53e92fde7 sig[:16]=6d87817edfe822143a236fd0cd8c3ed1
    [V] AUTH frame cmd=0xa -> ret=11 data[:16]=6e 41 4d 97 5c 42 30 ee 1d ed d6 e6 af c6 b7 5a
    [V] AUTH frame cmd=0xc -> ret=4 data[:16]=b7 65 81 a4 fb 51 79 9e ba 1b 29 9d a6 d5 38 f9
    [V] AUTH frame cmd=0x7 -> ret=6 data[:16]=01 fc 9a ca ee cb 54 be 83 00 a6 27 23 48 ca e2
    [V] KICK resp data[:8]=01 fc 9a ca ee cb 54 be
[*] CHAIN: OK (KICK r=6 data0=1)
[*] post-auth PID=0x336
    [V] claim: ok (attempt 1)
[*] --- sweep 0x2/0x81 (corrected framing) ---
    [V]   MEMDUMP pf=0xff03 size=16 flag=0: NO resp header
    [V]   MEMDUMP pf=0xff03 size=24 flag=0: NO resp header
    [V]   MEMDUMP pf=0xff03 size=28 flag=0: NO resp header
    [V]   gen pf=0x40 size=12 flag=0: NO resp header
    [V]   gen pf=0x10 size=8 flag=0: NO resp header
    [V]   gen pf=0x20 size=8 flag=0: NO resp header
    [V]   gen: WRITE err [Errno 60] Operation timed out
    [V]   gen: WRITE err [Errno 60] Operation timed out
    [V]   gen: WRITE err [Errno 60] Operation timed out
    [V]   flag1: WRITE err [Errno 60] Operation timed out
[*] --- sweep 0x4/0x83 ---
    [V]   MEMDUMP p2: WRITE err [Errno 60] Operation timed out
    [V]   MEMDUMP p2: WRITE err [Errno 60] Operation timed out
    [V]   MEMDUMP p2: WRITE err [Errno 60] Operation timed out
    [V]   gen p2: WRITE err [Errno 60] Operation timed out
    [V]   gen p2: WRITE err [Errno 60] Operation timed out
    [V]   gen p2: WRITE err [Errno 60] Operation timed out
    [V]   gen p2: WRITE err [Errno 60] Operation timed out
    [V]   gen p2: WRITE err [Errno 60] Operation timed out
    [V]   gen p2: WRITE err [Errno 60] Operation timed out
    [V]   flag1 p2: WRITE err [Errno 60] Operation timed out
EXIT=0
hopfix10.log
3 кб
