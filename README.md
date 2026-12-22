# fastboot_img_POP4
Una .img para tener fastboot en el Alcatel POP4 5051X (para grabar en recovery mediante EDL)

Basada en lk2nd-msm8909 :)


Comandos para grabar la imagen :

adb reboot edl
& "ruta exe python 3.12" edl.py nop --loader=Loaders\msm8909_prog_emmc_firehose.mbn
& "ruta exe python 3.12" recovery.py lk2nd-pop4.img

Descripción archivos

-Imagen funcional final (release)
lk2nd-pop4.img

-Imagen original y el loader
lk2nd-msm8909.img
msm8909_prog_emmc_firehose.mbn

-Prueba de imagen en pantalla para usar con fastboot
prueba-pantalla.img

-Script para grabar la imagen de fastboot
recovery.py
