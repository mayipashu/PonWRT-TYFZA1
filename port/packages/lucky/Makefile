# SPDX-License-Identifier: GPL-3.0-only
#
# Copyright (C) 2021-2025  sirpdboy  <herboy2008@gmail.com>
#
# Adapted for PonWRT-TYFZA1:
#   - the TYFZA1 target is aarch64 only, so the arm64 build is the only one
#     that ships
#   - the binary is pinned: it is vendored in files/lucky instead of being
#     fetched from a GitHub release, so every build carries the exact same
#     Lucky regardless of what upstream publishes or deletes later
#
# Pinned payload (files/lucky):
#   lucky 3.0.0 · linux arm64 · go1.26.5 · built 2026-07-09 15:35:45
#   sha256 cd1c8dc35221f787abc29795b7d49eb562734d2f401bf46a314dd9262716ed10
#
# To move to a newer Lucky: replace files/lucky, update PKG_VERSION and the
# lines above.  Do not reintroduce PKG_SOURCE here -- a silent upstream swap
# is exactly what the pin prevents.

include $(TOPDIR)/rules.mk

PKG_NAME:=lucky
PKG_VERSION:=3.0.0
PKG_RELEASE:=1

PKG_LICENSE:=GPL-3.0-only
PKG_MAINTAINER:=GDY666 <gdy666@foxmail.com>

# Prebuilt Go binary: stripping it serves no purpose and can only break it.
RSTRIP:=:

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Lucky gdy
	DEPENDS:=@aarch64
	URL:=https://github.com/gdy666/lucky
endef

define Package/$(PKG_NAME)/description
  Main functions of Lucky: ipv4/ipv6 portforward, ddns, IOT wake on lan,
  reverse proxy and more...
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/lucky
/etc/lucky/*
endef

# Nothing to compile: the vendored binary is the payload.
define Build/Compile
	true
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(CURDIR)/files/lucky $(1)/usr/bin/lucky
	$(INSTALL_BIN) $(CURDIR)/files/luckyarch.bin $(1)/usr/bin/luckyarch
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/lucky.init $(1)/etc/init.d/lucky
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/lucky.config $(1)/etc/config/lucky
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
