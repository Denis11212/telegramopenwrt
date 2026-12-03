include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-telegramopenwrt
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_LICENSE:=Apache-2.0
PKG_MAINTAINER:=Denis11212

LUCI_TITLE:=LuCI support for Telegram Scripts for OpenWrt
LUCI_DEPENDS:=+telegram-openwrt
LUCI_PKGARCH:=all

include $(TOPDIR)/feeds/luci/luci.mk

# НЕ УДАЛЯТЬ эту строку! Сканер каталога package/ находит пакеты по тексту "call BuildPackage" в Makefile. luci.mk вызывает BuildPackage сам, поэтому строка закомментирована, но текст обязан присутствовать — иначе пакет не попадёт в tmp/.packageinfo и таргет package/luci-app-telegramopenwrt/compile не создастся.
# $(eval $(call BuildPackage,luci-app-telegramopenwrt))
