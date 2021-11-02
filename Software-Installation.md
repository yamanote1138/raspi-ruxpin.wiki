## update apt package lists
```sh
sudo apt-get update
```

## Setup git
```sh
sudo apt-get install git
```

## setup ssh key in github (optional)
```sh
ssh-keygen -t ed25519 -C "your_email@example.com"
```
```sh
cat ~/.ssh/id_ed25519.pub
```
- copy entire output of previous command
- navigate to [https://github.com/settings/keys](https://github.com/settings/keys)
- select `New SSH key`
- follow instructions from there...

## Clone repo
```sh
git clone git@github.com:yamanote1138/raspi-ruxpin.git
cd raspi-ruxpin
```

## Install System Dependencies
```sh
sudo apt-get install espeak
sudo apt-get install python3-alsaaudio
sudo apt-get install python3-pip
```

## Install Python Modules
```sh
sudo pip3 install aiohttp
sudo pip3 install python-socketio
sudo pip3 install jinja2
sudo pip3 install aiohttp-jinja2
```