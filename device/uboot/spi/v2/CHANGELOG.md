# SPI v2 candidate change record

Base: Full `a4f388b7a798ced5331b13d9c2d98bd265d2f2c4`, public v1 asset `g68-hybrid-2026.12.16-r1`.

CI follow-up: [run 49967096236](https://github.com/iiibeloved/iStoreOS-G68-Full/actions/runs/49967096236) exposed `scripts/config --set-str` inserting the previous value for each unescaped ampersand. Use nested DHCP checks and write the boot command without sed; require exact round-trip through olddefconfig. Keep failing configuration and DT (when built) in diagnostics. Add regression coverage for the DHCP opt-out and command serialization.

| v1 finding | v2 change | Verification boundary |
|---|---|---|
| The published SPI prefix is byte-for-byte the eMMC boot area; the RK356x SPI format was never built. | Use the same prepared U-Boot sources but build an independent SPI target. Enforce RKNS at 0x8000, FIT at 0x60000, and verified component hashes. | v1 negative test verified locally; candidate cross-build and positive byte verification required. |
| Published SPL DT lacks SPI controller/flash and SARADC. | Retain SFC/NOR and ADC/reference-supply in SPL and explicitly enable SPL board init and the Rockchip system-reset backend; verify the real compiled DT and linked SPL symbols. | Compile/DT still do not prove real ADC readings, BootROM USB enumeration or autonomous SPI start. |
| `bootflow scan -lb` returns 0 after an ordinary scan even when no OS boots. | Treat all returned scans as no handoff; explicitly scan USB/eMMC/NVMe/DHCP in order, repeat a group after the guarded fnOS fallback. | Mock tested; real U-Boot, slow media, DHCP and target board must pass. |
| Raw NVMe fallback read only a kernel, passed uninitialised ramdisk/DTB addresses. | Use only a validated file-based boot script on the identified fnOS BOOT layout. | Test actual installed fnOS version on fixture; do not infer success from a mock script. |
| SPI and eMMC could be rebuilt against different revisions or tagged with newer docs instead of the build commit. | Capture one iStoreOS SHA per workflow; candidate and firmware jobs can succeed/fail independently. Attach exact commits, hash and final DT/Kconfig to Actions. SPI candidate stays out of stable Releases. | Keep GitHub Actions run link and retain the log; no real board claim until report with hashes and board ID exists. |

## 2026-12-20 cold-boot fix sync from standalone SPI repo

The Full-repo SPI candidate assets were brought in line with the fixes proven on
the standalone image (TTL round1-3):

- `spi-v2.dtsi`: `u-boot,spl-boot-order` pinned to `/spi@fe300000/flash@0` only
  (no `same-as-spl`, no eMMC fallback); `flash@0` keeps
  `compatible = "jedec,spi-nor", "spi-nor"` and `spi-max-frequency = <24000000>`
  (20 MHz is below RK3568 `sclk_sfc`'s 24 MHz floor and made SFC probe fail).
- `build-candidate.sh`: require `SPI_FLASH_WINBOND` in `symbols[]` and assert
  `CONFIG_SPI_FLASH_WINBOND=y`, pin `spl-boot-order`, and validate the SPL DTB
  compatible/frequency values instead of the stale single-string checks.
- `nsy-g68-plus-rk3568_defconfig`: `CONFIG_SPI_FLASH_WINBOND=y` so the SPL
  `SPI_FLASH_TINY` ID table contains Winbond's `0xef6019` entry (board chip is
  W25Q256JWEQ; `w25q256fw` is only U-Boot's ID-table template name). Without it
  `spi_nor_read_id()` returned `-EMEDIUMTYPE` (dev_dbg, invisible on TTL) and
  SPL fell back to `BOOT_DEVICE_MMC1`.
- `verify-spi.py`, `verify-uboot.sh`, `verify-spi-image.sh`: assert the SPL DTB
  has `jedec,spi-nor`, SPI-only boot order and an explicit rate >=24 MHz, check the
  Winbond config in defconfig/build script, and match the v2 bootcmd anchors
  (`SPI-BOOT scan`, `bootflow scan -lbG`, `SPI-FB NVMe fnOS fallback`).

## round4 (2026-12-21) — SF_DEFAULT_SPEED 1MHz overrides DT 24MHz

Real board after v6: `Trying to boot from SPI` appears, but SPL dies with
`set_freq=1000000Hz fail ... Cannot set speed (err=-2)` / `SPI probe failed` /
`failed to boot from all boot devices`; no media boots because SPL never
loads a proper and there is no fallback.

`spl_spi_load_image()` calls `spi_flash_probe(bus, cs, CONFIG_SF_DEFAULT_SPEED,
CONFIG_SF_DEFAULT_MODE)`; `_spi_get_bus_and_cs()` applies that speed over the
DT `spi-max-frequency`. Compiled default 1MHz < RK3568 SFC 24MHz floor ->
`clk_set_rate` -ENOENT (-2) -> SFC probe fails. (The earlier 20/24MHz errors
were from the old proper on eMMC; this 1MHz is SPL itself on the SPI path.)

Fix: pin `CONFIG_SF_DEFAULT_SPEED=24000000` in defconfig and build-candidate,
and assert in `verify-uboot.sh`. Expected TTL: no `set_freq` error,
`Trying to boot from SPI` then `SPI-BOOT scan ...`.
