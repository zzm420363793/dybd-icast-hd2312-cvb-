# ccflags-y += -DCONFIG_DVB_NET   # DISABLED 2026-09-03: kernel has CONFIG_DVB_NET unset; defining it here makes struct dvb_usb_adapter ~216 bytes larger than the kernels, so fe_adap[] offset mismatches and frontend0 never registers
ccflags-y += -I$(KDIR)/drivers/media/dvb-core
ccflags-y += -I$(KDIR)/drivers/media/usb/dvb-usb
ccflags-y += -I$(KDIR)/drivers/media/usb/dvb-usb-v2
ccflags-y += -I$(KDIR)/drivers/media/dvb-frontends

dvb-usb-icast-fe-objs += smit.o icast-fe.o
obj-m += dvb-usb-icast-fe.o

dvb-usb-icast-smit-objs += smit.o icast-smit.o
obj-m += dvb-usb-icast-smit.o
