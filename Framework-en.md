# ADSP-21593 audio framework

**[English](Framework-en.md)** | **[中文](Framework-zh.md)**

English copy of the firmware repository note `doc/adsp21593_framework.md`. The Chinese page is the source text. Numbers follow `sharc1/src`.

There does not seem to be an official framework for the ADSP-21593 of the kind the SC589 bare-metal SDK has. The study has reached this board, so this is a software version built on the eval board, to try it out.

---

## 1. What to prepare

### 1.1 Hardware

The core board plugs into the carrier. The A2B master is the AD2428MINI expansion board, plugged into the carrier's A2B port. Download and debug use an ICE-1000. Discovery uses USBi.
At minimum: the core board, the carrier, and an ICE-1000. A2B work also needs an A2B mini expansion board and a USBi.

| Role | Name | Page |
|------|------|------|
| Core board | **EV-21593-SOM** | [EV-21593-SOM](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/ev-21593-som.html) |
| Carrier | **EV-SOMCRR-EZKIT** | [EV-SOMCRR-EZKIT](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/ev-somcrr-ezkit.html) |
| A2B master | **AD2428MINI** (EVAL-AD2428WC1BZ) | [EVAL-AD2428WC1BZ](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad2428wc1bz.html) |
| I2C probe | **EVAL-ADUSB2EBZ** (USBi) | [EVAL-ADUSB2EBZ](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-adusb2ebz.html) |
| Emulator | **ICE-1000** | [ICE-1000](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/ice-1000.html) |

These boards are hard to buy, and lead times are usually very long. A domestic board can be tried as a substitute. The difference is very small.

### 1.2 Software

