

## Recommended Installs
```
sudo pacman -Syyu build-essential libpcap-dev   \
                libnet1-dev libyaml-0-2 libyaml-dev pkg-config zlib1g zlib1g-dev \
                libcap-ng-dev libcap-ng0 make libmagic-dev         \
                libgeoip-dev liblua5.1-dev libhiredis-dev libevent-dev \
                python-yaml rustc cargo libpcre2-dev
```

### Commands for ptables/nftables IPS Integration

```
pacman -Syyu libnetfilter-queue-dev libnetfilter-queue1  \
                libnetfilter-log-dev libnetfilter-log1      \
                libnfnetlink-dev libnfnetlink0
```

### To Install Suricata

```
sudo add-pacman-repository ppa:oisf/suricata-stable
sudo pacman -Syyu
sudo pacman -Syyu suricata
```