# Stream grab service

Необходимые пакеты
- ffmpeg
- apache2
- php
- php-twig
- php-intl


## 1. Edit main parameters
```bash
cp service/global.conf.src service/global.conf
nano service/global.conf
```

## 2.Camera config
```bash
cp service/camera.conf.src service/camera1.conf
nano service/camera1.conf
```

## 3. Prepare web service

```bash
# Создать файл конфигурации UI
cp www/config.json.src www/config.json
# Настроить доступность камер в UI
nano www/config.json

# Создать ссылку для UI на папку данных сервиса
ln -s `cat service/global.conf | grep 'HEAP_DIR' | cut -d'"' -f2` www/data

# Настроить apache2
sudo ln -s $(pwd)/www /var/www/streamgrab
sudo cp os/etc/apache2/streamgrab.conf.src /etc/apache2/conf-available/streamgrab.conf
sudo nano /etc/apache2/conf-available/streamgrab.conf
sudo a2enconf streamgrab
sudo systemctl reload apache2
```

## 4. Prepare service

```bash
# Cоздать и настроить файл конфигурации сервиса
cp os/etc/default/streamgrab.src /etc/default/streamgrab
nano /etc/default/streamgrab

# Создать и настроить unit-файл сервиса
sudo cp os/etc/systemd/streamgrab@.service.src /etc/systemd/system/streamgrab@.service
sudo nano /etc/systemd/system/streamgrab@.service
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
```

## 5.Usage
```bash
sudo systemctl enable streamgrab@camera1
sudo systemctl start streamgrab@camera1
sudo systemctl status streamgrab@camera1
sudo journalctl -u streamgrab@camera1 -f
```
