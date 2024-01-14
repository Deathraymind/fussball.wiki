sudo usermod -aG dialout $USER
groups $USER
sudo udevadm control --reload-rules && sudo udevadm trigger
