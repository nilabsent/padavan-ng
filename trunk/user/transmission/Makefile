SRC_NAME=transmission-3.0X

COMMON_FLAGS := -ffunction-sections -fdata-sections -fvisibility=hidden -D_LARGEFILE64_SOURCE -D_LFS64_LARGEFILE
CFLAGS   += $(COMMON_FLAGS)
CXXFLAGS += $(COMMON_FLAGS) -fvisibility-inlines-hidden
LDFLAGS  += -Wl,--gc-sections

all: config_test
	$(MAKE) -j$(HOST_NCPU) -C $(SRC_NAME)/build
	$(MAKE) -C $(SRC_NAME)/build install DESTDIR=$(STAGEDIR)

config_test:
	( if [ -f ./config_done ]; then \
		echo "the same configuration"; \
	else \
		make configure && touch config_done; \
	fi )

configure:
	( mkdir -p $(SRC_NAME)/build && cd $(SRC_NAME)/build; \
	cmake   -DCMAKE_INSTALL_PREFIX=/usr \
		-DUSE_SYSTEM_MINIUPNPC=OFF \
		-DUSE_SYSTEM_NATPMP=OFF \
		-DUSE_SYSTEM_UTP=OFF \
		-DWITH_SYSTEMD=OFF \
		-DENABLE_LIGHTWEIGHT=ON \
		-DENABLE_TESTS=OFF \
		-DENABLE_NLS=OFF \
		-DENABLE_GTK=OFF \
		-DENABLE_QT=OFF \
		-DENABLE_MAC=OFF \
		-DENABLE_CLI=OFF \
		-DENABLE_UTILS=OFF \
		-DINSTALL_DOC=OFF \
		-DWITH_CRYPTO=openssl \
		-DCMAKE_BUILD_TYPE=Release \
		-DCMAKE_TOOLCHAIN_FILE=$(ROOTDIR)/include/cross-mipsel-linux.cmake .. \
	)

clean:
	if [ -d $(SRC_NAME)/build ]; then \
		rm -rf $(SRC_NAME)/build; \
	fi; \
	rm -f config_done

romfs:
ifeq ($(CONFIG_FIRMWARE_INCLUDE_TRANSMISSION_WEB_CONTROL),y)
	$(ROMFSINST) -d transmission-control/web /usr/share/transmission/web
else
	$(ROMFSINST) -d $(STAGEDIR)/usr/share/transmission /usr/share/transmission
	rm -f $(INSTALLDIR)/usr/share/transmission/web/LICENSE
endif
	$(ROMFSINST) $(STAGEDIR)/bin/transmission-daemon /usr/bin/transmission-daemon
	$(ROMFSINST) -p +x /usr/bin/transmission.sh
