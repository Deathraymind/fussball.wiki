

```bash
# Add the user to the 'dialout' group to grant COM port access
sudo usermod -aG dialout $USER

# Check the user's group memberships to verify 'dialout' group addition
groups $USER

# Reload the udev rules and trigger a udevadm run for immediate effect
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Explanation:
- `sudo usermod -aG dialout $USER`: This command adds the current user to the 'dialout' group, which typically has permissions to access COM ports.
- `groups $USER`: This command displays the groups that the current user belongs to, allowing you to verify that the 'dialout' group has been added.
- `sudo udevadm control --reload-rules`: This command reloads the udev rules, which are responsible for managing device permissions in Linux.
- `sudo udevadm trigger`: This command triggers a udev rule run to apply the new group membership immediately.

After running these commands, the user should have the necessary permissions to upload code to COM ports in the Arduino IDE without any issues on a Linux system.