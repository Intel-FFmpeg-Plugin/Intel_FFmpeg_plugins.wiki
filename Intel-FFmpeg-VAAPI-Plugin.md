  FFmpeg-VAAPI Plugin
  VAAPI support to FFmpeg

  Copyright (C) 2017 Intel Corporation


License
-------

FFmpeg-VAAPI are available under the terms of the GNU Lesser General 
Public License v2.1+


Overview
--------

FFmpeg-VAAPI consists in a collection of VAAPI based encoders, decode hwaccels, filters and 
FEI (Flexible Encoding Interface)(ToDo) for FFmpeg.

VAAPI requires suitable hardware and software support. Intel platforms use the **[iHD](https://software.intel.com/en-us/media-sdk)** driver 
developed by Intel VPG. It works on all recent Intel chips with a graphics core built-in 
to the processor. The development is strongly tied to the development of libva/UMD/VPG Driver itself. 

If you want to run FFmpeg VAAPI in iHD driver, you need to install media-sdk, then build with the "--enable-vaapi -DVPG_DIRVER"

FFmpeg VAAPI both support use the **[i965](https://github.com/01org/intel-vaapi-driver)** driver developed by Intel SSG/OTC. It works on all recent Intel chips 
with a graphics core built-in to the processor.

