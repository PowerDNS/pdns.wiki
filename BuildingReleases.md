# 4.0 and up and dnsdist

## dnsdist
1. tag the commit `git tag -a dnsdist-X.Y.Z` (tag prereleases as `dnsdist-X.Y.Z-{alpha,beta,rc}`)
1. Login to the webinterface at `builder.powerdns.com`
1. "Builds >> Builders >> create-dnsdist-tar-bz2"
1. (top right) "force-create-dnsdist-tar-bz2"
1. Fill in the tag at "revision", check the "is_release"-checkbox (this enables special version name processing)
1. Hit "Start build"
1. wait for tarballs and packages to be created

## Uploading and signing the tarball
1. Sign the tarball with your gpg key with your powerdns.com address on it. Both `--detach-sign` and `--detach-sign --armor`
1. Upload the tarball and signatures to the right place on `downloads.powerdns.com`


## Publishing RPMs
1. Upload the packages, sorted by release (e.g. el6 and el7) to `repo1.powerdns.com`
1. Become the user `repo`: `sudo -u repo -i` and start bash (this'll launch gpg agent)
1. now `cp` the files to `/srv/repo/upload` (they must now be owned by `repo` and in a writable dir)
1. run `createrepo_wrapper $OS $RELEASE $REPO /srv/upload/$OS/$RELEASE/*.rpm` e.g.: `createrepo_wrapper centos 6 dnsdist-10 upload/el6/dnsdist-*` for every RPM repo we have packages for. Fill in the passphrase and hit enter

*Note*: reprepro with a passphrased key is broken at the moment, remove the passphrase from the key before starting and re-add it immediately after
## Publishing debs
1. Upload the packages to `repo1.powerdns.com`
1. Become the user `repo`: `sudo -u repo -i` and start bash (this'll launch gpg agent)
1. For every repo, add the right packages: `reprepro -b /srv/repo/$OS includedeb $RELEASE-dnsdist-$REPO /path/to/dnsdist*$RELEASE*.deb` e.g: `reprepro -b /srv/repo/ubuntu includedeb trusty-dnsdist-10 ~pieter/dnsdist-1-alpha1/ubuntu/dnsdist*trusty*.deb`. fill in the passphrase.

# pre 4.0
## Auth
1. Decide on a version number
1. Wait for Jenkins to successfully build, test and package the release branch with the edits above
1. tag it! `git tag -a auth-3.3-rc1`
1. push it `git push origin TAG-NAME`
1. do a build ( https://autotest.powerdns.com/job/auth-git/ or /recursor-git/ -> Build With Parameters), enter the tag (`auth-3.3-rc1`) (or from CLI: `jenkins build auth-git -p PDNS_TAG=auth-3.4.0-rc2`)
1. Create a new release branch (`rel/auth-3.3`) from the current release branch or master for the next release
1. while waiting for the build, write the release announcement
1. update secpoll zone
1. when the build is done, copy the packages and tar.bz2 to the right spots
1. Delete the release branch from the just-tagged release
1. if this is a final release, update www.powerdns.com too (`git show dfe82b25d2ffa53ab2ff00c465c4a0bd3aa998b5`)
send out announcements to pdns-dev/pdns-announce/pdns-users (`gpg --clearsign -u netherlabs < announce-3.2-final > announce-3.2-final.signed`)
1. post on blog - this will also announce to twitter and facebook
1. announce on G+, linkedin - do this for RCs too, to all sites!
1. update wikipedia and irc topic (for final releases)
1. `#dns` on freenode update (ask twkm)

## Recursor
1. Decide on a version number
1. Update public suffix list in `pdns/effective_tld_names.dat`
1. Wait for Jenkins to successfully build, test and package the release branch with the edits above ([rec] do a 1 million bulktest run with this build, check recursor.log for weird failures)
1. tag it! `git tag -a auth-3.3-rc1`
1. push it `git push origin TAG-NAME`
1. do a build ( https://autotest.powerdns.com/job/auth-git/ or /recursor-git/ -> Build With Parameters), enter the tag (`auth-3.3-rc1`) (or from CLI: `jenkins build auth-git -p PDNS_TAG=auth-3.4.0-rc2`)
1. Create a new release branch (`rel/auth-3.3`) from the current release branch or master for the next release
1. Delete the release branch from the just-tagged release
1. do a build ( https://autotest.powerdns.com/job/auth-git/ or /recursor-git/ -> Build With Parameters), enter the tag (`auth-3.3-rc1`) (or from CLI: `jenkins build auth-git -p PDNS_TAG=auth-3.4.0-rc2`)
1. while waiting for the build, write the release announcement
1. update secpoll zone
1. when the build is done, copy the packages and tar.bz2 to the right spots
1. Delete the release branch from the just-tagged release
1. if this is a final release, update www.powerdns.com too (`git show dfe82b25d2ffa53ab2ff00c465c4a0bd3aa998b5`)
send out announcements to pdns-dev/pdns-announce/pdns-users (`gpg --clearsign -u netherlabs < announce-3.2-final > announce-3.2-final.signed`)
1. post on blog - this will also announce to twitter and facebook
1. announce on G+, linkedin - do this for RCs too, to all sites!
1. update wikipedia and irc topic (for final releases)
1. `#dns` on freenode update (ask twkm)