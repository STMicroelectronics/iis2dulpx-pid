---
pagetitle: Release Notes for IIS2DULPX Component
lang: en
header-includes: <link rel="icon" type="image/x-icon" href="_htmresc/favicon.png" />
---

::: {.row}
::: {.col-sm-12 .col-lg-4}

<center>
# Release Notes for IIS2DULPX Component Driver
Copyright &copy; 2022 STMicroelectronics\

[![ST logo](_htmresc/st_logo_2020.png)](https://www.st.com){.logo}
</center>

# License

This software component is licensed by ST under BSD 3-Clause license, the "License".
You may not use this component except in compliance with the License. You may obtain a copy of the License at:

[BSD 3-Clause license](https://opensource.org/licenses/BSD-3-Clause)

# Purpose

This directory contains the IIS2DULPX component drivers.
:::

::: {.col-sm-12 .col-lg-8}
# Update history

::: {.collapse}
<input type="checkbox" id="collapse-section11" checked aria-hidden="true">
<label for="collapse-section11" aria-hidden="true">V5.0.0 / 01-Dec-2026</label>
<div>

## Main changes

- Fix MISRA errors
- API names: move get/set suffix just after the sensor name

##

</div>

<input type="checkbox" id="collapse-section10" aria-hidden="true">
<label for="collapse-section10" aria-hidden="true">V4.1.2 / 08-Oct-2026</label>
<div>

## Main changes

- Fix gcc and clang warings
- Fix MISRA issues
- Add variable initialization in all APIs

##

</div>

<input type="checkbox" id="collapse-section9" aria-hidden="true">
<label for="collapse-section9" aria-hidden="true">V4.1.1 / 18-Mar-2026</label>
<div>

## Main changes

- Revert: Split pin_int struct (commit 84f1b49)
- Change switch cases to use hex values

##

</div>

<input type="checkbox" id="collapse-section8" aria-hidden="true">
<label for="collapse-section8" aria-hidden="true">V4.1.0 / 09-Mar-2026</label>
<div>

## Main changes

- Move doxygen comment blocks from .c to .h
- Re-order update history with most updated on top

##

</div>

<input type="checkbox" id="collapse-section7" aria-hidden="true">
<label for="collapse-section7" aria-hidden="true">V4.0.0 / 15-Jan-2026</label>
<div>

## Main changes

- Fix wake_dur_t enum definition and its usage in wakeup_config_set/get
- Fix smart_power_cfg_t bitfield size
- Fix i3c_if_ctrl bitfield definition and i3c_configure_get API
- Split pin_int struct into pin_int1 and pin_int2
- Fix return values in mem_bank_get API

##

</div>

<input type="checkbox" id="collapse-section6" aria-hidden="true">
<label for="collapse-section6" aria-hidden="true">V3.0.0 / 05-Nov-2025</label>
<div>

## Main changes

- add fsm_wr_ctrl_en_set/get APIs
- use priv_data to save smartxl_func_cfg_access_t
- fix ln_pg_read_read/write (clean pg_read bit)
- Add `sw_reset`, `sw_por`, `reboot`, and `embedded_state_set` APIs

##

</div>

<input type="checkbox" id="collapse-section5" aria-hidden="true">
<label for="collapse-section5" aria-hidden="true">V2.0.0 / 07-Oct-2025</label>
<div>

## Main changes

- Added checks before writes to avoid random content from being written
- Changed fifo_mode_set API
- Added missing read in stpcnt_mode_get function for 'step_counter_in_fifo' parameter
- Adding CODE_OF_CONDUCT.md and SECURITY.md
- Fix pin_int2_route_get API

##

</div>

<input type="checkbox" id="collapse-section4" aria-hidden="true">
<label for="collapse-section4" aria-hidden="true">V1.1.0 / 07-Jul-2025</label>
<div>

## Main changes

- Fix driver formatting options
- Added pointer to private data in stmdev_ctx_t
- Remove unused status parameter
- Removed useless reg write in emb_fsm_en_get
- Fix inact_odr_t enum variants

##

</div>

<input type="checkbox" id="collapse-section3" aria-hidden="true">
<label for="collapse-section3" aria-hidden="true">V1.0.2 / 16-Apr-2025</label>
<div>

## Main changes

- Fix fifo_mode_set

##

</div>

<input type="checkbox" id="collapse-section2" aria-hidden="true">
<label for="collapse-section2" aria-hidden="true">V1.0.1 / 07-Apr-2025</label>
<div>

## Main changes

- fix drdy event clearing
- fix RESET case in init_set()

##

</div>

<input type="checkbox" id="collapse-section1" aria-hidden="true">
<label for="collapse-section1" aria-hidden="true">V1.0.0 / 12-Feb-2025</label>
<div>

## Main changes

### First release

- First official release [ref. DS v1.0]

##

</div>

:::


:::
:::

<footer class="sticky">
::: {.columns}
::: {.column width="95%"}
For complete documentation on IIS2DULPX,
visit:
[IIS2DULPX](https://www.st.com/resource/en/datasheet/iis2dulpx.pdf)
:::
::: {.column width="5%"}
<abbr title="Based on template cx566953 version 2.0">Info</abbr>
:::
:::
</footer>
