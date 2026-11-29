export AUTOCONF_H=$(O)/include/generated/autoconf.h

extra_symbols := $(if $(O),$(abspath $(O)/../mt6835-modules/vendor/mediatek/connectivity/common/Module.symvers),$(abspath $(dir $(abspath $(lastword $(MAKEFILE_LIST))))/../../common/Module.symvers))

all: PRIVATE_SYSMBOLS := $(extra_symbols)
all:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(PRIVATE_SYSMBOLS)"

modules_install:
	$(MAKE) M=$(M) -C $(KERNEL_SRC) modules_install

clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) clean
