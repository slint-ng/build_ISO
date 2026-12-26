WARNING: Right now, the instructions below only work on a Slint host.
Adaptations for a Salix or Slackware host will be done later.

For the impatient: to build a Slint ISO, do this:

1. (Create it if needed, then) cd to a directory owned by a regular user, here
   named /data (but it can also be $HOME or one of its subdirs).
2. As a regular user, download the file tree from this repository:
   either (preferred, less payload and faster):
   wget https://github.com/slint-ng/build_ISO/archive/refs/heads/main.zip \
   && unzip main.zip && mv build_ISO-main build_ISO
   or:
   git clone https://github.com/slint-ng/build_ISO.git
   Then:
   cd build_ISO
   sh build_Slint_ISO.sh
   The ISO image should be available after that in /data/build_ISO or similar.
   We will name this directory $SLINTROOT.

Before you begin, there are a few requirements:
- At least 10 GB of space on disk should be available.
- The host should be a 64-bit Linux system.
- The packages slapt-get and spkg should be installed. Otherwise, the script
  build_Slint_ISO.sh will tell you how to get and install them.
- A xorriso package including the script /usr/bin/grub-mkrescue-sed.sh
  should be installed. Otherwise, the script build_Slint_ISO.sh will tell you
  how to get and install one, possibly replacing the installed one.
- You also need the usual POSIX/Linux utilities and a good enough
  Internet link to clone and fetch packages from remote repositories.
- To sign the file CHECKSUMS.md5.gz at the root of the ISO you should
  have set up gpg, preferably version 2. Then you may put your public key
  named GPG-KEY at the root of the ISO.
- sudo should be configured. The build runs package staging and initramfs
  creation in one sudo session. If sudo needs your password, it asks before
  package staging begins.

We describe below the process of building a Slint install ISO by running the
shell script build_Slint_ISO.sh; its steps are listed below.

NOTE: Initially the process also allowed building an ISO that can install
Salix or Slackware. This attracted little interest, so for now the script
can only build an ISO to install Slint version 15.0.

All scripts mentioned below are sourced or run by build_Slint_ISO.sh.
- The script checks or advises the user to check some requirements.
- build/set_variables_slint is sourced to set the variables used during the
  building process, like the ones mentioned here. Edit this file as needed.
- build/get_scripts gets the latest versions of scripts that will run during
  installation of the system and thus should be included in the ISO.
- build/iso_dir fetches from remote repositories, then moves the packages to
  be included into $ISODIR/slint (which it creates), then copies the file
  grub.cfg into $ISODIR/boot/grub. It also writes a few files in $ISODIR,
  including a Linux kernel.
- build/initrd unpacks the file initrd.img fetched from
  https://slackware.uk/slackware/slackware64-15.0/EFI/BOOT into ./initrd-tree,
  then adds files and packages needed to make the installer accessible with
  braille and speech, support multiple languages, and manage installation,
  then writes
  $ISODIR/initrd.
- build/metadata writes in $ISODIR/slint the metadata associated with the
  packages and the global metadata in $ISODIR.
- Optionally, the user signs the file CHECKSUMS.md5.gz with gpg and puts their
  public key at the root of the file tree $ISODIR.
- write_iso writes the ISO image in $ROOTDIR.

Note: bear in mind while reading the following that, for now, we have put on
hold the ability to build an ISO allowing installation of Salix or Slackware.

Customizing the ISO and the installer for $distribution is done mainly by two
scripts that source the file ./build/set_variables_$distribution, which sets
variables, including $SETS, the list of package sets to install in
$distribution, stored in ./sets.

- iso_dir stores in $ISODIR/slint the package sets to install, listed in
  $SETS for $distribution, and those listed in ./sets/addonsinstaller that
  will be added to the initramfs by /sbin/rc.S after it has started. For
  Slint it adds the packages that will be installed if the locale in their
  name matches the one selected by the user.
- initrd adds to the installer:
  . the packages and files used to make it polyglot and accessible with
    speech and braille, including a package
    installer-translations-${distribution} built from po files adapted to
    $distribution,
  . the lists of packages to install depending on the distribution, stored in
    ./sets,
  . the installation scripts /etc/rc.d/rc.S, /sbin/functions and /sbin/start,
     the latter adapted to the distribution, copying
     ./misc/start"$distribution" as /sbin/start, and the file
    /slapt-getrc.installation$distribution.

Installation is customized for $distribution:
- through specific settings in /sbin/start:
  . $distribution set in /tmp/distro,
  . the list of package sets to install stored in /tmp/set/,
  . a sed command replacing Slint with Salix or Slackware in /sbin/functions
    and /etc/rc.d/rc.d as needed to display the installer's messages
    accordingly.
  . a specific postconfigure$(cat /tmp/distro) function called by /sbin/start
- using the "-c /slapt-getrc.installation$distribution" as configuration file
  for slapt-getrc.

Package installation process:
1. The script /etc/rc.d/rc.S (adapted from Slackware's installer) is started
   by init. After enabling swap in zram to increase usable RAM, it adds
   packages needed during installation to the initramfs.
2. The script /sbin/start (customized for each distribution), started by the
   user by typing start, does some distribution-specific settings, then calls
   functions of /sbin/functions.
3. The packages are installed in the target system by functions of
   /sbin/functions in the following order, after mounting its root
   filesystem at /SLINT regardless of the distribution:
   - the package aaa_base, fetched from $ISO/slint
   - the packages listed in /sets/bootstrap$distribution, fetched from
     $ISO/slint
   - the remaining sets of packages to install, fetched from a remote
     repository if possible (to provide their current versions), otherwise
     from $ISO/slint. These sets are:
     . For Slint, the set fullslint and the sets i3 and/or lxqt and/or mate
       as chosen by the user
       (function selectcontent)
     . For other distributions, all sets listed in /tmp/set and not yet installed.

Some Slint packages are also installed in other distributions to bring them
additional features, or to provide more recent packages than those provided in
the other distributions. They are listed in the set slint$distribution.
