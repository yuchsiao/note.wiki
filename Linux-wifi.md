```sh
sudo nmcli radio wifi on
sudo nmcli device wifi connect "<SSID>" password "<PASSWORD>"
```

## Set up service

```sh
sudo vi /etc/systemd/system/wifi-enable.service
```

```ini
[Unit]
Description=Enable WiFi Radio on Boot
After=NetworkManager.service
Wants=NetworkManager.service

[Service]
Type=oneshot
ExecStart=/usr/bin/nmcli radio wifi on
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```sh
# Reload systemd
sudo systemctl daemon-reload

# Enable the service
sudo systemctl enable wifi-enable.service

# Test it
sudo systemctl start wifi-enable.service
sudo systemctl status wifi-enable.service
```