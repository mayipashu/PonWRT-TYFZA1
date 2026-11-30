# TYFZA1 FTTR OLT — prebuilt vendor payload
#
# fengUi/PonWRT-TYFZA1-FTTR ships this component as a standalone .ipk that has
# to be copied to /tmp and installed by hand after flashing.  Doing it that way
# costs a manual step on every unit and nothing guarantees the package version
# matches the kernel in the image.  Vendoring the payload into the build makes
# the component part of the rootfs: no post-flash step, and the .ko is always
# the one built against this kernel (6.18.55, vermagic
# "6.18.55 SMP mod_unload aarch64").
#
# The binaries are prebuilt because the upstream daemon is a Rust project
# (openwrt-fttr) whose toolchain is not part of the OpenWrt build.  They are
# musl aarch64 and only need libc + libgcc_s, both already in the image.
#
# Upstream: https://github.com/fengUi/PonWRT-TYFZA1-FTTR
# Payload origin: prebuilt/tyfza1-fttr-olt_2026.11.29-5_aarch64_cortex-a53.ipk

include $(TOPDIR)/rules.mk

PKG_NAME:=tyfza1-fttr-olt
PKG_VERSION:=2026.11.29
PKG_RELEASE:=5
PKG_LICENSE:=GPL-2.0-only
PKG_MAINTAINER:=fengUi

# Prebuilt payload: the daemon ships stripped and tyfza1-fttr-ni.ko is an
# out-of-tree module.  Letting the build restrip them can only corrupt them.
RSTRIP:=:

include $(INCLUDE_DIR)/package.mk

define Package/tyfza1-fttr-olt
  SECTION:=net
  CATEGORY:=Network
  TITLE:=TYFZA1 2.5G GPON FTTR master OLT (prebuilt)
  URL:=https://github.com/fengUi/PonWRT-TYFZA1-FTTR
  DEPENDS:=@aarch64 +libgcc +rpcd +luci-base
endef

define Package/tyfza1-fttr-olt/description
  Turns the TYFZA1 into an FTTR 2.5G GPON master OLT: brings up the Cane FPGA
  and the RTL9617C Port 6 SerDes/XGE6 data path, drives 16 ONU slots with OMCI
  (ME 130) auto-provisioning, runs the native Rust fttrd controller and adds a
  Chinese LuCI front end (status, topology, sync, HL202, NPU, calibration).

  Vendored prebuilt payload from fengUi/PonWRT-TYFZA1-FTTR, installed into the
  image so no manual opkg step is required.  The service is enabled at boot;
  run "/etc/init.d/fttr-olt disable" if the board has no FTTR FPGA fitted.
endef

define Package/tyfza1-fttr-olt/conffiles
/etc/config/fttr
endef

define Build/Compile
	true
endef

define Package/tyfza1-fttr-olt/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/usr/lib/fttr $(1)/etc/init.d \
		$(1)/etc/config $(1)/etc/rc.d $(1)/usr/share/luci/menu.d \
		$(1)/usr/share/rpcd/acl.d $(1)/usr/lib/lua/luci/i18n \
		$(1)/www/luci-static/resources/view/fttr

	$(INSTALL_BIN) ./files/usr/sbin/fttrd $(1)/usr/sbin/
	$(INSTALL_BIN) ./files/usr/sbin/fttrctl $(1)/usr/sbin/
	$(INSTALL_BIN) ./files/usr/lib/fttr/fpga_tool $(1)/usr/lib/fttr/
	$(INSTALL_BIN) ./files/usr/lib/fttr/fttr_link_repair $(1)/usr/lib/fttr/
	$(INSTALL_BIN) ./files/usr/lib/fttr/fttr_discovery_probe $(1)/usr/lib/fttr/
	$(INSTALL_BIN) ./files/usr/lib/fttr/fttr_transaction_probe $(1)/usr/lib/fttr/
	$(INSTALL_DATA) ./files/usr/lib/fttr/tyfza1-fttr-ni.ko $(1)/usr/lib/fttr/

	$(INSTALL_BIN) ./files/etc/init.d/fttr-olt $(1)/etc/init.d/fttr-olt
	$(INSTALL_CONF) ./files/etc/config/fttr $(1)/etc/config/fttr

	$(INSTALL_DATA) ./files/usr/share/luci/menu.d/luci-app-fttr.json \
		$(1)/usr/share/luci/menu.d/
	$(INSTALL_DATA) ./files/usr/share/rpcd/acl.d/luci-app-fttr.json \
		$(1)/usr/share/rpcd/acl.d/
	$(INSTALL_DATA) ./files/usr/lib/lua/luci/i18n/fttr.zh-cn.lmo \
		$(1)/usr/lib/lua/luci/i18n/

	$(INSTALL_DATA) ./files/www/luci-static/resources/view/fttr/*.js \
		$(1)/www/luci-static/resources/view/fttr/

	# Enabled at boot like upstream's documented opkg install flow.
	$(LN) ../init.d/fttr-olt $(1)/etc/rc.d/S95fttr-olt
endef

$(eval $(call BuildPackage,tyfza1-fttr-olt))
