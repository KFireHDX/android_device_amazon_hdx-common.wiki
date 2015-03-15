Welcome to the android_device_amazon_hdx-common wiki!

Build notes:
============

- remember do start
     overlay-patchs/apply.sh

- Build system seems to have issue with CFLAGS -I . that cames before -I $override
  Until real fix, to allow it to consider device_perms.h override:

      mv  system/system/core/init/device_perms.h system/system/core/init/device_perms.h.disable

TODO:
====

- apollo: fix back camera focus [DONE]
- apollo/thor: fix bluetooth [DONE]
- apollo/thor: alter PRODUCT_MODEL := Kindle Fire HDX and PRODUCT_MANUFACTURER := amazon to make Kindle App start sync [DONE]
- apollo/thor: amazon dolby

- apollo/thor lte: try to use 3.1.x ril library to try getting voice capability

- apollo/thor: cm12 convert device_prop.h to selinux (look at check_perms function in system/core/init/property_service.c)
- usb tether

- otg irq?

CM-12.0
========

ISSUE:
- qcom/omx media: some hw codecs are not working, maybe we should just disable them in media_codecs.xml if we don't have the time to fix ?

CM-11.0
========
ISSUE (SOLVED?):

 (mismatch between qseecomd and bootloader): "qseecomd"

    D/QSEECOMAPI: (  276): QSEECom_get_handle sb_length = 0x400
    D/QSEECOMAPI: (  276): App is not loaded in QSEE
    E/QSEECOMAPI: (  276): Error::Cannot open the file /firmware/image/keymaste.mdt
    E/QSEECOMAPI: (  276): Error::Loading image failed with ret = -1

qseecomd seems to be DRM related


ril/qmi library should be at the same level of bootloader

    D/CM11-RIL_VDR(  278): ril_vendor.c:217:ril_on_unsolicited_response: RIL Unsolicited Rsp:req=1002,size=0x0
    D/CM11-RIL_VDR(  278): ril_vendor.c:217:ril_on_unsolicited_response: RIL Unsolicited Rsp:req=1019,size=0x0

ISSUE: Bluetooth not working

Since it seems that on cm-12 it works, let try to comment out in external/bluetooth/bluedroid/include/bt_target.h

    //#define BTC_INCLUDED                TRUE
