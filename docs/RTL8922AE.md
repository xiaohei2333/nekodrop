# RTL8922AE (BE generation, Wi-Fi 7)

The Realtek RTL8922AE (`10EC:8922`) is the PCIe member of Realtek's BE
generation — the Wi-Fi 7 successor to the 8852CE that nekodrop already drives.
It is a different MAC/PHY generation, not another 8852 variant, so it needs its
own backend in devourer and its own device ID in the register proxy.

This document records what the port does, what it does not, and how to check it.

## What works

| Layer | State |
|---|---|
| Register proxy binding (`10EC:8922`) | works: the INF carries the device ID, `CardCatalog` activates the card, `nekodrop-radio-rtl.exe` opens it |
| Firmware download | works: WLAN suite, BBMCU0, BB_REG, with the chip's own 24-byte FWDL descriptors |
| MAC init | works: `mac_init` completes |
| RF / BB channel set | works at 20 MHz (channel 44, Country CN verified) |
| VIF | works: ADHOC vif, so the radio can sit on a channel and inject |
| TX | works: CH8 for management (qsel `0x12`), CH0 for data (qsel 0) |
| RX | works: monitor-mode beacon / control / management frames through RXQ0 |
| Per-frame RSSI | works, from the PPDU status report header (see below) |

## Not implemented

- **80 MHz.** The RF/BB setup here covers 20 MHz only. Asking for 80 leaves RX
  dead after the first channel move, so `RadioBackends` pins this card to 20 MHz.
- **WDE page reclaim from the TX side.** RPQ0 report records are consumed, but
  the TX RPP path (`rtw89_pci_parse_rpp_v1`) is not implemented: a long data
  run can stop fetching after roughly 1.7 k frames. Management traffic on CH8
  is unaffected in the tests so far.
- **BE efuse map.** Identity and a few fields are read; the full map is not.
- **IE01 OFDM report.** SNR/EVM per subcarrier is not parsed.
- **Vendor BBMCU pre-config payload.** The download path is the upstream one.

## Why RSSI needed its own parse

On the BE generation the RX descriptor's `phy_rpt_size` is 0 — the 8-byte PHY
report that earlier generations append to the descriptor simply is not there,
so the rssi field derived from it is always empty and a consumer that filters
on signal strength drops every frame as if it were -110 dBm (OWL's `awdl_rx_action`
does exactly that above `RSSI_THRESHOLD_DEFAULT`).

The value lives in the PPDU status report instead: the first eight payload bytes
carry `w0` (IE_MAP, length, RSSI_AVG) and `w1` (per-chain RSSI_A/B/C/D). The
conversion is rtw89's: `((raw >> 1) - 110) dBm`. The `VALID` bit is not reliable
on this part, and the kernel's monitor path does not consult it either.

Measured on hardware, channel 44: `w0 = 0xa4070001`, `w1 = 0x0014006f` →
RSSI_A 111 → -55 dBm, which matches what the same frame reads on a Mac peer.

## Where the code lives

- `src/be/` — `FwImage`, `HalBe` (FWDL, BBMCU, MAC init, channel), `RtlBeDevice`
  (rings, RX loop, RSSI, TX queue selection), `BeRegs` / `BeRegGen`, `BeVifConst`
- `src/PcieDmaBe.{h,cpp}` — CH0/CH8 TX rings, RXQ0, RPQ0, the WDE page pool, and
  the cache maintenance the host must do before the chip fetches a descriptor
- `examples/be8922probe` — layer-by-layer bring-up probe, useful when a card
  answers at one layer and not the next
- `tests/be_fw_image_selftest` — firmware image parsing, no hardware needed

The TX ring is 64 entries on both sides (`B030`/`B040` = `0x0040`). A host ring
of 64 against a hardware ring of 100 was the first bug found here: the chip
fetched past the ring and TX wedged with `wd page` errors.

## Firmware

`scripts/fetch-deps.ps1` pulls the five `rtw89/rtw8922a_fw*.bin` images and the
licence from the pinned linux-firmware commit, each by SHA-256. The flat image
plus the `-1..-4` variants are all fetched because rtw89 selects one by the die's
efuse ECV, which is only known once the card answers.

## Checking a card

```
build\rtlradio\be8922probe.exe          # bring-up, layer by layer
ctest -R be_fw_image_selftest           # offline image parsing
```

With nekodrop installed, `NekoDropService` takes the card through the register
proxy; the radio log shows `ready on channel N` and the per-frame `rssi=` values.
