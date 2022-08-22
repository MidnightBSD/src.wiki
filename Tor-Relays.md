[MidnightBSD Documentation](https://midnightbsd.atlassian.net/wiki/spaces/MD/overview?homepageId=491522)
[Networking](https://midnightbsd.atlassian.net/wiki/spaces/MD/pages/491632/Networking)





Share

Tor Relays on MidnightBSD

Created by [Lucas Holt](https://midnightbsd.atlassian.net/wiki/people/557058:6eec66a3-cd40-4d6d-94e6-bc6e70b38ddc?ref=confluence&src=profilecard)
Jun 05, 20201 min read
Based on documentation from the Tor BSD Diversity Project https://torbsd.github.io/fbsd-relays.html

Install 
Install from packages
mport install tor

Install from mports
cd /usr/mports/security/tor && make install clean

Post install steps
create log directories

% cp /usr/local/etc/tor/torrc.sample /usr/local/etc/tor/torrc



Setup log directories

% touch /var/log/tor && chown _tor:_tor /var/log/tor && chmod 600 /var/log/tor



Enable service

% echo “tor_enable=YES” >>/etc/rc.conf



Enable random ip

% sysctl net.inet.ip.random_id=1

% echo “net.inet.ip.random_id=1” >>/etc/sysctl.conf



Start Tor

service tor start