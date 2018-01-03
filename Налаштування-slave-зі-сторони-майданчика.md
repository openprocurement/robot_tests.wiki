Для проходження тестування на тестовому стенді (Jenkins) потрібно налаштувати `slave` зі сторони майданчика. 

_Рекомендовані характеристики_: 

* **1 GB** пам'яті на кожні 1-3 паралельно запущені білди; 

* **OS** – `GNU/Linux`. Із дистрибутивів ми рекомендуємо `Fedora 24`, `CentOS/RHEL 7`, `Debian 8`, `Ubuntu 16.04` (для `Ubuntu` бажано саме `LTS – Long Term Support`). Можна брати ці версії або новіші, так як зі старішими можуть виникати проблеми.

Для налаштування слейва та отримання доступу для проходження тестів виконайте наступні кроки:
 
* Заповніть коротку форму з IP адресами --- https://goo.gl/forms/1nbJSmGZv5YGBoxU2. (IP адреси для налаштування слейву для  ProZorro.Sale https://docs.google.com/forms/d/e/1FAIpQLSeF-jv3fDSbb1DCJ1hfLtfVYWjNT9H7dcM2xw0BI56kGyZ-HQ/viewform?c=0&w=1)

* Покроково слідуйте поданій нижче інструкції



```
# vim: filetype=sh
# The following commands have to be run under the root user
sudo -i

# install java, git, wget, Xvfb and fonts
# For RPM-based distros (Fedora / CentOS / RHEL / openSUSE):
dnf install chromium firefox GConf2 java-1.8.0-openjdk urw-fonts wget xorg-x11-fonts-{75dpi,100dpi,cyrillic,misc} Xvfb
dnf install python2 python2-devel git gcc libyaml-devel libjpeg-devel redhat-rpm-config zlib-devel
# For Deb-based distros (Debian / Ubuntu):
apt-get install chromium-browser firefox libgconf-2-4 openjdk-8-jre wget xfonts-{75dpi,100dpi,base,cyrillic,scalable} Xvfb
apt-get install python-minimal python2.7-dev git gcc libyaml-dev libjpeg-dev libz-dev

# -- This part is for systemd-enabled distros only --
# The command below will create a systemd unit file (you need to copy and paste the whole thing, beginning with `cat` and ending with `__EOF__` 27 lines below
cat > /etc/systemd/system/jenkins-slave.service << __EOF__
[Unit]
Description=Jenkins slave for testing.openprocurement.org
Documentation=https://testing.ea.openprocurement.org/computer/
Wants=network-online.target

[Service]
Type=simple

StandardOutput=journal
StandardError=journal
PrivateTmp=true

Restart=always
RestartSec=1min
KillSignal=SIGINT
SuccessExitStatus=130

User=jenkins-slave
Group=jenkins-slave

WorkingDirectory=/home/jenkins-slave/
EnvironmentFile=/etc/default/jenkins-slave
ExecStart=/usr/bin/java -jar /usr/local/lib/jenkins-slave/slave.jar -jnlpUrl ${JENKINS_URL}/computer/${SLAVE_NAME}/slave-agent.jnlp -secret ${SLAVE_SECRET}

[Install]
WantedBy=multi-user.target
__EOF__

# Another file that should be created
# For RPM-based distros, replace `/etc/default/` with `/etc/sysconfig` above and below
# For Deb-based distros, `/etc/default` is okay
cat > /etc/default/jenkins-slave << __EOF__
SLAVE_NAME=
SLAVE_SECRET=
JENKINS_URL=https://testing.ea.openprocurement.org/
__EOF__

# Then edit the last file and specify slave name and slave secret
# Replace `vim` with your favourite text editor
vim /etc/default/jenkins-slave

# Make it readable by root only
chmod 600 /etc/default/jenkins-slave
# -- End of systemd part --

# Then, download slave.jar and put it in a place where it can be readable, but not modifiable by unprivileged user, e.g. /usr/local/lib
mkdir -p /usr/local/lib/jenkins-slave && chmod 755 /usr/local/lib/jenkins-slave

# Download slave.jar
cd /usr/local/lib/jenkins-slave
wget https://testing.ea.openprocurement.org/jnlpJars/slave.jar

# Create a new user
useradd -r -l -m -U -s /bin/false jenkins-slave
# Optionally, specify the nondefault home directory (e.g., /var/local/lib/jenkins-slave) using the following option
# `-d /var/local/lib/jenkins-slave/`

# Go to user's home directory and add a config for zc.buildout that will enable caching
# Remember to replace /home/jenkins-slave with something else if you used `-d` option in the previous step
cd /home/jenkins-slave
mkdir -p .buildout/
cat > .buildout/default.cfg << __EOF__
[buildout]
eggs-directory = /home/jenkins-slave/.buildout/eggs
download-cache = /home/jenkins-slave/.buildout/download-cache
__EOF__

# Fix permissions
chown -R jenkins-slave: .buildout/

# Basically, that's it. Now, tell systemd to reload unit files, enable autostart of the service and try to start it
systemctl daemon-reload
systemctl enable jenkins-slave
systemctl start jenkins-slave
```



* На етапі, де потрібно ваказати `SLAVE_NAME` та `SLAVE_SECRET`, зверніться у Slack канал вашого майдначика з проханням отримати SLAVE_NAME і SLAVE_SECRET, водночас надавши нам `публічну частину вашого GPG ключа`. Про те, як згенерувати та експортувати ключ, детально описано в розділі [PGP and GPG](https://github.com/openprocurement/robot_tests/wiki/PGP-and-GPG). В цьому ж розділі ви знайдете опис, як розшифрувати файл з отриманими від нас SLAVE_NAME і SLAVE_SECRET. 

* Розшифруйте файл з секретним ключем та іменем, пропишіть ці дані та завершіть виконання поданої вище інструкції. Це і є останнім кроком в налаштуванні слейва.





 