| Software | Name | Page or location |
|----------|------|------------------|
| IDE | **CrossCore Embedded Studio** 3.0.3 (CCES) | [CrossCore Embedded Studio](https://www.analog.com/en/resources/evaluation-hardware-and-software/embedded-development-software/crosscore-embedded-studio.html) |
| A2B configuration tool | **SigmaStudio** | [SigmaStudio](https://www.analog.com/en/resources/evaluation-hardware-and-software/embedded-development-software/sigmastudio.html) |
| A2B configuration file | `ad24280_cfg` | `sharc1/src/driver/ad2428/ad24280_reg.c` |

`ad24280_cfg` is the command table exported from SigmaStudio. How to produce that configuration is in the [ADSP-SC589 Bare Metal SDK](https://wiki.analog.com/resources/tools-software/sharc-audio-module/baremetal). Generate the topology command file from your own physical link, or reuse this one. The topology used for the test is 1 master plus 12 slaves, with 2 mics on each slave.

---

## 2. Hardware specifications

### 2.1 ADSP-21593

Product page: [ADSP-21593](https://www.analog.com/en/products/adsp-21593.html). Specifications are from the product page and datasheet Rev. E.

| Item | Specification |
|------|----------------|
| Cores | Two SHARC+. Orderable parts up to 800 MHz or 1 GHz. 32 / 40 / 64 bit floating point, plus 32 bit fixed point |
| L1 | 640 KB per core, with parity |
| L2 | 2048 KB shared, with ECC |
| Off-chip memory | 16-bit DDR3 / DDR3L controller |
| Audio ports | Two DAI sets, 8 full SPORTs in total (4 per DAI), 28 DAI pins. The SRU wires signals inside one DAI. The DRU sends sources from one DAI to the other |
| Accelerators | 1 FIR and 4 IIR per core, running on the core clock |
| Control ports | 6 TWI, 3 UART, 16 general-purpose timers, 3 watchdogs |
| Other | 4-channel 12-bit ADC for management, 2 Link Ports, 1 octal SPI, 2 quad SPI |
| Pins | 40 GPIO (Port A–C) plus 28 DAI pins |
| Package | 17 mm × 17 mm, 0.8 mm pitch, 400-ball FCBGA |

The datasheet calls the two cores SHARC0 and SHARC1. I usually call an Arm core arm0. This board has no Arm core, so the CCES project `sharc1` is the boot core, and `sharc2` is the other core that it turns on.

### 2.2 ADAU1962

Product page: [ADAU1962A](https://www.analog.com/en/products/adau1962a.html). Specifications are from the ADAU1962A datasheet Rev. A. The part on the board is a 12-channel DAC. This tree treats it as the TDM master.

| Item | Specification |
|------|----------------|
| Channels | 12 voltage-output DACs, differential or single-ended |
| Word length / sample rate | 24 bit, 32 kHz to 192 kHz |
| Dynamic range | Differential, A-weighted 114 dB; single-ended 110 dB |
| THD+N | Differential −97 dB; single-ended −95 dB |
| Supplies | Digital 2.5 V. Analog and I/O 3.3 V. Typical quiescent power with everything powered is 249 mW (48 kHz, MCLK = 256×fs) |
| Clock | PLL from MCLK, or the master clock used directly. The 48 kHz range interpolates by 256 |
| Serial port | I2S, left-justified, right-justified, TDM. Can be master or slave. In TDM, up to 12 channels on one data wire |
| Control | I2C or SPI. Per-channel volume, 255 steps of 0.375 dB |
| Package | 80-lead LQFP, automotive |

### 2.3 ADAU1979

Product page: [ADAU1979](https://www.analog.com/en/products/adau1979.html). Specifications are from the ADAU1979 datasheet Rev. B. The part on the board is a 4-channel ADC. This tree treats it as an SAI slave.

| Item | Specification |
|------|----------------|
| Channels | 4 Σ-Δ ADCs, two stereo pairs. Input can be differential or single-ended |
| Input | Differential full-scale typically 4.5 V rms, AC coupled |
| Dynamic range / THD+N | Typical 109 dB, THD+N typically −95 dB |
| Sample rate | The datasheet Features list 8 kHz to 192 kHz, 24 bit |
| Supply | Single 3.3 V. On-chip generation of digital DVDD |
| Clock | On-chip PLL. The master clock can come from an external clock or from the frame clock |
| Serial port | I2S, left-justified, right-justified, TDM. Can be master or slave |
| Control | I2C or SPI |
| Package | 40-lead LFCSP, automotive |

### 2.4 AD2428

Product page: [AD2428](https://www.analog.com/en/products/ad2428.html). Specifications are taken from the bus characteristics and transceiver characteristics at the start of the AD2428 datasheet Rev. F. The topology used for the test in this tree is 1 master plus 12 slaves.

| Item | Specification |
|------|----------------|
| Role | Can be configured as an A2B master or slave. The part on the AD2428MINI is the master |
| Topology | One daisy-chained line. An AD2426/2427/2428 system allows at most 1 master plus 16 slaves |
| Cable | 100 Ω unshielded twisted pair. Longest node spacing 15 m, longest total length 80 m |
| Superframe | Same rate as the host SYNC, typically 48 kHz. The bus bit rate is 1024 times that frequency, typically 49.152 MHz |
| Slots | Up to 32 upstream, up to 32 downstream. Slot width 8, 12, 16, 20, 24, 28, or 32 bit. Upstream and downstream slot widths can differ |
| Toward the host | Multichannel I2S/TDM, 8 to 32 bit. A slave can also run at 96 kHz or 192 kHz. The master then has to attach with 2× or 4× the TDM channels |
| Control | I2C. The master forwards to a bus-side slave. Also GPIO and interrupts |
| Mics | Up to 4 high-dynamic-range PDM mics, which can be received together with I2S |
| Other | Crossover cable or straight cable. SigmaStudio configuration. AEC-Q100 |

A superframe is downstream first, then upstream, with a stretch where the bus is not driven. Discovery is done node by node. The datasheet says each node is under 35 ms.

---

## 3. Protocols and code

### 3.1 Architecture

#### The two cores, clocks, and pins

Init uses the EZ-KIT preload `core1.dxe` directly. The source is in the folder that belongs to that file, and it is not modified here. It configures the clocks, the memory, and the devices it needs. The official image sets both cores to 1 GHz and SCLK0 to 125 MHz.

The A2B master is the **AD2428MINI** expansion board, firmware name AD24280. I2C `0x68` is the master local port. `0x69` is the master port that forwards to a bus-side slave. `Ad24280Init` plays `ad24280_cfg`. SPORT2 and the matching DAI1 wires are connected. The carrier supports two A2B expansions, but the 21593 core board only brings one of them out.

| Core | Project | Role |
|------|---------|------|
| CCES Core 1 | `sharc1/` | Audio, drivers, main loop |
| CCES Core 2 | `sharc2/` | `AudioFlowInit` installs a software interrupt. The main loop idles. Audio runs in `AudioCallBack` |

The codec MCLK is the board-level **24.576 MHz `AUDIO_CLK`** (512 × 48 kHz).

Pin mux (`pinmux_config.c`) claims only UART0 and TWI2. Audio pins go through the DAI and are wired by the SRU. They do not go through `PORTA_MUX`.

| Function | Pin | `PORTA_MUX` | `PORTA_FER` |
|----------|-----|-------------|-------------|
| UART0 TX | PA6 | bit12 = 1 | bit6 |
| UART0 RX | PA7 | bit14 = 1 | bit7 |
| UART0 RTS | PA8 | bit16 = 1 | bit8 |
| UART0 CTS | PA9 | bit18 = 1 | bit9 |
| TWI2 SCL | PA14 | bit28 = 0 | bit14 |
| TWI2 SDA | PA15 | bit30 = 0 | bit15 |

RTS/CTS are only muxed onto the pins. The UART driver does not enable hardware flow control.

#### Boot and init order

`sharc1/src/sharc1.c`:

1. `adi_initComponents()` (`sharc1/system/adi_initialize.c`): `adi_sec_Init()`, then `adi_initpinmux()`, then `adi_mcapi_Init()`.
2. `adi_core_enable(ADI_CORE_SHARC1)`. This is the CCES template: the running Core 1 turns on the second SHARC. The enum name `ADI_CORE_SHARC1` means Core 2. It does not turn the running core on again.
3. `AudioFlowInit()`.
4. `while (1)`. Each pass calls `LinkRx`, then the four monitor functions. `0x01` sets `wb_flag`, and the payload is written back per frame. Audio does not run in the main loop.

The order inside `AudioFlowInit` (`audio_flow.c`) has dependencies. Do not swap the steps:

```text
Spu0Init → Uart0Init → Tmr0Init → Sw0Init → SruInit
        → Adau19620Init → Adau19790Init → Ad24280Init → SpInit
```

| Step | Why the order is this way |
|------|---------------------------|
| SPU | SPORT and UART DMA masters must be allowed in the SPU first. |
| UART before TMR | The TMR0 1 ms callback is `Uart0Poll`. RX DMA must already be in `adi_uart_DMARead`. |
| TMR | `adi_tmr_Config` writes 125000 SCLK cycles into the timer, and only then comes Enable. Filling the struct alone does nothing. |
| switch | The I2C GPIO expander (`0x22`) turns codec power on and releases the active-low reset, then busy-waits at least 300 ms. |
| SRU | Fans the DAC BCLK/FS pins out to every SPORT, the ADC, and A2B. This step only wires pins. The DAC PLL is not programmed yet, so the lines do not yet have a stable clock. |
| ADAU1962 | The only TDM clock master on the board. After the PLL locks, BCLK/FS come out of this part. |
| ADAU1979 | SAI slave. It consumes the BCLK/FS above. |
| AD24280 | Plays the discovery script. DAC BCLK/FS should already be on the wires, and USBi should already be unplugged. |
| SPORT | DMA starts last. All six half-SPORTs are clock slaves. |

#### Routing

The SRU routes between the DAI and the SPORTs. `SruInit` first writes `DAI0_IE` and `DAI1_IE` to `0xFFFFF`, which enables DAI inputs. When `PBEN` is HIGH, the SRU drives that pin out. When `PBEN` is LOW, the pin is an input, and a SPORT or an off-chip device samples it.

There is one clock source: the ADAU1962. It drives BCLK to DAI1 PB05 and FS to DAI1 PB04. `PBEN` on those two pins is LOW. The DSP does not drive them. The SRU then routes those pin inputs out.

**BCLK (source: DAI1 PB05)**

| Destination | SRU |
|-------------|-----|
| SPORT0 A/B clock | `SPT0_ACLK_I`, `SPT0_BCLK_I` |
| SPORT1 A/B clock | `SPT1_ACLK_I`, `SPT1_BCLK_I` |
| SPORT2 A/B clock | `SPT2_ACLK_I`, `SPT2_BCLK_I` |
| ADC | `PBEN12` HIGH, `DAI1_PB12_I` ← DAI1 PB05 |
| A2B0 | `DAI0_PBEN03` HIGH, `DAI0_PB03_I` ← DAI1 PB05 |
| A2B1 (no device) | `DAI1_PBEN08` HIGH, `DAI1_PB08_I` ← DAI1 PB05 |

**FS (source: DAI1 PB04)**

| Destination | SRU |
|-------------|-----|
| SPORT0 A/B frame sync | `SPT0_AFS_I`, `SPT0_BFS_I` |
| SPORT1 A/B frame sync | `SPT1_AFS_I`, `SPT1_BFS_I` |
| SPORT2 A/B frame sync | `SPT2_AFS_I`, `SPT2_BFS_I` |
| ADC | `PBEN20` HIGH, `DAI1_PB20_I` ← DAI1 PB04 |
| A2B0 | `DAI0_PBEN04` HIGH, `DAI0_PB04_I` ← DAI1 PB04 |
| A2B1 (no device) | `DAI1_PBEN09` HIGH, `DAI1_PB09_I` ← DAI1 PB04 |

Bit clock and frame sync on all six half-SPORTs are external inputs. No half-SPORT generates BCLK on chip. There is also no separate SPORT register for the sample rate. The DAC PLL and the frame format fix it at **48 kHz**. BCLK = 16 slots × 32 bit × 48 kHz = **24.576 MHz**, the same frequency as the board `AUDIO_CLK`.

**Data**

| Half-SPORT | Direction | Format on the wire | DAI | Notes |
|------------|-----------|--------------------|-----|-------|
| SP0A | TX → DAC | 1× TDM16 | `SPT0_AD0` → DAI1 PB01 (`PBEN01` HIGH) | Primary data pin only |
| SP0B | RX ← ADC | 1× TDM16 | DAI1 PB06 → `SPT0_BD0` (`PBEN06` LOW) | Primary data pin only |
| SP1A | TX → A2B0 | 2× TDM16 | `SPT1_AD0` → DAI0 PB05, `SPT1_AD1` → DAI0 PB06 | Software buffer is still laid out as 32 slots |
| SP1B | RX ← A2B0 | 2× TDM16 | DAI0 PB01 → `SPT1_BD0`, DAI0 PB02 → `SPT1_BD1` | Same as above |
| SP2A | TX → A2B1 | 2× TDM16 | `SPT2_AD0` → DAI1 PB19, `SPT2_AD1` → DAI1 PB10 | A second AD2428MINI is not supported |
| SP2B | RX ← A2B1 | 2× TDM16 | DAI1 PB11 → `SPT2_BD0`, DAI1 PB07 → `SPT2_BD1` | Same as above |

A2B direction follows the transceiver pin names, not the SHARC TX/RX names. SHARC SP1A is the downstream sent to A2B. SP1B is the upstream coming back from A2B. In the current script, A2B `TX0EN`+`TX1EN` enables both DTX pins, which match `SPT1_BD0` / `SPT1_BD1` on the SRU. `RX0EN` enables only DRX0. `RX1EN` is off. SHARC `SPT1_AD0` / `SPT1_AD1` still both transmit. A2B receives only the one tied to DRX0.

**The control plane and the clock plane are separate.** TWI2 (PA14/PA15, 100 kHz) is used exclusively, one device at a time: switch `0x22` → DAC `0x04` → ADC `0x11` → A2B `0x68`/`0x69`. UART0 (PA6/PA7) is not part of the audio route. It is only for debug and monitor commands. TMR0 calls `Uart0Poll` every 1 ms and advances the UART RX write pointer.

Changing one audio pin means changing three places: the PCB, the `SRU()` calls in `signal_route.c`, and the DMA channel count of the matching half-SPORT. Changing only the SPORT slot count does not change the frame on the wire. The DAC master decides the frame.

#### Runtime

The six SPORTs form one global group. Each time a DMA half-buffer completes, `SpGroupCallback` converts int32 ↔ float, then calls `adi_sec_Raise(INTR_TRU0_INT4)`. `AudioCallBack` then calls `AudioProcess`. The main loop does not take part in this.

The DMA buffer is **time-major** int32: `buf[i * slot_count + j]`. The float view the algorithm sees is **channel-major**: `ptr[ch * FRAME_LEN + i]`. `FRAME_LEN = 48`. At 48 kHz one block is about 1 ms. `AudioProcess` takes each base address once through `dac_out()` / `adc_in()` / `a2b0_in()`, then writes by index.

| DAC channel | Contents |
|-------------|----------|
| 0–3 | Loopback of the same ADC channel |
| 4–7 | `Harm1000()`, a 1 kHz sine, phase step `1000/48000` |
| 8–11 | The first 4 channels of a2b0, placed here in order |

`LinkRx` keeps draining the UART. Command `0x01` sets `wb_flag`. Once the length has been received, `LinkTxStart` sends the header, the command, and a 4-byte little-endian length. `kPayload` is written into the reply with `LinkTxData` only while `wb_flag` is set, and `total_len` decreases with it. When the payload ends, `LinkTxEnd` sends the CRC only if it sees `total_len` at 0. Otherwise it calls `LngLog`. After a correct CRC: `0x02` calls `Ad24280MonReq`, `0x03` calls `Uart0MonReq`, `0x04` calls `CpuMsgMonReq`, `0x0B` calls `Core2CpuMonReq`. The flags live in each module's own message. The main loop calls `Ad24280Mon`, `Uart0Mon`, `CpuMsgMon`, and `Core2CpuMon`. Each function looks at its own flag and clears it when finished. Monitor replies and logs go through `LinkTx`, which is those three steps inside.

---

### 3.2 UART

The library is `adi_uart`, header `<drivers/uart/adi_uart.h>`. The protocol is UART.

#### Protocol

UART is asynchronous and full duplex. There is no clock wire. Each side samples with its own baud rate and aligns on the start bit.

| Wire | Direction | Role |
|------|-----------|------|
| TX | Local → peer | Sends data |
| RX | Peer → local | Receives data |
| GND | Common ground | Without a common ground the start bit cannot be decided |
| RTS / CTS | Optional | Hardware flow control. If unused, the peer must not wait on those two wires either |

A common frame is: 1 start bit (idle high, start low), 8 data bits, LSB first, no parity, 1 stop bit. That is 8-N-1. The stop bit returns the line to high so the next frame has a falling edge for its start bit.

Baud rate is the agreed bit rate, not a byte rate. In 8-N-1 each byte takes 10 bit times (1 start + 8 data + 1 stop). 921600 baud is about 92160 bytes/s, about 92 bytes/ms. The two sides usually need to stay within about ±2%, or the sample points in the second half of a frame slide off the bit center. A UART divider can only be an integer, so the actual baud rate is often slightly off the nominal value.

Because there is no frame-sync wire, the driver cannot see “the frame ended.” Byte boundaries exist only at the start bit. Assembling bytes into a command is the layer above.

On the wire, 8-N-1 is a start bit, 8 data bits, and a stop bit. The figure below also draws the optional fields: data can be 5 to 9 bits, parity can be present or absent, and the stop bit can be 1, 1.5, or 2 bits. This tree uses 8 data bits, no parity, and 1 stop bit. Idle is high, start is low, and data leaves LSB first.

![UART frame, including optional parity and stop bits](fig/uart_frame.png)

Drawn by AmenophisIII, CC0. [Wikimedia Commons: UART Frame.svg](https://commons.wikimedia.org/wiki/File:UART_Frame.svg)

#### Library calls

The ADSP-21593 UART is opened with `adi_uart`. Calls that matter here:

| Function | Role |
|----------|------|
| `adi_uart_Open(dev, dir, mem, mem_size, &handle)` | Open the controller. `ADI_UART_DIR_BIDIRECTION` is full duplex |
| `adi_uart_ConfigBaudRate(handle, prescale, divisor)` | Set the divider. Baud rate is set by SCLK, the prescaler, and the divisor together |
| `adi_uart_RegisterCallback` | Events such as TX complete |
| `adi_uart_DMARead` / `adi_uart_DMAWrite` | RX/TX DMA |
| `adi_uart_Close` | Close |

If word length, parity, and stop bits are not programmed again, they stay at the defaults after open. The default on this family is 8-N-1.

If RX uses circular DMA, the descriptor `XCount` is the buffer length and `XModify` is the stride per byte. The transfers still remaining are in the DMA channel `XCNT_CUR`. The write pointer is `length - remaining`. A remaining count of 0 means this lap just finished and the next byte lands at index 0. The length itself must not be used as a write index.

UART DMA channel numbers are fixed on this part. On the ADSP-21593, UART0 RX is **DMA21**, which is `pREG_DMA21_XCNT_CUR`. UART0 TX is **DMA20**.

#### Settings in this tree

`uart.c`. `Uart0Init` / `Uart0Poll` / `Uart0Rd` / `Uart0Wr` / `Uart0Close` / `Uart0Mon`.

| Item | Value |
|------|-------|
| Device | `adi_uart_Open(0, ADI_UART_DIR_BIDIRECTION, …)` |
| Prescale | `UART0_PRESCALE = 1`. Divide SCLK directly, with no extra divide-by-16 |
| Divisor | `UART0_DIV = 136`. At SCLK 125 MHz, 125e6/136 ≈ 919118 baud, about 0.27% below 921600. It is the nearest integer |
| Frame | Not programmed again. Default 8-N-1 |
| Flow control | Off. PA8/PA9 are only claimed by the pin mux |
| RX | Descriptor points at itself, `XCount = 512`, `XModify = 1`, `ADI_PDMA_DESCRIPTOR_LIST` |
| TX | Stop-mode DMA, 512 bytes maximum per shot |

`Uart0Poll` is called by TMR0 every 1 ms. It only updates the write pointer and the overrun count. `Uart0Rd` returns 1 when `rd == wr`. The main loop reads until empty. An empty read is the normal state while waiting.

`Uart0Wr` rejects a NULL pointer and a length of 0. Above 512 bytes it sends chunks, and each chunk waits for `ADI_UART_EVENT_TX_PROCESSED`. When the length is an exact multiple of 512 it does not queue one more DMA of length 0. Each wait reloads its own timeout of `0x1000000` spins.

`ShtLog` hands the `vsnprintf` result to `LinkTx`, command `0x0C`. The buffer is 128 bytes. On truncation it sends only 127 bytes, without the trailing NUL. `LngLog(level, format, ...)` uses the same buffer. It first writes `filename:line level `, then the formatted message. The filename and line come from the macro at the call site. `__FILE__` keeps only the last component, so a full path does not fill the 128 bytes. The level is a string passed by the caller. An over-long message is likewise sent as only 127 bytes.

Monitor replies and logs both leave through `LinkTx`. The frame matches the table below. `Ad24280Mon` uses `0x02`, `Uart0Mon` uses `0x03`, `CpuMsgMon` uses `0x04`, and `Core2CpuMon` uses `0x0B`. Each line of text is one frame.

| Field | Width | Meaning |
|-------|-------|---------|
| Header | 2 | Fixed `5A A5`. Not included in the CRC |
| cmd | 1 | CRC starts here. Initial value `0xFFFF`, Modbus CRC16 |
| len | 0 or 4 | When `len > 0`, these are 4 little-endian length bytes. Host commands `0x02`, `0x03`, `0x04`, and `0x0B` have no payload, so they do not have these 4 bytes. `0x01`, log `0x0C`, and monitor replies have a payload |
| payload | len | Under `wb_flag`, `0x01` is written into the reply by `LinkTxData` and is not kept in `link`. `0x0C` and monitor replies are text. `Uart0Wr` chunks writes above 512 bytes |
| CRC | 2 | Low byte first. Covers cmd, the 4 length bytes, and the payload |

After a correct CRC, the matching module sets its flag. On a mismatch, `ShtLog` prints one `crc fail` line with the command, the CRC that arrived, and the CRC that was computed, and the command does not run. A monitor function clears its own flag after it finishes. Parameter upload is not implemented. `ack[]` and `nack[]` are never sent.

### 3.3 I2C / TWI

The library is `adi_twi`, header `<drivers/twi/adi_twi.h>`. The protocol is I2C. The controller on this part is named TWI.

#### Protocol

I2C is a synchronous, open-drain, multi-master bus. Two wires:

| Wire | Role |
|------|------|
| SCL | Clock, generated by the current master |
| SDA | Data, open-drain. Pulled high when idle |

There is no separate chip select. Addressing is a 7-bit address plus one R/W bit in the frame. A 0 in the low bit of the address byte means write. A 1 means read.

Synchronization: data must be stable while SCL is high, and may change while SCL is low. The master sends 8 bits. The slave pulls SDA low on the 9th SCL as ACK. No response from the slave is NAK, and the master should end the transfer.

Frame boundaries:

| Condition | Meaning |
|-----------|---------|
| SDA falls while SCL is high | START |
| SDA rises while SCL is high | STOP |
| Another START after START, with no STOP in between | Repeated START. The same master continues, often “write the register address, then read the data” |

Standard mode is 100 kHz. Fast mode is 400 kHz. The duty cycle is usually near 50%. Rise time is set by the open-drain driver and the pull-up. A large bus capacitance cannot be fixed by only making the divider faster.

The two most common transactions for a register slave: a short write finishes in one transfer. A short read changes to a read with a repeated START after the register address, with no STOP in between.

One transfer at bit level is the figure below. S and P happen while SCL is high. Each data bit may change SDA only in the window where SCL is low, drawn as the blue cells. The green cells are where SDA must stay stable while that bit is sampled.

![I2C bit transfer: START, data bit, STOP](fig/i2c_data_transfer.png)

Drawn by Marcin Floryan, public domain. [Wikimedia Commons: I2C data transfer.svg](https://commons.wikimedia.org/wiki/File:I2C_data_transfer.svg)

An open figure of the 7-bit address frame (address, R/W, ACK, data, ACK) is [I2c 7bit telegram.png](https://commons.wikimedia.org/wiki/File:I2c_7bit_telegram.png), VamosSándor, CC BY-SA 4.0.

A multi-byte register address leaves the wire high byte first. That is a different thing from SHARC memory being little-endian. Inside each byte on the wire, MSB still leaves first. That is the I2C bit order, and it is also not the same concept as memory endianness.

A short write puts the register address and the data in the same write: START, slave address, address byte, data, STOP. `Twi2DevRegShtWr` is this form. It matches bare-metal `ad2425w_write_ctrl_reg`.

A long write is split in two, following SAM bare metal `ad2425w_write_ctrl_reg_block`. The first call sends only the address bytes. The last argument `true` of `adi_twi_Write` means this write ends with a repeated START and does not send STOP. The second call sends the data. The last argument `false` means it ends with STOP. The second call sends the slave address again.

Only one master may own the bus at a time. When a second master (a debugger, for example) is attached to the same SCL/SDA pair, the firmware cannot tell from “did I Open” whether the other master is still there.

#### Library calls

The controller on this part is called TWI. The driver is `adi_twi`.

| Function | Role |
|----------|------|
| `adi_twi_Open(dev, ADI_TWI_MASTER, mem, size, &handle)` | Open as master |
| `adi_twi_SetPrescale` | Divide SCLK down to an internal time base of about 10 MHz. 125 MHz / 10 MHz = 12.5 |
| `adi_twi_SetBitRate` | Bit rate, in kHz |
| `adi_twi_SetDutyCycle` | Duty cycle, in percent |
| `adi_twi_SetHardwareAddress` | 7-bit slave address, without R/W |
| `adi_twi_Write(handle, buf, len, repeat_start)` | Write. When the last argument is true, this write ends with a repeated START and does not send STOP |
| `adi_twi_Read` | Read. The arguments mean the same as Write |
| `adi_twi_Close` | Close. After NAK, arbitration loss, or timeout, the controller can be left without a STOP. Without Close and Open again, later slaves fail with it |

#### Settings in this tree

`twi.c` uses only **TWI2**.

| Parameter | Value |
|-----------|-------|
| Prescale | 12 |
| Bit rate | 100 kHz |
| Duty cycle | 50% |

Functions wrapped by this tree:

| Function | Transaction on the wire |
|----------|-------------------------|
| `Twi2Open` / `Twi2Stop` | Open or close |
| `Twi2DevAddrSet` | Set the address only, for a following `Twi2RegShtWr` / `Twi2RegShtRd` |
| `Twi2DevRegShtWr` | One write of `{reg, data}`, no repeated START |
| `Twi2DevRegShtRd` | Write a 1-byte address with repeated START, then read 1 byte |
| `Twi2DevRegLngWr` | Address in big-endian, 1, 2, or 4 bytes, `adi_twi_Write(..., true)`; then the data, `adi_twi_Write(..., false)` |

Each device init does its own Open, access, and Stop. Slave addresses:

| Slave | 7-bit address | Who opens it |
|-------|---------------|--------------|
| GPIO switch U6 | `0x22` | `Sw0Init` |
| ADAU1962 | `0x04` | `Adau19620Init` |
| ADAU1979 | `0x11` | `Adau19790Init` |
| AD2428 master | `0x68` | `Ad24280Init` / `Ad24280Mon` |
| AD2428 bus side | `0x69` | The same session. The `dev` field in the script |

Codec registers are all 1 address byte + 1 data byte, using the short write. After the DAC configuration is written it is read back. A mismatch calls `ShtLog`.

### 3.4 TDM / I2S and SPORT

The library is `adi_sport`, header `<drivers/sport/adi_sport.h>`. The protocol is TDM. The frame can also be configured as I2S. After the six paths finish together, the group callback raises the audio interrupt with `adi_sec_Raise`, and `adi_int_InstallHandler` installs that interrupt.

#### Protocol

A digital-audio serial port uses a shared clock to place many samples in one frame. Three wires (or more data wires):

| Wire | Role |
|------|------|
| BCLK | Bit clock. One edge moves one bit |
| FS | Frame sync. Marks the start of a frame. Also called LRCLK or SYNC |
| DATA | Samples. There can be several wires in parallel, sharing one BCLK/FS pair |

Synchronization is external: data has a setup and hold relative to a BCLK edge, and the start of a frame is relative to FS. Whoever generates BCLK and FS is the master. A slave only samples. It does not generate those two clocks. A link can have only one clock master.

Two common frames:

| | Classic I2S | TDM |
|--|-------------|-----|
| FS shape | About 50% duty. One half of the frame is left, the other is right | A pulse one BCLK wide, followed by N slots |
| Slot count | 2 | 8, 16, or more |
| Data vs FS | Usually 1 BCLK late (early / I2S delay) | Can also be early: FS is one BCLK before the MSB of slot 0 |
| Bit order | Almost always MSB first | MSB first is the default |

This link uses a **TDM pulse frame**, not a 50% LRCLK. At 48 kHz, 16 slots per frame, 32 BCLK per slot, one frame has 512 BCLK, and BCLK = 24.576 MHz. The valid data in a slot can be shorter than 32 bits (24 or 16, for example). With MSB alignment, the unused bits are padded in the low bits.

An I2S frame is the figure below. WS low is the left channel. WS high is the right channel. One SCK after WS changes, the MSB of the new word begins. The end of a word is the LSB. Estonian labels on the figure: Taktsignaal is SCK, Sõnavaliku signaal is WS, Andmesignaal is SD, VASAK HELIKANAL is the left channel, PAREM HELIKANAL is the right channel, SÕNA is one word.

![I2S frame: WS, MSB delay, left and right](fig/i2s_frame.png)

Drawn by Matthial, CC0. [Wikimedia Commons: I²S ajastusdiagramm.png](https://commons.wikimedia.org/wiki/File:I%C2%B2S_ajastusdiagramm.png)

The same author redrew the timing limits from the Philips / NXP I2S specification. T is the SCK period. SCK high and SCK low are each at least 0.35T. The receiver requires setup time tsr of at least 0.2T and hold time thr of at least 0.

![I2S timing requirements](fig/i2s_timing.png)

Drawn by Matthial, CC0. [Wikimedia Commons: I²S ajastusnõuded.png](https://commons.wikimedia.org/wiki/File:I%C2%B2S_ajastusn%C3%B5uded.png)

The next figure is one data wire in this tree. SPORT0 `adi_sport_ConfigMC(..., 1, 15, ...)` is 16 slots and a frame delay of 1. `adi_sport_ConfigFrameSync` has `bActiveHighFS` true and `bLateFS` false: FS is high for only one BCLK, and the MSB of slot 0 is one BCLK after that pulse. Each slot is 32 BCLK, MSB first. SPORT1 and SPORT2 pass 31, which is two wires of this shape.

![TDM16 in this tree: pulse FS, MSB one BCLK later](fig/tdm16.png)

When two DATA wires share one BCLK/FS pair, each wire is still its own TDM16. Software can pack the two wires into one 32-slot buffer. There is no 32-slot wire on the pins.

The sample edge must match on both ends. The master changes data on one edge. The slave samples on the other, with setup time in between. At 24.576 MHz, half a bit is about 20 ns. Trace, cable, and device delay eat that margin, so the receiver sometimes has to be one edge away from the transmitter.

#### Library calls

The SHARC serial port is the SPORT. One SPORT splits into half-ports A and B. One can transmit and one can receive, sharing the clock that comes in from outside. Multichannel mode (`ADI_SPORT_MC_MODE`) is TDM. It is not the 50% frame mode of stereo I2S.

`adi_sport_ConfigClock(h, nClockRatio, bUseIntlClock, bFallingEdge, bGatedClk)`:

| Argument | Meaning |
|----------|---------|
| `nClockRatio` | Written to the clock divider register. The driver comment says the internal clock frequency is `fsclk / (nClockRatio + 1)`. With an external clock, the BCLK on the pin is not produced by this divider |
| `bUseIntlClock` | `true` generates the clock on chip. `false` uses an external BCLK |
| `bFallingEdge` | `true` samples data and frame sync on the BCLK falling edge. `false` uses the rising edge |
| `bGatedClk` | Gated clock. The driver ignores it in multichannel mode |

`adi_sport_ConfigData(h, eDataType, nWordLength, bLSBFirst, bEnablePack, bRightJustifiedMode)`:

| Argument | Meaning |
|----------|---------|
| `eDataType` | `ADI_SPORT_DTYPE_SIGN_FILL` is sign extension |
| `nWordLength` | Word length minus 1. 31 means 32 bit |
| `bLSBFirst` | `false` is MSB first |
| `bEnablePack` | Packing |
| `bRightJustifiedMode` | Right justified |

`adi_sport_ConfigFrameSync(h, nFsDivisor, bFSRequired, bInternalFS, bDataFS, bActiveHighFS, bLateFS, bEdgeSensitiveFS)`:

| Argument | Meaning |
|----------|---------|
| `nFsDivisor` | Written to the frame divider. With an external FS, the frame period is decided by the external master |
| `bFSRequired` | Whether serial mode requires frame sync. The driver ignores it in multichannel mode |
| `bInternalFS` | `false` is an external FS |
| `bDataFS` | On transmit, whether to use a frame sync that is independent of the data. On receive, the driver forces data-independent |
| `bActiveHighFS` | `true` is active high |
| `bLateFS` | `true` is late. `false` is early (FS is one BCLK before the MSB) |
| `bEdgeSensitiveFS` | `true` is edge sensitive. `false` is level sensitive |

`adi_sport_ConfigMC(h, nFrameDelay, nNumSlots, nWindowSize, bEnableDMAPack)`:

| Argument | Meaning |
|----------|---------|
| `nFrameDelay` | BCLK cycles between the FS pulse and the first data bit, 0–15 |
| `nNumSlots` | The argument name is the slot count. The implementation writes it straight into the window-size field of MCTL. In hardware that field is the slot count minus 1 |
| `nWindowSize` | Start offset of the window inside the 1024-channel range |
| `bEnableDMAPack` | Multichannel DMA packing |

`adi_sport_SelectChannel(h, start, end)` enables a contiguous run of slots. `adi_sport_CreateGlobalGroup` combines several half-ports into one group so they start and stop together. The last argument of `adi_sport_DMATransfer`: use `ADI_SPORT_CHANNEL_PRIM` when only the primary data pin is connected; use `ADI_SPORT_CHANNEL_PRIM_SEC` when both primary and secondary pins carry data. DMA `XModify = 4` means 4 bytes per sample.

Open order is Open, configure, create the group, attach descriptors, Enable each half-port, then `adi_sport_GlobalEnable(true)`. If GlobalEnable runs before the clock exists, DMA spins or slips with no frame.

#### Settings in this tree

`SpInit` in `sport.c`. All six are `ADI_SPORT_MC_MODE`, external clock, gating off.

Shared settings: `ConfigData(..., SIGN_FILL, 31, false, false, false)`; `ConfigClock` with `nClockRatio = 32`, `bUseIntlClock = false`, `bGatedClk = false`; `ConfigFrameSync(..., 31, false, false, false, true, false, true)`, which is external FS, active high, **early** (`bLateFS = false`), edge sensitive. `ConfigMC` frame delay is 1, window offset is 0, DMA packing is on.

| Half-SPORT | Direction | `bFallingEdge` | 3rd arg of `ConfigMC` | `SelectChannel` | DMA channels |
|------------|-----------|----------------|------------------------|-----------------|--------------|
| SP0A | TX → DAC | `true` (falling) | 15 (16 slots) | 0–15 | Primary only |
| SP0B | RX ← ADC | `false` (rising) | 15 | 0–15 | Primary only |
| SP1A | TX → A2B0 | `false` (rising) | 31 (32 slots) | 0–31 | Primary + secondary |
| SP1B | RX ← A2B0 | `true` (falling) | 31 | 0–31 | Primary + secondary |
| SP2A | TX → A2B1 | `true` | 31 | 0–31 | Primary + secondary, no hardware |
| SP2B | RX ← A2B1 | `true` | 31 | 0–31 | Primary + secondary, no hardware |

SP0B receives the ADC on the rising edge, the same edge the ADC uses to send. Sampling on the opposite edge does not line this path up. The reason, and the risk that is still there, are in section 4. SP1B uses the opposite edge from SP1A, to buy setup time on the A2B return path. The group callback converts fixed point and float, and raises `INTR_TRU0_INT4`. The algorithm-side entries are `adc_in`, `dac_out`, `a2b0_in`, `a2b0_out`, `a2b1_in`, `a2b1_out`. They return a channel-major `float*`.

### 3.5 ADAU1962

There is no separate codec library. Registers go through the TWI in section 3.3: `Twi2Open`, `Twi2DevAddrSet`, `Twi2RegShtWr`, `Twi2RegShtRd`, `Twi2Stop`. The serial protocol is the TDM in section 3.4. This part is the BCLK/FS master. Specifications are in section 2.

#### Protocol

On this chain the ADAU1962 has two roles: I2C slave, and TDM clock master.

The control plane is the I2C in section 3.3. The 7-bit address is set by the ADDR pin. A register is 1 address byte plus 1 data byte. Power-up order: supplies and reset are already released, write the PLL first, wait for lock, then write the serial format, and finally bring the DAC channels out of power-down. Until the PLL locks there is no BCLK/FS derived from MCLK, and every downstream slave has no frame.

The serial plane is the TDM in section 3.4. When this part is master, it divides BCLK and FS from MCLK. The ratio of MCLK to the sample rate is the multiplier: 24.576 MHz / 48 kHz = 512, which is MCS at 512×fs. The frame format has to be the same set of numbers as every slave: TDM16, 32-bit slots, early FS, MSB first, and an agreed sample edge. If the master changes one field, SPORT, ADC, and A2B have to change with it.

#### Library calls

The DSP has no dedicated ADAU driver. Configuration is a TWI short write, then a read-back. The entry in this tree is `Adau19620Init()`.

#### Settings in this tree

Address `0x04`. The three PLL writes are in `adau19620_pll`, with a spin of `0xFFFF` between them, then `PLL_CLK_CTRL1` (`0x01`) is read until **bit 2 (PLL_LOCK, read-only)** is 1. Timeout is about `0xFFFF` reads. On failure it only logs. Later configuration and A2B discovery still continue.

| Order | Register | Value | Meaning |
|-------|----------|-------|---------|
| PLL 1 | `PLL_CLK_CTRL0` `0x00` | `0x01` | Power up first with a value near reset |
| PLL 2 | `PLL_CLK_CTRL0` | `0x05` | 24.576 MHz / 48 kHz = 512 |
| PLL 3 | `PLL_CLK_CTRL1` `0x01` | `0x22` | Start the PLL. Bit 2 is left for the lock status. Bit 2 of the written value itself is 0 |
| Power-down | `PDN_CTRL_1/2/3` | `0x00`, `0xFF`, `0x0F` | Channels stay powered down at first |
| Serial | `DAC_CTRL0` `0x06` | `0x01` first, `0x20` last | `0x20`: SAI=`100` TDM16, FS=`00` which is 48 kHz |
| Serial | `DAC_CTRL1` `0x07` | `0x43` | MSB first, sample on BCLK falling edge, master, 32 bit |
| Serial | `DAC_CTRL2` `0x08` | `0x00` | 256× OSR |
| Mute / volume | `0x09`–`0x17` | `0x00` | Not muted. Master volume and DAC1–DAC12 are the 0 dB code |
| Drive | `PAD_STRGTH` `0x1C` | `0x00` | Default drive strength |
| Power | `DAC_PWR1/2/3` | `0xAA` | Channel power bits |
| Leave power-down | `PDN_CTRL_2/3` | `0x00`, `0x00` | Before the final `DAC_CTRL0 = 0x20` |

### 3.6 ADAU1979

There is no separate codec library. Registers likewise go through TWI: `Twi2Open`, `Twi2DevAddrSet`, `Twi2RegShtWr`, `Twi2RegShtRd`, `Twi2Stop`. The serial protocol is TDM. This part is a slave. Specifications are in section 2.

#### Protocol

On this chain the ADAU1979 is an I2C slave and an SAI slave. It does not generate BCLK/FS. The sample edge and the frame format have to follow the DAC master.

The control plane is again a 1-byte register address. Before the PLL locks, the serial slave will misread the bits on the data pin. An SAI slave has to be told: TDM or I2S, slot width, data width, whether FS is a pulse or a 50% square wave, MSB first or LSB first, and that it is a slave.

Data width and slot width are not the same number. With a 32-BCLK slot and 24-bit data, the wire still occupies 32 bits, and the low bits are padded with 0. The FS field selects a sample-rate range, not a free-running hertz value. 48 kHz falls in the 32–48 kHz range.

#### Library calls

Again, only TWI short writes. The entry is `Adau19790Init()`.

#### Settings in this tree

Address `0x11`. PLL: `M_POWER (0x00) = 0x01`, `PLL_CONTROL (0x01) = 0x03`. Bit 7 is PLL_LOCK (read-only, polled). The low MCS bits `011` are 512×fs for 32–48 kHz.

`SAI_CTRL0 (0x05) = 0x22`:

| Bits | Field | Value | Meaning |
|------|-------|-------|---------|
| [7:6] | SDATA_FMT | `00` | Data is 1 BCLK after the FS edge |
| [5:3] | SAI | `100` | TDM16 |
| [2:0] | FS | `010` | 32–48 kHz. `011` would be 64–96 kHz |

`SAI_CTRL1 (0x06) = 0x08` (only bit 3 is 1):

| Bit | Field | Value | Meaning |
|-----|-------|-------|---------|
| 7 | SDATA_SEL | 0 | Data leaves on SDATAOUT1 |
| [6:5] | SLOT_WIDTH | `00` | 32 BCLK per slot |
| 4 | DATA_WIDTH | 0 | 24 bit. This bit is 1 for 16 bit |
| 3 | LR_MODE | 1 | Frame sync is a pulse one BCLK wide |
| 2 | SAI_MSB | 0 | MSB first |
| 1 | BCLKRATE | 0 | In master mode, 32 BCLK per channel. This part is a slave. The clock comes from outside |
| 0 | SAI_MS | 0 | BCLK/FS slave |

`BLOCK_POWER_SAI (0x04)` is `0x70` first, then `0x7F`: bit 6 BCLKEDGE=1 (data changes on the rising edge), bit 5 LDO and bit 4 VREF come on first; `0x7F` then enables the four ADC channels. SP0B therefore samples on the rising edge. In TDM16, receiving on the falling edge again puts the BCLK period plus the round-trip delay of this path up against the time this ADC takes to handle one bit, and the frame does not line up. After the edge is inverted it is still against that limit. The occasional noise is left in section 4. `CMAP12 = 0x01` and `CMAP34 = 0x23` swap adjacent channels relative to the reset values `0x10` / `0x32`. The algorithm listens with that map. Post-gain on all four channels is `0xA0` (0 dB). Over-temperature drive is `0xF0`. `MISC_CONTROL = 0x00`.

### 3.7 A2B

There is no A2B-specific library. Discovery and registers go through TWI: `Twi2Open`, `Twi2DevRegShtWr`, `Twi2DevRegShtRd`, `Twi2DevRegLngWr`, `Twi2Stop`. The protocol on the bus is A2B. The port that faces the SHARC is TDM. Specifications are in section 2.

#### Protocol

A2B is a daisy chain. The physical layer is a differential pair plus upstream and downstream power. It is not the three I2S wires. Synchronization is the master's superframe: the master locks its own PLL first, then discovers slaves one level at a time on the response cycle. Until discovery finishes, I2C and data slots of downstream nodes do not exist.

The side that faces the DSP is again a TDM/I2S port. The transceiver is a slave to the SHARC. BCLK/FS must come in from outside. The master PLL lock has to see that clock pair. A debugger such as USBi only bridges I2C. It does not generate BCLK/FS.

Local control is still I2C. The master has two 7-bit addresses: one reaches the master itself, and one is forwarded by the master to the current bus-side slave. Discovery writes `DISCVRY`, then waits until the interrupt type becomes “discovery done.” After every node has arrived, write “end discovery.” After the slot structure changes, write “new structure” once more so the nodes already discovered follow it.

The fields that line up directly with TDM are: TDM mode, slot width, whether SYNC is a pulse or 50%, whether SYNC is early or late relative to the MSB, which BCLK edge each direction uses, how many data pins are enabled, and whether pins are interleaved. Two data pins that are not interleaved means the low half of the slots is on the first pin and the high half is on the second. If only one receive pin is enabled, data on the other pin does not enter the bus.

Some interrupt status registers clear on read. The error counter clears only when written with 0. If the monitor and the script playback each read once, each one clears the interrupt the other just saw.

#### Library calls

The DSP has no A2B-specific peripheral. Discovery and registers both go through TWI. This tree packs the commands exported by SigmaStudio into `Ad2428Reg`, and `Ad2428Cfg` plays them back.

| Field | Meaning |
|-------|---------|
| `dev` | I2C address |
| `op_code` | `WRITE 0` / `READ 1` / `DELAY 2` |
| `reg_width` | Number of register-address bytes |
| `reg` | Address |
| `val_width` / `val_len` / `val_ptr` | Payload |

The entries are `Ad24280Init()` and `Ad24280Mon()`. `Ad24280Init` opens TWI2, plays `ad24280_cfg`, then closes it.

#### Settings in this tree

`ad24280_cfg` has **829** entries: WRITE 765, READ 49, DELAY 15. Every entry has `reg_width`, `val_width`, and `val_len` of 1. Addresses: `0x68` × 158, `0x69` × 656, `0x00` × 15 (only on DELAY). Topology comment: 12 slaves, 2 mics per node, 48 kHz, sample on the falling edge, FS rising-edge pulse, early FS, TDM16, 32-bit slots, transceiver is a slave relative to the SHARC.

Playback rules: a one-byte WRITE uses `Twi2DevRegShtWr`; the READ return value is discarded (reading `INTTYPE` clears the interrupt); DELAY busy-waits `value × 0x100000`. `val_len == 2` takes `val_ptr[1]`, otherwise `val_ptr[0]`. That busy-wait is only a pause. Master running and slave discovery keep polling after it, until `MSTR_RUNNING` / `DSCDONE`, or until `TIME_BND`. `val_width > 1` returns immediately. This table never hits that path.

Two polls are tied to this table:

- After the DELAY at index `i == 1` (the first DELAY, value `0x19`), wait until `INTTYPE` is **255** `MSTR_RUNNING`.
- When the previous register is **`0x13` DISCVRY**, wait after this DELAY until `INTTYPE` is **24** `DSCDONE`, and add 1 to `node_num`.

The response cycles of the 12 discoveries get shorter, one level at a time: `0x46, 0x42, 0x3E, 0x3A, 0x35, 0x31, 0x2D, 0x29, 0x25, 0x21, 0x1D, 0x19`. The 15 delay bytes: `0x19`, `0x01`, then 12 times `0x32`, then `0x01`.

Three writes of master `CONTROL (0x12)`. Bits bit7→bit0 are `MSTR, Reserved, Reserved, XCVRBINV, SWBYP, SOFTRST, ENDDSC, NEWSTRCT`:

| Value | Bits | When |
|-------|------|------|
| `0x84` | MSTR \| SOFTRST | First entry of the table. Become the master and soft-reset |
| `0x81` | MSTR \| NEWSTRCT | After the soft reset, and again after the slot structure is written |
| `0x82` | MSTR \| ENDDSC | Last entry of the table. End discovery |

`CONTROL` of the 12 slaves is written `0x00`. `XCVRBINV` is not set. The script assumes a crossover cable, not a straight cable.

Written before the first `DISCVRY` (the manual requires `I2SGCFG` before discovery):

**`I2SGCFG (0x41) = 0x44`**. bit7→bit0: `INV, EARLY, ALT, TDMSS, RXONDTX1, TDMMODE[2:0]`.

| Bit | Field | Value | Meaning |
|-----|-------|-------|---------|
| 7 | INV | 0 | A rising SYNC edge corresponds to channel 0 |
| 6 | EARLY | 1 | SYNC is one BCLK before the MSB of channel 0 |
| 5 | ALT | 0 | SYNC is a pulse 1 BCLK wide |
| 4 | TDMSS | 0 | Slots are 32 bit |
| 3 | RXONDTX1 | 0 | DTX1 is not reused as a third receive pin |
| [2:0] | TDMMODE | `100` | TDM16 |

**`I2SCFG (0x42) = 0x93`**. bit7→bit0: `RXBCLKINV, RX2PINTL, RX1EN, RX0EN, TXBCLKINV, TX2PINTL, TX1EN, TX0EN`.

| Bit | Field | Value | Meaning |
|-----|-------|-------|---------|
| 7 | RXBCLKINV | 1 | DRX is sampled on the BCLK falling edge |
| 6 | RX2PINTL | 0 | The two receive pins are not interleaved. Only DRX0 is enabled here |
| 5 | RX1EN | 0 | DRX1 is off |
| 4 | RX0EN | 1 | Downstream enters the bus only from DRX0 |
| 3 | TXBCLKINV | 0 | DTX changes on the BCLK rising edge |
| 2 | TX2PINTL | 0 | The low 16 slots are on DTX0, the high 16 on DTX1 |
| 1–0 | TX1EN, TX0EN | 1, 1 | Both transmit pins are on, matching the 32 slots of the software RX buffer |

**`SLOTFMT (0x10) = 0x42`**: upstream 24 bit, uncompressed, downstream 16 bit. Slots that are not a full 32 bit are MSB-aligned on the I2S port. **`DATCTL (0x11) = 0x03`**: upstream and downstream data slots are both enabled. **`SWCTL (0x09)`** is written `0x01` (downstream power switch only) and `0x21` during discovery. `I2SRRATE = 0x01` is written as exported. It is not interpreted as another sample rate. The master clock is still the DAC's 48 kHz.

`INTMSK0 = 0x70`, `INTMSK2 = 0x0D`, `BECCTL = 0xFF`, `RESPCYCS = 0x46`. `Ad2428Mon` reads `INTSRC`, `INTTYPE`, and `BECNT`, then writes `BECNT` to 0. Error types 0–6 are counted in `data_err_cnt`.

`Ad24280Init` calls `Twi2Open`, plays the script, and `Twi2Stop` directly. The order for using USBi and BCLK/FS is in section 4.

### 3.8 Board-level GPIO switch

There is no separate library, and there is no second bus. `Sw0Init` calls `Twi2Open`, `Twi2DevAddrSet`, `Twi2RegShtWr`, and `Twi2Stop`.

U6's register map matches a 16-bit I2C GPIO expander of the MCP23017 class: two 8-bit ports, direction registers `IODIRA` / `IODIRB`, output latches `GPIOA` / `GPIOB`. The 7-bit address is set by the address pins. `0x22` falls in the `0x20`–`0x27` range. The description below follows that register map. The orderable part number is whatever is silk-screened on the board.

```mermaid
flowchart LR
  DSP["SHARC TWI2"] --> U6["U6\n16-bit I2C GPIO"]
  U6 --> PA["Port A\ncodec enable and reset"]
  U6 --> PB["Port B\nSPDIF and other enables"]
```

#### Protocol

U6 on the carrier is an I2C GPIO expander. Its register layout matches an MCP23017-class device. It is not a third bus. The DSP writes the direction registers and the output latches through the I2C in section 3.3.

In the direction register, 1 is an input and 0 is an output. Power-up default is mostly inputs. If the direction is changed to output while the latch is still the reset value, the pin comes up at the wrong level. So write the output latch first, then the direction. Release an active-low reset pin only after power is already on. Codec datasheets have a lower bound on the wait after reset is released. Programming the PLL before that wait expires makes lock time out.

#### Library calls

There is no separate GPIO-controller driver. `Sw0Init()` opens TWI2, does the short writes in the table, then closes it.

#### Settings in this tree

Address `0x22`.

| Register | Address | Write |
|----------|---------|-------|
| IODIRA | `0x00` | `0x18`. bit4 and bit3 are inputs. The rest are outputs |
| IODIRB | `0x01` | `0x00`. Port B is all outputs |
| GPIOA | `0x12` | `0x05` in the enable stage, `0x25` in the release-reset stage |
| GPIOB | `0x13` | `0xFD` in both stages |

GPIOA bit7→bit0 (active-low pins are marked with `~`):

| bit | Pin | Enable `0x05` | Release reset `0x25` |
|-----|-----|---------------|----------------------|
| 7 | `~ADAU1979_EN` | 0, on | 0, held |
| 6 | `~ADAU1962_EN` | 0, on | 0, held |
| 5 | `~ADAU_RESET` | 0, still in reset | 1, released |
| 4, 3 | unused | 0 | 0 |
| 2 | `~MicroSD_SPI` | 1, not enabled | 1 |
| 1 | `PUSHBUTTON_EN` | 0 | 0 |
| 0 | `EEPROM_EN` | 1 | 1 |

GPIOB `0xFD`: bit1 `~SPDIF_DIGITAL_EN` is 0. The other bits stay at the inactive level.

After each `SwCfg` write, the code spins `nop` for `TIME_BND` (300000000). ADAU1962A Rev. A requires 300 ms after PU/RST. At CCLK 1 GHz, if each loop iteration is at least one cycle, this count is at least 300 ms. Enable and release-reset each wait once.

### 3.9 General-purpose timer

The library is `adi_tmr`, header `<services/tmr/adi_tmr.h>`. This is not a communications protocol.

#### Counting

This is not a communications bus. A general-purpose timer counts the system clock and raises an event when it reaches the period. Continuous PWM mode also drives a pulse on a pin. The pulse width is a fraction of the period. An interrupt can be attached to the period point. Work inside the callback has to be shorter than the period, or the next interrupt nests or is lost.

The period count for 1 ms is SCLK in hertz / 1000. If SCLK is not the nominal value, that millisecond is not a millisecond. This tree does not initialize the CGU. The EV-21593-SOM init code sets SCLK0 to 125 MHz, and `timer.c` hard-codes the period from that frequency.

```mermaid
flowchart LR
  clk["SCLK 125 MHz"] --> cnt["Count to 125000"]
  cnt --> irq["Period interrupt"]
  irq --> poll["Uart0Poll"]
  irq --> cnt
```

#### Library calls

| Function | Role |
|----------|------|
| `adi_tmr_Open(dev, mem, size, callback, arg, &handle)` | Open and register the callback |
| `adi_tmr_Config(handle, &cfg)` | Write `ADI_TMR_CFG_PARAMS` into the timer. Without this call, Enable uses the reset configuration |
| `adi_tmr_Enable` | Start or stop |
| `adi_tmr_Close` | Close |

Configuration fields that matter here: `Mode`, `IRQMode`, `ClkInSource`, `Period`, `Width`, `Delay`, `EnableGracefulStop`.

#### Settings in this tree

`timer.c`. TMR0, continuous PWM, interrupt at the period point, clock source is the system clock, period **125000**, pulse width is 1/4 of the period, delay 0, graceful stop allowed. The callback handles only `ADI_TMR_EVENT_DATA_INT`, and the only call inside it is `Uart0Poll`. The order in `Tmr0Init` is Open, fill the struct, `adi_tmr_Config`, Enable.

### 3.10 SPU

There is no public wire protocol for this. The library is `adi_spu`, header `<services/spu/adi_spu.h>`.

#### What it does on chip

The system protection unit decides which masters may access a peripheral. It has no clock wire and no data wire. The DMA engine is its own bus master. If the peripheral itself is allowed and the matching DMA channel is not, the CPU can open the device and DMA still cannot write the buffer.

Each protectable target has an ID. The ID changes with the part and the manual. It cannot be derived from the UART0 device number.

When the peripheral is allowed and the DMA channel is not, the CPU can open the UART and DMA still cannot write the buffer.

#### Library calls

`adi_spu_Init(dev, mem, …, &handle)` opens the SPU. `adi_spu_EnableMasterSecure(handle, id, true)` allows one target. This tree does that once at startup. It does not turn them off at runtime.

#### Settings in this tree

`Spu0Init` in `spu.c`, 9 targets:

| ID | Peripheral |
|----|------------|
| 63, 64 | SPORT0 A/B |
| 65, 66 | SPORT1 A/B |
| 67, 68 | SPORT2 A/B |
| 29 | UART0 |
| 79 | UART0 RX DMA (DMA21) |
| 80 | UART0 TX DMA (DMA20) |

Changing the UART or SPORT instance means changing this table at the same time.

### 3.11 SRU

There is no public wire protocol for this. Wiring uses the `SRU` macro in `<sru.h>`. DAI input enable is written directly to `pREG_PADS0_DAI0_IE` and `pREG_PADS0_DAI1_IE`.

#### What it does on chip

The signal routing unit is an on-chip crossbar. It is not a serial protocol. It connects one pin or peripheral signal to another input. Direction is set by the pad enable: when the output is enabled, the DSP drives the pin; when it is off, the pin is an input. Clock and data can be routed to several destinations.

A connection inside one DAI goes through the SRU. When the source and the destination belong to DAI0 and DAI1, the source still writes `SRU()`. The hardware path is the DRU between the two DAI sets. In this tree the DAC BCLK is on DAI1 PB05 and the A2B BCLK pin is on DAI0 PB03, which is `SRU(DAI1_PB05_O, DAI0_PB03_I)`.

#### Library calls

The macro is `SRU(source, destination)`. The source is a pin's `_O` or a SPORT data port's `_O`. The destination is another pin's `_I` or a SPORT clock/frame/data `_I`. `PBEN` is written with `HIGH` or `LOW`. A DAI group also has to write the input-enable register, or the pad does not pass the off-chip level into the crossbar.

#### Settings in this tree

Every connection is in the routing part of section 3.1. The order in `SruInit` is: enable DAI0/DAI1 inputs, route BCLK and FS, then connect the six data paths. This step happens before the DAC PLL, so when the call returns the wires do not yet have a stable 24.576 MHz.

---

## 4. Additional notes

**Clock before DMA.** Finishing the SRU wiring does not mean BCLK exists. The ADC and A2B have a frame only after the DAC PLL locks. SPORT `GlobalEnable` has to be the last step of the whole init.

**A software TDM32 is two wires.** `TDM_A2B = 32` is the primary data pin plus the secondary data pin. On the pins it is actually two TDM16 lines. The A2B script currently lets only DRX0 receive downstream.

**The SP1B edge is staggered on purpose.** The 4th argument of `adi_sport_ConfigClock`, `bFallingEdge`: SP1A is `false` (rising edge), SP1B is `true` (falling edge). After the A2B round trip and the traces, about 20 ns of half a bit at 24.576 MHz is not enough for both ends to use the same edge, and the timing mismatch shows up as noise, so this path is inverted.

**DMA indexes and algorithm indexes differ.** The hardware buffer is ordered by time. `AudioProcess` is ordered by channel, `ptr[ch * 48 + i]`. Write the indexes down before changing the mix.

**Take a float base address only once.** If each channel calls a function that returns a `float*`, the compiler will not keep an uncertain pointer in a register for long. The move then keeps fetching the pointer and the data cache, and the cost is about 30 MIPS. Taking the base pointer once and then indexing is about 7 MIPS. `AudioProcess` uses the latter.

**Put DMA buffers in L1, and align them the way the driver requires.** A driver has to deal with memory coherence across devices. There are three parts: cache, alignment, and compiler optimization. First, cache. If the memory is cached, the CPU sees the cache while the peripheral DMA sees only the memory its own driver was configured to use. The two devices then see different memory, which is not acceptable. On a SHARC core, L1 is not cached, so the buffers go straight into L1. Second, alignment. The ADSP-21593 cache line is 64 bytes, and flush and invalidate operate on that line. `ADI_CACHE_ALIGN` starts the buffer on a line boundary, so a neighboring variable is not in the same line and a write-back or invalidate does not take someone else's data with it. Last, compiler optimization. If code on one device sees a location that is read often and, from that device's point of view, never written, the compiler keeps it in a register. That optimization has to be forbidden, because the read and the write often happen on another device, so the location has to be `volatile`. The same applies to every driver that involves more than one device, UART included.

**One TWI failure spreads.** After a NAK or a timeout the controller may have no STOP, and that I2C error stays. Every later configuration fails. So each device, whether its configuration succeeded or not, has to run Open and Stop all the way through. The open/close cost buys isolation.

**USBi holds TWI2, and it does not produce a clock.** USBi is an I2C master on TWI2. It does not generate BCLK/FS, so the clock has to be initialized and running before USBi is used. In this tree, when discovering with SigmaStudio: let the firmware finish SPU, UART, TMR, switch, SRU, DAC, and ADC, confirm BCLK/FS is already coming out of the DAC, and confirm the firmware has already called `Twi2Stop`, then plug USBi in. If Stop has not happened yet, USBi is occupied and configuration fails.

**Boards without U6.** Some clone carriers do not have this I2C GPIO. A write to `0x22` NAKs, and the codec and A2B after it fail. Check the hardware manual first. If the part is not there, skip `Sw0Init`.


