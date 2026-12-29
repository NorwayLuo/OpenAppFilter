include $(TOPDIR)/rules.mk

LUCI_TITLE:=LuCI app for OAF
LUCI_PKGARCH:=all
LUCI_DEPENDS:=+appfilter +kmod-oaf +luci-compat +luci-lib-jsonc

PKG_NAME:=luci-app-oaf
PKG_VERSION:=7.0
PKG_RELEASE:=3
# 外部包不在 luci feed 的 git 仓库内，luci.mk 默认会把翻译包版本算成 0.x；显式指定一个高于设备已装 26.301.32790~ffd314a 的版本，保证 apk 可正常升级
PKG_PO_VERSION:=26.363.00000~oaf703

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
