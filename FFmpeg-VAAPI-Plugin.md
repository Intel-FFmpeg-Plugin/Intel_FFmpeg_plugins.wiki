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

VAAPI requires suitable hardware and software support. These tables attempt to describe what
 the hardware is capable of - not everything described here is implemented in libav (yet). 

Intel platforms use the iHD driver developed by Intel VPG. It works on all recent Intel chips 
with a graphics core built-in to the processor. The development is strongly tied to the 
development of libva/UMD/VPG Driver itself. 

FFmpeg VAAPI both support use the i965 driver developed by Intel SSG/OTC. It works on all recent Intel chips 
with a graphics core built-in to the processor.

