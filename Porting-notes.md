# NetBSD

Install `mozilla-rootcerts` so that git clone from https works. Install `pkgin` because it is nicer for installing packages. If downloading things does not work, try `route delete -inet6 default`.

Also install: `autoconf automake bison boost boost-headers flex git gmake h2o lmdb lua53 pkg-config ragel`

dnsdist: `'LIBEDIT_CFLAGS=-I/usr/include' 'LIBEDIT_LIBS=-ledit' '--with-boost=/usr/pkg' --enable-dns-over-https` (with patched h2o: needs to build an .so)

auth: `--with-boost=/usr/pkg' '--with-modules=bind gsqlite3 lmdb' '--with-dynmodules=' '--with-lmdb=/usr/pkg`

use gmake.

