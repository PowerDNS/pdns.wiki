# PowerDNS API based

* Note: These are strongly preferred, at least when using DNSSEC, because they should ensure the correctness of the NSEC or NSEC3 chains of the signed zones as nodes are added or removed.

| Project | Language | Health |
| ------- | -------- | -------|
| [PowerDNS-Admin](https://github.com/PowerDNS-Admin/PowerDNS-Admin) | Python/JS | Last Commit 2024-01-31 |
| [PowerDNS Manager](https://github.com/vbeskrovny/PDNS-Manager) | PHP/HTML/JS | Last Commit 2021-03-08 |
| [PowerDNS-WebUI](https://github.com/james-stevens/powerdns-webui) | HTML/CSS/JS, one page | Last Commit 2022-11-22 |
| [dino](https://github.com/Uberspace/dino) | Python | Last Commit 2022-08-16 |
| [Opera DNS UI](https://github.com/operasoftware/dns-ui) | PHP/JS | Last Commit 2022-08-30 |
| [nsedit](https://github.com/tuxis-ie/nsedit) | PHP/JS | Last Commit 2020-12-23 |
| [powerdns-auth-proxy](https://github.com/catalyst/powerdns-auth-proxy) | Python (Flask), API only | Last Commit 2020-06-10 |
| [powerdns-api-proxy](https://github.com/akquinet/powerdns-api-proxy) | Python (fastapi), API only | Last Commit 2023-11-10 |
| [atomiadns](https://github.com/atomia/atomiadns) | Perl/JS | Last Commit 2022-10-26 |
| [~powerdns-shell-wrapper~](https://github.com/opensource-expert/powerdns-shell-wrapper) | Shell/Curl/JQ | Last Commit 2016-11-15 |
| [~pdnscontrol~](https://github.com/PowerDNS/pdnscontrol) | Python/JS | Last Commit 2016-03-30 |
| [~yapdnsui~](https://github.com/xbgmsharp/yapdnsui) | express.js | Last Commit 2016-02-12 |
| [~Powerest~](https://github.com/alexdo/powerest) | React.js | Last Commit 2015-05-31 |
| [~Powr~](https://github.com/porjo/powr) | AngularJS | Last Commit 2015-02-15 |



# Direct SQL Database Access based

* Note: These are strongly discouraged, at least when using DNSSEC, because they may fail to ensure the correctness of the NSEC or NSEC3 chains of the signed zones as nodes are added or removed. This is observed in practice, and can break email delivery to the affected domains when the sending system supports DANE. 

| Project | Language | Health |
| ------- | -------- | -------|
| [PDNS Manager](https://github.com/loewexy/pdnsmanager)| PHP | Last Commit 2021-01-02 |
| [DjangoPowerDNS](https://github.com/McLive/DjangoPowerDNS) | Django/JS | Last Commit 2019-11-24 |
| [NicTool](https://github.com/msimerson/NicTool/) | Perl | Last Commit 2022-06-21 |
| [JPower Admin](https://gitlab.com/jsabev/jpower-admin) | Java | Last Release 2019-03-20 |
| [Poweradmin](https://github.com/poweradmin/poweradmin) | PHP | Last Commit 2023-10-12 |
| [OUTRAGEdns](https://github.com/Westie/OUTRAGEdns) | PHP | Last Commit 2019-03-27 |
| [dnsshop](https://github.com/tools4isp/dnsshop/) | PHP/JS | Last Commit 2020-03-11 |
| [~django-powerdns-manager~](https://github.com/gnotaras/django-powerdns-manager) | Django | Last Commit 2016-03-18 |
| [~PowerDNS on Rails~](https://github.com/kennethkalmer/powerdns-on-rails) | Ruby on Rails | Last Commit 2015-09-30 |
| [~pdns-gui~](https://code.google.com/archive/p/pdns-gui/) | PHP | Last Commit 2014-12-18 |
| [~freshdns~](https://github.com/funzoneq/freshdns) | PHP, AJAX | Last Commit 2014-06-13 |
| [~pdnsui~](https://github.com/leucos/pdnsui) | Ramaze | Last Commit 2014-01-10 |
| [~ZoneAdmin~](http://open.megabit.net/index.php?section=pro_files&project=ZoneAdmin) | PHP | Last Release 2013-10-07 |
| [~GNUPanel~](http://wp.geeklab.com.ar/gl/gnupanel/descarga/) | PHP | Last Release 2013-07-20 |
| [~Powerdns Tango~](https://github.com/asalmela/PowerdnsTango) | Perl  | Last Commit 2013-06-03 |
| [~powerdns-webinterface~](https://github.com/spacefish/powerdns-webinterface) | PHP | Last Commit 2013-05-14 |
| [~DNS Master~](https://sourceforge.net/projects/dmsmaster/) | PHP, jQuery | Last Release 2012-10-09 |
| ~GOsa²~ | PHP | Last Release 2012-05-09 |
| [~PDNSOps~](https://code.google.com/archive/p/pdnsops/) | PHP | Last Commit 2012-02-12 |
| [~phpDNSAdmin~](https://sourceforge.net/projects/phpdnsadmin/) | PHP | Last Release 2011-03-14 |
| [~MoxieDNS~](http://rtroy.com/powerdns-web-frontend/) | PHP | Last Commit in 2009 |
| [~djdns~](https://code.google.com/archive/p/djdns/) | Django | Last Commit in 2009 |
| [~pdns-tools~](https://code.google.com/archive/p/pdns-tools/) | Python | Last Commit in 2009 |
| [~pdnsfront~](https://code.google.com/archive/p/pdnsfront/) | PHP | Last Commit in 2008 |
| [~pdns-ror-admin~](https://code.google.com/archive/p/pdns-ror-admin/) | Ruby on Rails | Last Commit 2007-06-01 |
| [~TUPA~](https://sourceforge.net/projects/tupa/files/) | PHP, AJAX | Last Release 2006-03-16 |
| [~PowerDNS Administration~](https://sourceforge.net/projects/powerdnsadmin/) | PHP | Last Release 2005-03-24 |

# Third party

Please also see the list of [third party integrations](https://github.com/PowerDNS/pdns/wiki/Third-party).