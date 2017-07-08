# Installing StackEdit on Debian 8

## Pre-requisites

- [Git][1]
- [node.js/npm][2]
- [Gulp][3]
- [Bower][4]

---

* Start by update repo list

```bash
sudo apt-get update
```

* Install dependencies

```bash
sudo apt-get install git nodejs
```

* Update npm

```bash
sudo npm install npm -g
```

* Continue to install dependencies

```bash
sudo npm install --global gulp
sudo npm install --global bower
```

## StackEdit installation

* Install StackEdit

```bash
cd /opt
sudo git clone https://github.com/benweet/stackedit.git stackedit
cd stackedit
sudo npm install
sudo bower install --allow-root
```

## Make a daemon for StackEdit

* Choose an internal port

```bash
export PORT=80
```

* Create a systemd service file

```bash
sudo vim /usr/lib/systemd/system/stackedit.service
```

* If the folder doesn't exist create it

```bash
sudo mkdir -p /usr/lib/systemd/system
```

* Add the following code in the `stackedit.service` file

```
Description=Stackedit daemon

[Service]
ExecStart=/usr/bin/nodejs /opt/stackedit/server.js
Restart=always

[Install]
WantedBy=multi-user.target
```

* Enable the service

```bash
sudo systemctl enable stackedit.service
```

* Reload systemd daemon and start the stackedit service

```bash
sudo systemctl daemon-reload
sudo systemctl start service.service
```

* Verify the StackEdit service is running

```bash
sudo netstat -tnlup | grep 3000
tcp6       0      0 :::3000                 :::*                    LISTEN      12413/nodejs
```

## Post-configuration

If you need to modify some StackEdit default behaviour, you may need to edit `/opt/stackedit/public/res/constants.js`. For example to change the Github OAuth url (default is localhost).

  [1]: http://git-scm.com/
  [2]: http://nodejs.org/
  [3]: http://gulpjs.com/
  [4]: http://bower.io/

Source: [https://gitlab.com/noraj/stackedit-install](https://gitlab.com/noraj/stackedit-install)