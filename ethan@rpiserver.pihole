#!/bin/bash

# System Update -- let it be known that this is a bad idea.
pacman -Syuq --noconfirm

# Add custom update stuff here:
#   - build and install stuff from AUR (use `sudo -u nobody`)
#   - reboot server if necessary
#   - check/restart services
#   - ...

# Restart if kernel was updated
runningKernel="$(uname -r)"
installedKernel="$(find /lib/modules -mindepth 1 -maxdepth 1 -type d -printf '%f\n' | sort -V | tail -n1)"

if [[ -z "$installed_kernel" ]]; then
  echo "ERROR: could not determine running kernel"
elif [[ "$runningKernel" != "$installedKernel" ]]; then
  echo "Kernel updated, rebooting..."
  shutdown -r  # after 1 minute
fi
