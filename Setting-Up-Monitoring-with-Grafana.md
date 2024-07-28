### ## # Installation steps for Grafana and Prometheus
- Create an installation script 
```
touch monitoring.sh
```
- Paste the following content on the file
```
#!/bin/bash

wget https://github.com/prometheus/prometheus/releases/download/v2.53.1/prometheus-2.53.1.linux-amd64.tar.gz
tar xvfz prometheus-*.tar.gz
sudo mv prometheus-2.53.1.linux-amd64 /usr/local/prometheus
sudo ln -s /usr/local/prometheus/prometheus /usr/local/bin/prometheus
sudo ln -s /usr/local/prometheus/promtool /usr/local/bin/promtool
sudo mkdir /etc/prometheus
sudo cp /usr/local/prometheus/prometheus.yml /etc/prometheus/

sudo useradd --no-create-home --shell /bin/false prometheus

sudo chown -R prometheus:prometheus /usr/local/prometheus
sudo chown -R prometheus:prometheus /etc/prometheus


sudo tee /etc/systemd/system/prometheus-langlearnbe.service > /dev/null <<EOL
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \\
    --config.file /etc/prometheus/langlearn-be.yml \\
    --storage.tsdb.path /var/lib/prometheus/ \\
    --web.console.templates=/usr/local/prometheus/consoles \\
    --web.console.libraries=/usr/local/prometheus/console_libraries 


[Install]
WantedBy=multi-user.target
EOL

sudo mkdir /var/lib/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus

sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus

wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvfz node_exporter-1.8.2.linux-amd64.tar.gz
cd node_exporter-1.8.2.linux-amd64
./node_exporter
```
- Run the script
```
./monitoring.sh
```
-------------------------------------------------------------------------------------------------------------------------
