ARCHS = armv7
TARGET = iphone:clang:10.3:6.0

include $(THEOS)/makefiles/common.mk

BUNDLE_NAME = HomeWidgets18Prefs
HomeWidgets18Prefs_FILES = HW18RootListController.m
HomeWidgets18Prefs_INSTALL_PATH = /Library/PreferenceBundles
HomeWidgets18Prefs_FRAMEWORKS = UIKit Foundation CoreGraphics QuartzCore
HomeWidgets18Prefs_PRIVATE_FRAMEWORKS = Preferences
HomeWidgets18Prefs_CFLAGS = -fobjc-arc -Wno-deprecated-declarations

include $(THEOS_MAKE_PATH)/bundle.mk
