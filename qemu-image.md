# Running in qemu virtual machine

Clone the repository and download and unzip the precompiled dependencies binaries into the root folder
[lin8x_deps.zip](https://github.com/user-attachments/files/19790391/lin8x_deps.zip)

The binaries are statically linked compilations of:

1. [lacc](https://github.com/larmel/lacc)
2. [mold](https://github.com/rui314/mold)
3. [musl](https://www.musl-libc.org/)
4. [micro python Unix port](https://micropython.org/)

Run the create_image.sh script to create a drive image.

Either compile the Linux kernel you want, making sure that the framebuffer and input devices are built into the kernel, and not as loadable modules,
or download the following precompiled kernel and unzip it.
[bzImage.zip](https://github.com/user-attachments/files/19790501/bzImage.zip)

Then run the following command to start the virtual machine:
`sudo qemu-system-x86_64 -kernel bzImage -drive file=rootfs.img,format=raw,if=virtio -append "root=/dev/vda rw init=/init quiet video=640x480-8" -device cirrus-vga`