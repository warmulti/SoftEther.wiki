Welcome to the SoftEther wiki!
#realease Mr mpy
#Update & Upgrade Server : آپدیت و آپگرید سرور

sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get autoremove -y 

#Install needed Package : نصب پکیجهای مورد نیاز

apt-get -y install build-essential wget curl gcc make wget tzdata git libreadline-dev libncurses-dev libssl-dev zlib1g-dev

#Import SoftEther: ایپمورت کردن سافت اتر

wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.41-9782-beta/softether-vpnserver-v4.41-9782-beta-2022.11.17-linux-x64-64bit.tar.gz

#Extract SoftEther : اکسترکت کردن سافت اتر

tar xzf so<Press "tab" to Autofill>

#Enter to Dic & Compile the SE : ورود به فولدر و کامپایل سافت اتر

cd vpnserver && sudo make

#Change the Dic & Permission : تغییر دایرکتوری و پرمیشن ها
cd ..
sudo mv vpnserver /usr/local && cd /usr/local/vpnserver/

sudo chmod 600 *

sudo chmod 700 vpnserver vpncmd

#Enable & Start the SE Server : استارت وی پی ان سرور

sudo ./vpnserver start

sudo ./vpncmd

#Set Passwd For SE Server : ست پسورد ادمین وی پی ان

ServerPasswordSet

#Exit of managment : خروج از منیجر وی پی ان

exit

#Create a Service : ساخت سرویس وی پی ان

sudo cat >> /lib/systemd/system/vpnserver.service << EOF

[Unit]

Description=SoftEther VPN Server

After=network.target

[Service]

Type=forking

ExecStart=/usr/local/vpnserver/vpnserver start

ExecStop=/usr/local/vpnserver/vpnserver stop

[Install]

WantedBy=multi-user.target

EOF

#Enacat IPv4 & IPv6 Forwarding : فعالسازی آیپی وی 4 و 6

echo net.ipv4.ip_forward = 1 | ${SUDO} tee -a /etc/sysctl.conf

echo net.ipv6.ip_forward = 1 | ${SUDO} tee -a /etc/sysctl.conf

#Manage of Server : مدیریت سرور وی پی ان

systemctl enable vpnserver

systemctl start vpnserver

systemctl stop vpnserver

systemctl restart vpnserver

systemctl status vpnserver

#Add Ports to Fierwall : قراردادن پورت ها در فایروال

sudo ufw allow 500,4500/udp

ufw allow 443

ufw allow 1701

ufw allow 5555

ufw allow 1194


Download SoftEther: دانلود نرم افزار سافت اتر

https://www.softether.org/

