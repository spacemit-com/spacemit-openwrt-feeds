# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2024 Spacemit LTD.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=mpp
PKG_RELEASE:=1.0
PKG_SOURCE_VERSION:=v1.0.3
PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://gitee.com/bianbu-linux/mpp.git
PKG_MIRROR_HASH:=skip

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/mpp
 	SECTION:=multimedia
 	CATEGORY:=Multimedia
	DEFAULT:=y
	TITLE:=SpacemiT Media Process Platform
endef

define Package/mpp/description
	spacemit media process platform
endef

CMAKE_OPTIONS += -DCMAKE_INSTALL_PREFIX="/usr"

define Build/InstallDev
	mkdir -p $(1)/sysroot
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/sysroot
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libspacemit_mpp.so* $(1)/sysroot
endef

define Package/mpp/install
	$(INSTALL_DIR) $(1)/usr/include/
	$(CP) $(PKG_INSTALL_DIR)/usr/include/* $(1)/usr/include/

	$(INSTALL_DIR) $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/* $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/spacemit_mpp.pc $(1)/usr/lib/pkgconfig/

	$(INSTALL_DIR) $(1)/usr/bin/
	$(CP) $(PKG_INSTALL_DIR)/usr/bin/* $(1)/usr/bin/

	$(INSTALL_DIR) $(1)/lib/firmware/
	$(CP) ./files/* $(1)/lib/firmware/
endef

$(eval $(call BuildPackage,mpp))
