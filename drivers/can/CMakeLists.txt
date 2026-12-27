# SPDX-License-Identifier: Apache-2.0

zephyr_library()
zephyr_library_include_directories(${ZEPHYR_BASE}/drivers/can)
zephyr_library_sources(can_at32_bxcan.c)
