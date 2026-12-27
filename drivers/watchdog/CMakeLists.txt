# SPDX-License-Identifier: Apache-2.0

zephyr_library()
zephyr_library_include_directories(${ZEPHYR_BASE}/drivers/watchdog)
zephyr_library_sources(wdt_wdt_at32.c)
