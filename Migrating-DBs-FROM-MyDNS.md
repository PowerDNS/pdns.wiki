# Migrating from MyDNS
I Wrote light script for DB migration from MyDNS format to PowerDNS.
Script is simple, all what user have to do, is fill params to `config.inc` and run. Script expecting existing dst DB. Running script on same db for _src_ and _dst_ isn't problem, tables are not overlapping

In case of some error, truncate tables `domains` and `records` and repeat. Src DB is unaffected.

Script preserving _zone_ ids, but not _rr_ ids. That means expecting empty dst DB - that should be implicit, when you are migrating.  Script maybye not covering all datatypes (somebody have to check, if every datatypes are converted right in switch statement inside), but is debuged and worked for me (our 200domains, cca 6k RRs)

## config.inc.php
```
$cfg = array (
	'mydns_host' 			=> 'localhost',
	'mydns_user' 			=> 'dnsd',
	'mydns_pass' 			=> 'SaFePaSSword',
	'mydns_db' 				=> 'olddb',
	'mydns_tbl_prefix' 		=> 'dns_',   // If You using

	'pdns_host' 			=> 'localhost',
	'pdns_user' 			=> 'pdns',
	'pdns_pass' 			=> 'EvenSaFeRPaSSword',
	'pdns_db' 				=> 'newdb',
	'pdns_tbl_prefix' 		=> ''		// Probably useless
);
```

## mydns2powerdns.php
Download file from
[http://www.simek.info/mydns/mydns2powerdns.phpx](http://www.simek.info/mydns/mydns2powerdns.phpx) and remove trailing **x** from file

## Author
Tomáš Šimek <tomas@simek.info>


