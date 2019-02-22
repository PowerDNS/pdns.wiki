Please also read the PowerDNS Documentation that is available from https://doc.powerdns.com/
● pdns.service - PowerDNS Authoritative Server
   Loaded: loaded (/usr/lib/systemd/system/pdns.service; disabled; vendor preset: disabled)
   Active: active (running) since Fri 2019-02-22 15:45:24 CST; 57min ago
     Docs: man:pdns_server(1)
           man:pdns_control(1)
           https://doc.powerdns.com
 Main PID: 5962 (pdns_server)
    Tasks: 10
   Memory: 5.1M
   CGroup: /system.slice/pdns.service
           └─5962 /usr/sbin/pdns_server --guardian=no --daemon=no --disable-syslog --write-pid=no
daemon=yes
default-ttl=30
guardian=no
write-pid=yes