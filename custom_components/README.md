# Z-Wave Dongle PoC 说明

本文档用中文描述当前方案的设计思路、相对官方 `zwave_js` 集成的差异，以及在代码层面的具体修改。按照本文档，其他开发者可以复现同样的结果。

---

## 设计与目标

- 场景：Z-Wave 加密狗通过 TCP 暴露 UART，并用 Zeroconf/mDNS 广播（`schema=zwave-uart-tcp`，`device=tcp://…`）。
- 目标：在“推荐”安装（使用核心 Z-Wave JS 插件）流程中，自动把 Zeroconf 发现的 TCP socket 写入插件配置，而不是错误地把它当作 USB 设备路径。
- 附加要求：保留 USB/ESPHome 原有逻辑，但对 TCP 特殊处理，不再向插件传入无效的 `device`。

## 与官方 `zwave_js` 的差异

1. **域名**：本集成的域名是 `zwave_dongle_poc`，不是 `zwave_js`。Manifest、config_flow、常量均统一为该域。
2. **Zeroconf 支持 TCP 加密狗**：Manifest 增加了 `_zwave-dongle._tcp.local.`，并要求 TXT `schema=zwave-uart-tcp`。
3. **TCP 发现处理**：
   - 发现后读取 TXT `device`（如 `tcp://192.168.50.74:6638`），存入 `socket_path`，设置 `_adapter_discovered`，并使用 TXT `id`/名称作为标题。
   - 不再向插件写入 `CONF_ADDON_DEVICE`（USB 路径）；仅设置 `CONF_ADDON_SOCKET` 为发现的 TCP 地址。
4. **推荐安装路径调整**：
   - `_recommended_install` 走“新网络”时，如果路径是 TCP，则 `CONF_ADDON_DEVICE=None`，`CONF_ADDON_SOCKET=<tcp 地址>`。
   - 迁移/确认步骤沿用 USB 的判重/迁移逻辑，但基于 TCP 的 socket。
5. **唯一 ID**：TCP 发现阶段临时唯一 ID 为 `tcp_dongle:<device_path>`，避免重复发现。

## 复现步骤

### 前置条件
- 需要 Supervisor（HA OS/HA Supervised），因为流程会配置核心插件 `core_zwave_js`。
- 把本组件放到 `config/custom_components/zwave_dongle_poc/`。
- 核心 Z-Wave JS 插件可用（slug `core_zwave_js`）。

### 操作步骤
1. **安装组件**：将整个 `config/custom_components/zwave_dongle_poc/` 放入 HA 配置目录，重启 HA。
2. **发布 Zeroconf**：广播 `_zwave-dongle._tcp.local.`，TXT 至少包含：
   - `schema=zwave-uart-tcp`
   - `device=tcp://192.168.50.74:6638`
   - `id=<自定义唯一 ID>`（用于界面标题）
3. **在 UI 添加集成**：选择“Z-Wave Dongle PoC”，看到 Zeroconf 发现后，走“推荐”安装：
   - 需要 Supervisor，否则会提示 `discovery_requires_supervisor`。
   - 只向插件写入 `socket`，不写 `device`。
   - “新网络”会自动清空密钥并启动插件。
4. **迁移/重复**：
   - 如果已有使用插件的条目，会先进入迁移确认。
   - 如果已有非插件条目，则提示 `addon_required`。

## 代码改动（完整片段）

### 1) 常量域名统一（`config/custom_components/zwave_dongle_poc/const.py`）
```python
"""Constants for the Z-Wave JS integration."""

from __future__ import annotations

import logging

from awesomeversion import AwesomeVersion
from zwave_js_server.const.command_class.window_covering import (
    WindowCoveringPropertyKey,
)

from homeassistant.const import APPLICATION_NAME, __version__ as HA_VERSION

LR_ADDON_VERSION = AwesomeVersion("0.5.0")
ESPHOME_ADDON_VERSION = AwesomeVersion("0.24.0")

USER_AGENT = {APPLICATION_NAME: HA_VERSION}

CONF_ADDON_DEVICE = "device"
CONF_ADDON_NETWORK_KEY = "network_key"
CONF_ADDON_S0_LEGACY_KEY = "s0_legacy_key"
CONF_ADDON_S2_ACCESS_CONTROL_KEY = "s2_access_control_key"
CONF_ADDON_S2_AUTHENTICATED_KEY = "s2_authenticated_key"
CONF_ADDON_S2_UNAUTHENTICATED_KEY = "s2_unauthenticated_key"
CONF_ADDON_LR_S2_ACCESS_CONTROL_KEY = "lr_s2_access_control_key"
CONF_ADDON_LR_S2_AUTHENTICATED_KEY = "lr_s2_authenticated_key"
CONF_ADDON_SOCKET = "socket"
CONF_INSTALLER_MODE = "installer_mode"
CONF_INTEGRATION_CREATED_ADDON = "integration_created_addon"
CONF_KEEP_OLD_DEVICES = "keep_old_devices"
CONF_NETWORK_KEY = "network_key"
CONF_S0_LEGACY_KEY = "s0_legacy_key"
CONF_S2_ACCESS_CONTROL_KEY = "s2_access_control_key"
CONF_S2_AUTHENTICATED_KEY = "s2_authenticated_key"
CONF_S2_UNAUTHENTICATED_KEY = "s2_unauthenticated_key"
CONF_LR_S2_ACCESS_CONTROL_KEY = "lr_s2_access_control_key"
CONF_LR_S2_AUTHENTICATED_KEY = "lr_s2_authenticated_key"
CONF_SOCKET_PATH = "socket_path"
CONF_USB_PATH = "usb_path"
CONF_USE_ADDON = "use_addon"
CONF_DATA_COLLECTION_OPTED_IN = "data_collection_opted_in"
DOMAIN = "zwave_dongle_poc"

# ...（其余常量与官方一致，此处略）
ADDON_SLUG = "core_zwave_js"
```

