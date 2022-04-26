In case of : X Error of failed request:  BadDrawable (invalid Pixmap or Window parameter),
you will need those two environment variables :

* VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.json (the filename may be slightly different)
* QT_X11_NO_MITSHM=1