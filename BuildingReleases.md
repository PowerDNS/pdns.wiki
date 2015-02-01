1. Decide on a version number
1. Update public suffix list in `pdns/effective_tld_names.dat`
1. Create a release branch (`rel/auth-3.3`), either from master or from the previous release
1. On `master`, update docs noting version number, release date and all relevant changes (`build-scripts/git-to-changelog auth-3.2..auth-3.3` might help!)
1. Wait for Jenkins to successfully build, test and package the release branch with the edits above ([rec] do a 1 million bulktest run with this build, check recursor.log for weird failures)
1. tag it! `git tag -a auth-3.3-rc1`
1. do a build ( https://autotest.powerdns.com/job/auth-git/ or /recursor-git/ -> Build Now), enter the tag (`auth-3.3-rc1`) (or from CLI: `jenkins build auth-git -p PDNS_TAG=auth-3.4.0-rc2`)
1. while waiting for the build, write the release announcement
1. update secpoll zone
1. when the build is done, copy the packages and tar.bz2 to the right spots
1. do a doc rebuild
1. if this is a final release, update www.powerdns.com too (`git show dfe82b25d2ffa53ab2ff00c465c4a0bd3aa998b5`)
send out announcements to pdns-dev/pdns-announce/pdns-users (`gpg --clearsign -u netherlabs < announce-3.2-final > announce-3.2-final.signed`)
1. post on blog - this will also announce to twitter and facebook
1. announce on G+, linkedin, freecode - do this for RCs too, to all sites!
1. update wikipedia and irc topic (for final releases)