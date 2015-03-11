Welcome to the android_device_amazon_hdx-common wiki!

Build notes:
============

- remember do start
     overlay-patchs/apply.sh

- Build system seems to have issue with CFLAGS -I . that cames before -I $override
  Until real fix, to allow it to consider device_perms.h override:

      mv  system/system/core/init/device_perms.h system/system/core/init/device_perms.h.disable


CM-12.0
========
ISSUE :
- audio.primary.msm8974.so: we are using "audio.primary.msm8974.so" blob to get audio output in speakers. This need the "libtinyalsa.so" blob as a dependency, but break "audio.usb.default.so". The problem (no output on speakers) is located in "audio.primary.msm8974.so", i suspect the path name to be changed to "speaker-liquid" to "speaker" in "audio.primary.msm8974.so" blob, but didn't had the time to go further.

ISSUE :
qseecom: problem loading "widevine.mdt", this break drm protected content (netflix..)

		D/CM11-WVCdm( 5690): Instantiating CDM.
		I/WVCdm   ( 5690): Level3 Library Nov 20 2013 18:09:31
		D/DrmWidevineDash( 5690): calling OEMCrypto_Initialize, g_qsee_apps_version = 7
		D/QSEECOMAPI: ( 5690): QSEECom_get_handle sb_length = 0x19000
		D/QSEECOMAPI: ( 5690): App is not loaded in QSEE
		E/QSEECOMAPI: ( 5690): Error::Cannot open the file /vendor/firmware/widevine.mdt
		E/QSEECOMAPI: ( 5690): Error::Loading image failed with ret = -1
		D/QSEECOMAPI: ( 5690): QSEECom_get_handle sb_length = 0x19000
		D/QSEECOMAPI: ( 5690): App is not loaded in QSEE
		E/QSEECOMAPI: ( 5690): Error::Cannot open the file /system/etc/firmware/widevine.mdt
		E/QSEECOMAPI: ( 5690): Error::Loading image failed with ret = -1
		D/QSEECOMAPI: ( 5690): QSEECom_get_handle sb_length = 0x19000
		D/QSEECOMAPI: ( 5690): App is not loaded in QSEE
		E/QSEECOMAPI: ( 5690): Error::Cannot open the file /firmware/image/widevine.mdt
		E/QSEECOMAPI: ( 5690): Error::Loading image failed with ret = -1
		E/DrmWidevineDash( 5690): Error: Service_Initialize: Loading widevine DASH app failed, ret = -1
		E/DrmWidevineDash( 5690): service_initialized returned failure
		D/DrmWidevineDash( 5690): OEMCrypto_Initialize exit returns 1
		W/WVCdm   ( 5690): Could not initialize L1. Falling Back to L3.
		I/WVCdm   ( 5690): CdmEngine::OpenSession
		W/WVCdm   ( 5690): DeviceFiles::RetrieveFile: /data/mediadrm/IDM1013/L3/cert.bin does not exist
		E/WVCdm   ( 5690): CdmEngine::OpenSession: bad session init: 7
		I/MediaDrm( 5653): Drm event (1,0)`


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
