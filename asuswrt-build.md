# Asuswrt

asus rt-14u is said to be compatible with wrtnode.

the download page is: 

https://www.asus.com/Networking/RTN14U/HelpDesk_Download/

choose OS to be others

download `GPL of ASUS RT-N14U for firmware 3.0.0.4.376.3754`

but you probably can NOT download this file without error. 

You can find somebody put a copy of this file on baidu cloud disk. Try it.

# make

setup up environment according to README.TXT in the package.

one autoconf configure file may need update otherwise you get an error message like:

```
make[4]: Entering directory '/home/ma/wrtnode/asuswrt2/asuswrt/release/src/router/ndisc6'
CDPATH="${ZSH_VERSION+.}:" && cd . && /bin/sh /home/ma/wrtnode/asuswrt2/asuswrt/release/src/router/ndisc6/admin/missing --run aclocal-1.11 -I m4
/home/ma/wrtnode/asuswrt2/asuswrt/release/src/router/ndisc6/admin/missing: line 52: aclocal-1.11: command not found
WARNING: `aclocal-1.11' is missing on your system.  You should only need it if
         you modified `acinclude.m4' or `configure.ac'.  You might want
         to install the `Automake' and `Perl' packages.  Grab them from
         any GNU archive site.
 cd . && /bin/sh /home/ma/wrtnode/asuswrt2/asuswrt/release/src/router/ndisc6/admin/missing --run automake-1.11 --gnu
/home/ma/wrtnode/asuswrt2/asuswrt/release/src/router/ndisc6/admin/missing: line 52: automake-1.11: command not found
WARNING: `automake-1.11' is missing on your system.  You should only need it if
         you modified `Makefile.am', `acinclude.m4' or `configure.ac'.
         You might want to install the `Automake' and `Perl' packages.
         Grab them from any GNU archive site.
CDPATH="${ZSH_VERSION+.}:" && cd . && /bin/sh /home/ma/wrtnode/asuswrt2/asuswrt/release/src/router/ndisc6/admin/missing --run autoconf
configure.ac:40: error: possibly undefined macro: AM_PROG_CC_C_O
      If this token and others are legitimate, please use m4_pattern_allow.
      See the Autoconf documentation.
configure.ac:51: error: possibly undefined macro: AM_INIT_AUTOMAKE
configure.ac:52: error: possibly undefined macro: AM_SILENT_RULES
configure.ac:61: error: possibly undefined macro: AM_GNU_GETTEXT_VERSION
configure.ac:62: error: possibly undefined macro: AM_GNU_GETTEXT
configure.ac:101: error: possibly undefined macro: AM_CONDITIONAL
Makefile:288: recipe for target 'configure' failed
make[4]: *** [configure] Error 1
```

Solution: update configure file

```
$ cd /path/to/asuswrt/release/src/router/ndisc6
$ rm configure
$ aclocal
$ autoconf
```

then `cd` into `src-ra-mt7620`

```
$ export PATH=$PATH:/opt/brcm/hndtools-mipsel-linux/bin:/opt/brcm/hndtools-mipsel-uclibc/bin:/opt/asuswrt/tools/brcm/hndtools-arm-linux/bin
$ make rt-n14u
```