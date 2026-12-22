# fastboot_img_POP4
Una .img para tener fastboot en el Alcatel POP4 (para grabar en recovery mediante EDL)

Basada en lk2nd-msm8909 :)


Comandos para grabar la imagen :

adb reboot edl
& "ruta exe python 3.12" edl.py nop --loader=Loaders\msm8909_prog_emmc_firehose.mbn
& "ruta exe python 3.12" recovery.py lk2nd-pop4.img
