# alpine-make-vm-image (fork)

Patched copy of [Alpine’s alpine-make-vm-image](https://github.com/alpinelinux/alpine-make-vm-image) (baseline v0.13.4).

Patches: `--allow-untrusted` in `APK_OPTS`; `wipefs -a` before root `mkfs`.

## Usage

```sh
./alpine-make-vm-image --help
```

Example:

```sh
./alpine-make-vm-image \
  --arch x86 --serial-console --image-format raw --image-size 512M \
  --repositories-file ./repositories \
  --packages "$(cat ./packages)" \
  --fs-skel-dir ./rootfs \
  --script-chroot \
  disk.img -- ./configure.sh
```

Set `ALPINE_MAKE_VM_IMAGE` to this script’s path when another repo invokes it.
