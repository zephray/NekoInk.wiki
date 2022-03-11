The i.MX EPDC exposes as an fbdev device with custom ioctl to control the screen operation.

User could refers to the example provided by NXP: https://github.com/boundarydevices/imx-linux-test/blob/5.7/test/mxc_fb_test/mxc_epdc_v2_fb_test.c

Or this repo also host an image viewer example: https://github.com/zephray/NekoInk/tree/master/utils/imgview. Specifically, looking into disp_init and disp_present function.

There are also other open source applications that supports i.MX EPDC, such as KOReader. Note that they probably don't have proper color support for color DES or Eink Kaleido screens.
