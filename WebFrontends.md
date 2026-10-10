# PowerDNS API based

* Note: These are strongly preferred, at least when using DNSSEC, because they should ensure the correctness of the NSEC or NSEC3 chains of the signed zones as nodes are added or removed.

| Project | Language |
| ------- | -------- |
| [PowerDNS-Admin](https://github.com/PowerDNS-Admin/PowerDNS-Admin) | Python/JS |
| [PowerDNS-AuthAdmin](https://github.com/PowerDNS-AuthAdmin/powerdns-authadmin) | Python/JS |
| [PowerDNS Manager](https://github.com/vbeskrovny/PDNS-Manager) | PHP/HTML/JS |
| [PowerDNS-WebUI](https://github.com/james-stevens/powerdns-webui) | HTML/CSS/JS, one page |
| [dino](https://github.com/Uberspace/dino) | Python |
| [dnsmin](https://github.com/dnsmin) | Python/JS  |
| [Opera DNS UI](https://github.com/operasoftware/dns-ui) | PHP/JS |
| [nsedit](https://github.com/tuxis-ie/nsedit) | PHP/JS |
| [Poweradmin](https://github.com/poweradmin/poweradmin) | PHP, API or SQL backend |
| [powerdns-auth-proxy](https://github.com/catalyst/powerdns-auth-proxy) | Python (Flask), API only |
| [powerdns-api-proxy](https://github.com/akquinet/powerdns-api-proxy) | Python (fastapi), API only |
| [atomiadns](https://github.com/atomia/atomiadns) | Perl/JS |
| [~powerdns-shell-wrapper~](https://github.com/opensource-expert/powerdns-shell-wrapper) | Shell/Curl/JQ |
| [~pdnscontrol~](https://github.com/PowerDNS/pdnscontrol) | Python/JS |
| [~yapdnsui~](https://github.com/xbgmsharp/yapdnsui) | express.js |
| [~Powerest~](https://github.com/alexdo/powerest) | React.js |
| [~Powr~](https://github.com/porjo/powr) | AngularJS |



# Direct SQL Database Access based

* Note: These are strongly discouraged, at least when using DNSSEC, because they may fail to ensure the correctness of the NSEC or NSEC3 chains of the signed zones as nodes are added or removed. This is observed in practice, and can break email delivery to the affected domains when the sending system supports DANE. 

| Project | Language |
| ------- | -------- |
| [PDNS Manager](https://github.com/loewexy/pdnsmanager)| PHP |
| [DjangoPowerDNS](https://github.com/McLive/DjangoPowerDNS) | Django/JS |
| [NicTool](https://github.com/msimerson/NicTool/) | Perl |
| [JPower Admin](https://gitlab.com/jsabev/jpower-admin) | Java |
| [Poweradmin](https://github.com/poweradmin/poweradmin) | PHP, also API backend |
| [OUTRAGEdns](https://github.com/Westie/OUTRAGEdns) | PHP |
| [dnsshop](https://github.com/tools4isp/dnsshop/) | PHP/JS |
| [~django-powerdns-manager~](https://github.com/gnotaras/django-powerdns-manager) | Django |
| [~PowerDNS on Rails~](https://github.com/kennethkalmer/powerdns-on-rails) | Ruby on Rails |
| [~pdns-gui~](https://code.google.com/archive/p/pdns-gui/) | PHP |
| [~freshdns~](https://github.com/funzoneq/freshdns) | PHP, AJAX |
| [~pdnsui~](https://github.com/leucos/pdnsui) | Ramaze |
| [~ZoneAdmin~](http://open.megabit.net/index.php?section=pro_files&project=ZoneAdmin) | PHP |
| [~GNUPanel~](http://wp.geeklab.com.ar/gl/gnupanel/descarga/) | PHP |
| [~Powerdns Tango~](https://github.com/asalmela/PowerdnsTango) | Perl  |
| [~powerdns-webinterface~](https://github.com/spacefish/powerdns-webinterface) | PHP |
| [~DNS Master~](https://sourceforge.net/projects/dmsmaster/) | PHP, jQuery |
| ~GOsa²~ | PHP |
| [~PDNSOps~](https://code.google.com/archive/p/pdnsops/) | PHP |
| [~phpDNSAdmin~](https://sourceforge.net/projects/phpdnsadmin/) | PHP |
| [~MoxieDNS~](http://rtroy.com/powerdns-web-frontend/) | PHP |
| [~djdns~](https://code.google.com/archive/p/djdns/) | Django |
| [~pdns-tools~](https://code.google.com/archive/p/pdns-tools/) | Python
| [~pdnsfront~](https://code.google.com/archive/p/pdnsfront/) | PHP
| [~pdns-ror-admin~](https://code.google.com/archive/p/pdns-ror-admin/) | Ruby on Rails |
| [~TUPA~](https://sourceforge.net/projects/tupa/files/) | PHP, AJAX |
| [~PowerDNS Administration~](https://sourceforge.net/projects/powerdnsadmin/) | PHP |

# Third party

Please also see the list of [third party integrations](https://github.com/PowerDNS/pdns/wiki/Third-party).