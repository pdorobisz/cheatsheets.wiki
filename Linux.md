# Input

## Apple keyboard

```
# use function keys (F1, F2 etc.) instead of media keys:
echo 2 | sudo tee /sys/module/hid_apple/parameters/fnmode

### swap Alt and Cmd keys:
echo 1 | sudo tee  /sys/module/hid_apple/parameters/swap_opt_cmd
```

To make these changes permanent add them to `/etc/modprobe.d/hid_apple.conf`:

```
options hid_apple fnmode=2
options hid_apple swap_opt_cmd=1
```

and execute:

```
sudo update-initramfs -u -k all
```

More info: https://wiki.archlinux.org/index.php/Apple_Keyboard