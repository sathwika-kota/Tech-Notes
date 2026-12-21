`Systemctl status NetworkManger
`sudo systemctl enable --now NetworkManger`

### Battery Status

```
upower -i $(upower -e |grep BAT)
```

### Wifi

```
nmcli device status
mcli device wifi list 
nmcli device wifi connect "WifiName" password "password"
nmcli device disconnect
nmcli connection delete "NETWORKNAME / UUID_HERE"
```

### Bluetoothctl

```
Systemctl status bluetoothctl
sudo systemctl enable --now bluetooth
bluetoothctl
power on
default-agent
agent on
pair MAC-ADD
connect MAC-ADD
trust MAC-ADD
exit
```
### Audio to earphones

```
Systemctl --user status pipewire
Systemctl --user enable --now pipewire-audio
sudo pacman -S bluez-utils pipewire-audio
sudo systemctl restart bluetooth
sudo pacman -S pipewire pipewire-pulse wireplumber
```

### Date&Time
`
```
date
time
```

### Brightness

```
Sudo pacman -S brightnessctl
brightnessctl
brightnessctl set 10%-
brightnessctl set 10%+
```

### Sound
```
Sudo pacman -S libpulse ( volume control tool)(CLI tool)
Sudo pacman -S pipeline pipewire-audio pipwire-pulse wireplumber pavucontrol

Systemctl --user enable --now pipeline pipewire-pulse wire plumber
Systemctl --user status pipewire

Increase volume :
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+

Decrease  volume :
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-

Mute/UnMute :
wpctl set-volume @DEFAULT_AUDIO_SINK@ toggle

Check device :
 wpctl status
 
Check volume percentage
pactl get-sink-volume @DEFAULT_SINK@
```

### Screenshot

```
Full screenshot:
grim ~/Pictures/screen.png
Selected :
 grim -g "$(slurp)" ~/Pictures/area.png
```

### unzip
```
sudo pacman -S unzip
cd path/where/the/Zipfile/is/located unzip filename.zip
#Extracting this to another folder :
unzip filename.zip -d foldername
```

### Docx & pdf

```
sudo pacman -S libreoffice-fresh -> docs
sudo pacman -S vim Thunar -> file manager
sudo pacman -S vim -> pdf manager
pacman -Q -> gives wt softwares installed in a system
clamav free and open source antivirus
```

```
echo $XDG_CURRENT_DESKTOP
```
