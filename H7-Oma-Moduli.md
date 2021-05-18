### **Oman modulin tarkoitus**

Modulini tarkoitus on konfiguroida automaattisesti WireGuard VPN-serveri yhdelle tai useammalle Salt minionille.

Wireguard ei ollut minulle ennen tehtävän aloittamista mitenkään tuttu. Tehtävää voisi hyvin jatka Wireguard clienttien automaattisella konfiguroimisella Saltilla serverille.

Käytin apuna [SaltStackin omia ohjeistuksia](https://docs.saltproject.io/en/latest/) sekä serverin konfiguroimisessa [ServerSideUp:in artikkelia.](https://serversideup.net/how-to-set-up-wireguard-vpn-server-on-ubuntu-20-04/) Tekstin kopioimiseksi komennolla samalle riville käytin avuksi [Stack Overflown keskustelua asiasta](https://stackoverflow.com/questions/7746005/merging-two-files-with-cat-without-new-line).

### **Tehdyn tiedoston erittelyä**

Tarkemmat tiedot vaiheista löytyvät itse SLS-tiedostosta kommentteina.

## **Tyhjälle minionille asennetun modulitilan tulokset**

lankapeer1:
----------
          ID: apt update
    Function: cmd.run
      Result: True
     Comment: Command "apt update" run
     Started: 17:57:19.108986
    Duration: 2517.652 ms
     Changes:   
              ----------
              pid:
                  36230
              retcode:
                  0
              stderr:
                  
                  WARNING: apt does not have a stable CLI interface. Use with caution in scripts.
              stdout:
                  Hit:1 https://repo.saltproject.io/py3/ubuntu/20.04/amd64/latest focal InRelease
                  Get:2 http://mirrors.digitalocean.com/ubuntu focal InRelease [265 kB]
                  Hit:3 http://security.ubuntu.com/ubuntu focal-security InRelease
                  Hit:4 http://mirrors.digitalocean.com/ubuntu focal-updates InRelease
                  Hit:5 http://mirrors.digitalocean.com/ubuntu focal-backports InRelease
                  Fetched 265 kB in 1s (377 kB/s)
                  Reading package lists...
                  Building dependency tree...
                  Reading state information...
                  146 packages can be upgraded. Run 'apt list --upgradable' to see them.
----------
          ID: apt install -y  wireguard
    Function: cmd.run
      Result: True
     Comment: Command "apt install -y  wireguard" run
     Started: 17:57:21.627073
    Duration: 9144.737 ms
     Changes:   
              ----------
              pid:
                  36523
              retcode:
                  0
              stderr:
                  
                  WARNING: apt does not have a stable CLI interface. Use with caution in scripts.
                  
                  debconf: unable to initialize frontend: Dialog
                  debconf: (TERM is not set, so the dialog frontend is not usable.)
                  debconf: falling back to frontend: Readline
                  debconf: unable to initialize frontend: Readline
                  debconf: (This frontend requires a controlling tty.)
                  debconf: falling back to frontend: Teletype
                  dpkg-preconfigure: unable to re-open stdin:
              stdout:
                  Reading package lists...
                  Building dependency tree...
                  Reading state information...
                  The following additional packages will be installed:
                    wireguard-tools
                  Suggested packages:
                    openresolv | resolvconf
                  The following NEW packages will be installed:
                    wireguard wireguard-tools
                  0 upgraded, 2 newly installed, 0 to remove and 146 not upgraded.
                  Need to get 86.6 kB of archives.
                  After this operation, 344 kB of additional disk space will be used.
                  Get:1 http://mirrors.digitalocean.com/ubuntu focal-updates/universe amd64 wireguard-tools amd64 1.0.20200513-1~20.04.2 [83.3 kB]
                  Get:2 http://mirrors.digitalocean.com/ubuntu focal-updates/universe amd64 wireguard all 1.0.20200513-1~20.04.2 [3264 B]
                  Fetched 86.6 kB in 0s (535 kB/s)
                  Selecting previously unselected package wireguard-tools.
                  (Reading database ... 
                  (Reading database ... 5%
                  (Reading database ... 10%
                  (Reading database ... 15%
                  (Reading database ... 20%
                  (Reading database ... 25%
                  (Reading database ... 30%
                  (Reading database ... 35%
                  (Reading database ... 40%
                  (Reading database ... 45%
                  (Reading database ... 50%
                  (Reading database ... 55%
                  (Reading database ... 60%
                  (Reading database ... 65%
                  (Reading database ... 70%
                  (Reading database ... 75%
                  (Reading database ... 80%
                  (Reading database ... 85%
                  (Reading database ... 90%
                  (Reading database ... 95%
                  (Reading database ... 100%
                  (Reading database ... 66059 files and directories currently installed.)
                  Preparing to unpack .../wireguard-tools_1.0.20200513-1~20.04.2_amd64.deb ...
                  Unpacking wireguard-tools (1.0.20200513-1~20.04.2) ...
                  Selecting previously unselected package wireguard.
                  Preparing to unpack .../wireguard_1.0.20200513-1~20.04.2_all.deb ...
                  Unpacking wireguard (1.0.20200513-1~20.04.2) ...
                  Setting up wireguard-tools (1.0.20200513-1~20.04.2) ...
                  wg-quick.target is a disabled or a static unit, not starting it.
                  Setting up wireguard (1.0.20200513-1~20.04.2) ...
                  Processing triggers for man-db (2.9.1-1) ...
----------
          ID: /etc/wireguard/
    Function: file.directory
      Result: True
     Comment: The directory /etc/wireguard is in the correct state
     Started: 17:57:30.777086
    Duration: 13.292 ms
     Changes:   
----------
          ID: /etc/wireguard/keys
    Function: file.directory
      Result: True
     Comment: 
     Started: 17:57:30.790589
    Duration: 1.642 ms
     Changes:   
              ----------
              /etc/wireguard/keys:
                  ----------
                  directory:
                      new
----------
          ID: wg genkey | tee /etc/wireguard/keys/server.key | wg pubkey | tee /etc/wireguard/keys/server.key.pub
    Function: cmd.run
      Result: True
     Comment: Command "wg genkey | tee /etc/wireguard/keys/server.key | wg pubkey | tee /etc/wireguard/keys/server.key.pub" run
     Started: 17:57:30.792418
    Duration: 10.778 ms
     Changes:   
              ----------
              pid:
                  36766
              retcode:
                  0
              stderr:
              stdout:
                  [avain poistettu]
----------
          ID: /etc/wireguard/wg.txt
    Function: file.managed
      Result: True
     Comment: File /etc/wireguard/wg.txt updated
     Started: 17:57:30.803609
    Duration: 41.476 ms
     Changes:   
              ----------
              diff:
                  New file
----------
          ID: head -c -1 -q /etc/wireguard/wg.txt /etc/wireguard/keys/server.key > /etc/wireguard/wg0.conf
    Function: cmd.run
      Result: True
     Comment: Command "head -c -1 -q /etc/wireguard/wg.txt /etc/wireguard/keys/server.key > /etc/wireguard/wg0.conf" run
     Started: 17:57:30.845312
    Duration: 9.241 ms
     Changes:   
              ----------
              pid:
                  36778
              retcode:
                  0
              stderr:
              stdout:
----------
          ID: systemctl enable wg-quick@wg0
    Function: cmd.run
      Result: True
     Comment: Command "systemctl enable wg-quick@wg0" run
     Started: 17:57:30.854969
    Duration: 414.558 ms
     Changes:   
              ----------
              pid:
                  36780
              retcode:
                  0
              stderr:
                  Created symlink /etc/systemd/system/multi-user.target.wants/wg-quick@wg0.service -> /lib/systemd/system/wg-quick@.service.
              stdout:
----------
          ID: wg-quick up wg0
    Function: cmd.run
      Result: True
     Comment: Command "wg-quick up wg0" run
     Started: 17:57:31.270041
    Duration: 183.383 ms
     Changes:   
              ----------
              pid:
                  36810
              retcode:
                  0
              stderr:
                  [#] ip link add wg0 type wireguard
                  [#] wg setconf wg0 /dev/fd/63
                  [#] ip -4 address add 10.0.0.2/24 dev wg0
                  [#] ip link set mtu 1420 up dev wg0
                  [#] iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
              stdout:
----------
          ID: wg show wg0
    Function: cmd.run
      Result: True
     Comment: Command "wg show wg0" run
     Started: 17:57:31.453900
    Duration: 8.883 ms
     Changes:   
              ----------
              pid:
                  36852
              retcode:
                  0
              stderr:
              stdout:
                  interface: wg0
                    public key: JQtG07LipcQpCb2yigY5yaYIBcw0qTz3K9KtpITr+3E=
                    private key: (hidden)
                    listening port: 51820
----------
          ID: /etc/sysctl.conf
    Function: file.managed
      Result: True
     Comment: File /etc/sysctl.conf updated
     Started: 17:57:31.463210
    Duration: 35.704 ms
     Changes:   
              ----------
              diff:
                  --- 
                  +++ 
                  @@ -25,7 +25,7 @@
                   #net.ipv4.tcp_syncookies=1
                   
                   # Uncomment the next line to enable packet forwarding for IPv4
                  -#net.ipv4.ip_forward=1
                  +net.ipv4.ip_forward=1
                   
                   # Uncomment the next line to enable packet forwarding for IPv6
                   #  Enabling this option disables Stateless Address Autoconfiguration
              mode:
                  0600
----------
          ID: sysctl -p
    Function: cmd.run
      Result: True
     Comment: Command "sysctl -p" run
     Started: 17:57:31.499187
    Duration: 12.114 ms
     Changes:   
              ----------
              pid:
                  36859
              retcode:
                  0
              stderr:
              stdout:
                  net.ipv4.ip_forward = 1
----------
          ID: ufw allow 51820/udp && ufw allow 22/tcp
    Function: cmd.run
      Result: True
     Comment: Command "ufw allow 51820/udp && ufw allow 22/tcp" run
     Started: 17:57:31.511752
    Duration: 286.117 ms
     Changes:   
              ----------
              pid:
                  36861
              retcode:
                  0
              stderr:
              stdout:
                  Rules updated
                  Rules updated (v6)
                  Rules updated
                  Rules updated (v6)
----------
          ID: ufw enable
    Function: cmd.run
      Result: True
     Comment: Command "ufw enable" run
     Started: 17:57:31.798349
    Duration: 458.664 ms
     Changes:   
              ----------
              pid:
                  36890
              retcode:
                  0
              stderr:
              stdout:
                  Firewall is active and enabled on system startup

Summary for lankapeer1
-------------
Succeeded: 14 (changed=13)
Failed:     0
-------------
## Total states run:     14
## Total run time:   13.138 s
