Для проходження тестування на тестовому стенді (Jenkins) потрібно налаштувати `slave` зі сторони майданчика.

_Рекомендовані характеристики_:

* **1.5 GB** пам'яті на кожні 2-3 паралельно запущені білди, чим більше оперативної пам'яті – тим більше сценаріїв можна запустити за раз;

* **OS** – `GNU/Linux`. Мінімальні версії дистрибутивів або новіші: Fedora 24, CentOS/RHEL 7, Debian 8, Ubuntu 16.04 (для Ubuntu бажано саме LTS – Long Term Support);

Для налаштування слейва та отримання доступу для проходження тестів виконайте наступні кроки:

* Заповніть коротку [форму](https://docs.google.com/forms/d/e/1FAIpQLSeF-jv3fDSbb1DCJ1hfLtfVYWjNT9H7dcM2xw0BI56kGyZ-HQ/viewform?c=0&w=1) на запит доступу до тестового стенду;

* Виконайте покроково наступну інструкцію:

```shell
# How to set up a Jenkins slave – slave machine configuration

# The following commands have to be run under the root user.
sudo -i

# Install Java 8 runtime, Xvfb, Firefox, Chromium, fonts and wget.
# Then install dependencies of robot_tests package.
#
# For Red Hat distros and derivatives (Fedora / CentOS / RHEL):
dnf install chromium firefox GConf2 java-1.8.0-openjdk urw-fonts wget xorg-x11-fonts-{75dpi,100dpi,cyrillic,misc} xorg-x11-server-Xvfb
dnf install python2 python2-devel git gcc libffi-devel libjpeg-devel libyaml-devel redhat-rpm-config zlib-devel
# For Debian and its derivatives (Debian / Ubuntu):
apt-get install chromium-browser firefox libgconf-2-4 openjdk-8-jre wget xfonts-{75dpi,100dpi,base,cyrillic,scalable} xvfb
apt-get install python-minimal python2.7-dev git gcc libffi-dev libjpeg-dev libyaml-dev libz-dev
# If your distribution does not have Chromium in its repositories,
# you can install Google Chrome from a third-party repository.
# Usually the package is called `google-chrome` or `google-chrome-stable`.

# -- This part is only for distros with systemd --
# For non-systemd distros, refer to the manual page init(1) (execute `man 1 init`)

# The command below will create a systemd unit file.
# You need to copy and paste the whole thing, beginning with `cat` and ending with `__EOF__` after the `WantedBy` line.
# OR
# You can simply create the file using your favourite text editor and paste everything between the two `__EOF__`s.
# This is also relevant for all other `cat`s & `__EOF__`s described below in the text.

# For Red Hat distros and derivatives, replace `/etc/default/` with `/etc/sysconfig` in the `EnvironmentFile=` line.
# For Debian and its derivatives, leave it unchanged.
cat > /etc/systemd/system/jenkins-slave.service << '__EOF__'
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

# The command below will create an environment file for the unit file provided above.
#
# For Red Hat distros and derivatives, replace `/etc/default/` with `/etc/sysconfig` in the file path.
# For Debian and its derivatives, leave it unchanged.
cat > /etc/default/jenkins-slave << '__EOF__'
SLAVE_NAME=
SLAVE_SECRET=
JENKINS_URL=https://testing.ea.openprocurement.org/
__EOF__
# Then open that file with your text editor of choice and specify the slave name and secret.

# Make sure it is readable by root only.
# Don't forget to replace `default` with `sysconfig` for Red Had distros and derivatives.
chmod 600 /etc/default/jenkins-slave

# -- End of systemd-related part --

# Download slave.jar and put it in a place where it would be readable,
# but not modifiable by an unprivileged user, e.g. /usr/local/lib
mkdir -p /usr/local/lib/jenkins-slave && chmod 755 /usr/local/lib/jenkins-slave

# Download slave.jar and set the permissions.
cd /usr/local/lib/jenkins-slave
wget https://testing.ea.openprocurement.org/jnlpJars/slave.jar
chmod 644 slave.jar

# Create a new user
useradd -r -l -m -U -s /bin/false jenkins-slave
# You can specify the non-default home directory using the `-d` option,
# (e.g., `-d /var/local/lib/jenkins-slave`), but leaving the default path
# (`/home/jenkins-slave`) is recommended for the sake of configuration simplicity.

# Go to user's home directory and add a config for zc.buildout that will enable egg caching.
# Remember to replace `/home/jenkins-slave` with something else if you have used the `-d` option in the previous step.
cd /home/jenkins-slave
mkdir -p .buildout/
cat > .buildout/default.cfg << '__EOF__'
[buildout]
eggs-directory = /home/jenkins-slave/.buildout/eggs
download-cache = /home/jenkins-slave/.buildout/download-cache
__EOF__

# Fix the permissions.
chown -R jenkins-slave: .buildout/

# Tell systemd to reload the unit files.
systemctl daemon-reload
# Enable autostart of the service (in case of reboot).
systemctl enable jenkins-slave
# Try starting it.
systemctl start jenkins-slave

# Hang on for a minute, then check whether it has successfully started.
systemctl status jenkins-slave
# That's it.

# vim: filetype=sh
```

* На етапі, де потрібно вказати `SLAVE_NAME` та `SLAVE_SECRET`, зверніться у Slack-канал вашого майданчика з проханням отримати `SLAVE_NAME` і `SLAVE_SECRET`, водночас надавши нам _публічну частину_ вашого PGP-ключа. Про те, як згенерувати та експортувати ключ, детально описано в розділі [PGP and GPG](https://github.com/openprocurement/robot_tests/wiki/PGP-and-GPG). В цьому ж розділі ви знайдете опис, як розшифрувати файл з отриманими від нас `SLAVE_NAME` і `SLAVE_SECRET`;

* Розшифруйте файл з секретним ключем та іменем, пропишіть ці дані та завершіть виконання поданої вище інструкції. Це і є останнім кроком в налаштуванні слейва.
