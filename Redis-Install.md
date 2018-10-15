## 1. Redis >= 5.0.0
[Redis Download](https://redis.io/download)
```
tar xzf redis-5.tar.gz
cd redis
make
sudo cp redis-server redis-cli /usr/local/bin
```

## 2. Create Startup Service for Redis

sudo nano /etc/systemd/system/redis.service
```
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli shutdown
Restart=always
Type=forking

[Install]
WantedBy=multi-user.target
```

## 3. Additional Setup
```
sudo adduser --system --group --no-create-home redis
sudo mkdir /var/lib/redis
sudo chown redis:redis /var/lib/redis
sudo chmod 770 /var/lib/redis
sudo update-rc.d redis-server enable
sudo systemctl start redis
```