### 2) TCP Zeroconf 处理与推荐安装对齐（`config/custom_components/zwave_dongle_poc/config_flow.py` 摘要）

关键逻辑摘录：
```python
from homeassistant.config_entries import (
    SOURCE_ESPHOME,
    SOURCE_USB,
    SOURCE_ZEROCONF,
    ConfigEntryState,
    ConfigFlow,
    ConfigFlowResult,
)

class ZWaveJSConfigFlow(ConfigFlow, domain=DOMAIN):
    ...
    async def _async_handle_tcp_adapter_discovery(
        self, discovery_info: ZeroconfServiceInfo
    ) -> ConfigFlowResult:
        """Handle discovery for TCP-exposed Z-Wave dongles."""

        if not is_hassio(self.hass):
            return self.async_abort(reason="discovery_requires_supervisor")
        if any(
            flow
            for flow in self._async_in_progress()
            if flow["context"].get("source") != SOURCE_ZEROCONF
        ):
            return self.async_abort(reason="already_in_progress")
        current_config_entries = self._async_current_entries(include_ignore=False)
        self._reconfigure_config_entry = next(
            (
                entry
                for entry in current_config_entries
                if entry.data.get(CONF_USE_ADDON)
            ),
            None,
        )
        if current_config_entries and not self._reconfigure_config_entry:
            return self.async_abort(
                reason="addon_required",
                description_placeholders={
                    "zwave_js_ui_migration": ZWAVE_JS_UI_MIGRATION_INSTRUCTIONS
                },
            )

        properties = discovery_info.properties or {}
        device_path = str(properties["device"])
        title = (
            properties.get("id")
            or discovery_info.name
            or discovery_info.hostname
            or str(discovery_info.ip_address)
        )

        await self.async_set_unique_id(f"tcp_dongle:{device_path}")
        self.usb_path = None
        self.socket_path = device_path
        self.context["title_placeholders"] = {CONF_NAME: title}
        self._adapter_discovered = True

        if current_config_entries:
            return await self.async_step_confirm_usb_migration()

        return await self.async_step_installation_type()

    async def async_step_zeroconf(
        self, discovery_info: ZeroconfServiceInfo
    ) -> ConfigFlowResult:
        """Handle zeroconf discovery."""
        if (
            discovery_info.properties
            and discovery_info.properties.get("schema") == "zwave-uart-tcp"
            and discovery_info.properties.get("device")
        ):
            return await self._async_handle_tcp_adapter_discovery(discovery_info)

        # 其余保持官方逻辑（homeId 路径）
        ...

    async def async_step_network_type(
        self, user_input: dict[str, Any] | None = None
    ) -> ConfigFlowResult:
        """Ask for network type (new or existing)."""
        if self._recommended_install:
            user_input = {"network_type": NETWORK_TYPE_NEW}

        if user_input is not None:
            if user_input["network_type"] == NETWORK_TYPE_NEW:
                # 清空密钥与官方一致
                self.s0_legacy_key = ""
                self.s2_access_control_key = ""
                self.s2_authenticated_key = ""
                self.s2_unauthenticated_key = ""
                self.lr_s2_access_control_key = ""
                self.lr_s2_authenticated_key = ""

                addon_device = (
                    None
                    if self.usb_path
                    and self.usb_path.startswith("tcp://")
                    else self.usb_path
                )
                addon_config_updates = {
                    CONF_ADDON_DEVICE: addon_device,
                    CONF_ADDON_SOCKET: self.socket_path,
                    CONF_ADDON_S0_LEGACY_KEY: self.s0_legacy_key,
                    CONF_ADDON_S2_ACCESS_CONTROL_KEY: self.s2_access_control_key,
                    CONF_ADDON_S2_AUTHENTICATED_KEY: self.s2_authenticated_key,
                    CONF_ADDON_S2_UNAUTHENTICATED_KEY: self.s2_unauthenticated_key,
                    CONF_ADDON_LR_S2_ACCESS_CONTROL_KEY: self.lr_s2_access_control_key,
                    CONF_ADDON_LR_S2_AUTHENTICATED_KEY: self.lr_s2_authenticated_key,
                }

                self._addon_config_updates = addon_config_updates
                return await self.async_step_start_addon()
            ...
```

### 3) 其他同步修改

- **绝对导入规范**：`config/custom_components/zwave_dongle_poc/triggers/event.py`、`trigger_helpers.py`、`value_updated.py` 改为绝对导入（满足 Ruff TID252）。
- **域名统一**：所有文件使用 `DOMAIN = "zwave_dongle_poc"`（原先为 `zwave_js`），避免 “Invalid handler specified”。

---

有了以上代码与步骤，开发者可以在有 Supervisor 的环境下复现：通过 Zeroconf 发现 TCP 加密狗，走推荐安装流程，插件会使用广播的 TCP socket 而不会再因无效 `device` 报错。***
