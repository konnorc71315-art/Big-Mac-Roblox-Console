ARCHS = arm64
TARGET = iphone:clang:latest:15.0
INSTALL_TARGET_PROCESSES = SpringBoard
ADDITIONAL_LDFLAGS += -fuse-ld=/usr/bin/ld64.lld-18
ADDITIONAL_LDFLAGS += -Wl,-platform_version,ios,15.0.0,16.5.0
ADDITIONAL_LDFLAGS += -Wl,-arch,arm64

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = BigMacExecutor
BigMacExecutor_FILES = Tweak.xm

include $(THEOS)/makefiles/tweak.mk
