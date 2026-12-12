include $(TOPDIR)/rules.mk

PKG_NAME:=rtl-ais
PKG_VERSION:=2026.08.05
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/dgiardini/rtl-ais.git
PKG_SOURCE_VERSION:=d84764bd20d93de68d3275e4914f897adfb353cc
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=LICENCE
PKG_MAINTAINER:=DEVGRULABS

include $(INCLUDE_DIR)/package.mk

define Package/rtl-ais
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=AIS decoder for RTL-SDR
  URL:=https://github.com/dgiardini/rtl-ais
  DEPENDS:=+librtlsdr +libusb-1.0 +libpthread
endef

define Package/rtl-ais/description
  Decode AIS from an RTL-SDR dongle and emit AIVDM sentences.
  The init script is installed but not enabled. The daemon SDR
  arbiter starts rtl_ais on demand and sends NMEA to 127.0.0.1:10110,
  which is where aiscot listens when that service is enabled.
endef

# The upstream Makefile shells out to host pkg-config. Compile with the
# OpenWrt toolchain and the staged librtlsdr instead.
define Build/Compile
	$(TARGET_CC) $(TARGET_CFLAGS) -Wall -O2 \
		-I$(PKG_BUILD_DIR)/aisdecoder \
		-I$(PKG_BUILD_DIR)/aisdecoder/lib \
		-I$(PKG_BUILD_DIR)/tcp_listener \
		-o $(PKG_BUILD_DIR)/rtl_ais \
		$(PKG_BUILD_DIR)/main.c \
		$(PKG_BUILD_DIR)/rtl_ais.c \
		$(PKG_BUILD_DIR)/convenience.c \
		$(PKG_BUILD_DIR)/aisdecoder/aisdecoder.c \
		$(PKG_BUILD_DIR)/aisdecoder/sounddecoder.c \
		$(PKG_BUILD_DIR)/aisdecoder/lib/receiver.c \
		$(PKG_BUILD_DIR)/aisdecoder/lib/protodec.c \
		$(PKG_BUILD_DIR)/aisdecoder/lib/hmalloc.c \
		$(PKG_BUILD_DIR)/aisdecoder/lib/filter.c \
		$(PKG_BUILD_DIR)/tcp_listener/tcp_listener.c \
		$(TARGET_LDFLAGS) -lrtlsdr -lusb-1.0 -lpthread -lm
endef

define Package/rtl-ais/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/rtl_ais $(1)/usr/bin/rtl_ais
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/rtl-ais.init $(1)/etc/init.d/rtl-ais
endef

$(eval $(call BuildPackage,rtl-ais))
