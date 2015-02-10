Leverage the power of your PC as a cross-compilation tool for your B3!

## Introduction

If you have a PC running Gentoo Linux, you can easily set it up for cross-compilation using the [`crossdev`](https://www.gentoo.org/proj/en/base/embedded/handbook/?part=1&chap=2#doc_chap2) tool: it can build B3-compatible binaries _much_ faster than the B3 itself can. For example, you can compile a kernel for your B3 in around 10 minutes on a modern PC.

It isn't hard to set up - all the steps you'll need are provided in this guide.

## Installing layman and the gentoo-b3 Repository

If you haven't yet done so, set up the [`layman`](https://wiki.gentoo.org/wiki/Layman) tool on your PC (this will allow you to install my [custom Gentoo overlay](https://github.com/sakaki-/gentoo-b3-overlay) for the B3).

To install `layman`, issue:

    gentoo_pc ~ # emerge --ask --verbose app-portage/layman
    gentoo_pc ~ # echo 'source "/var/lib/layman/make.conf"' >> /etc/portage/make.conf

Make sure the `git` USE flag is set for the **app-portage/layman** package (it should be by default).

Next, create a custom layman entry for the [**gentoo-b3**](https://github.com/sakaki-/gentoo-b3-overlay) overlay, so **layman**(8) can find it on GitHub. Fire up your favourite editor:

    gentoo_pc ~ # nano -w /etc/layman/overlays/gentoo-b3.xml

and put the following text in the file:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE repositories SYSTEM "/dtd/repositories.dtd">
    <repositories xmlns="" version="1.0">
        <repo priority="50" quality="experimental" status="unofficial">
    	    <name>gentoo-b3</name>
    	    <description>Gentoo overlay for the Excito B3 miniserver.</description>
    	    <homepage>https://github.com/sakaki-/gentoo-b3-overlay</homepage>
    	    <owner>
    		    <email>sakaki@deciban.com</email>
    		    <name>sakaki</name>
            </owner>
    	    <source type="git">https://github.com/sakaki-/gentoo-b3-overlay.git</source>
        </repo>
    </repositories>


Then run:

    gentoo_pc ~ # layman --sync-all
    gentoo_pc ~ # layman --add="gentoo-b3"

If you are running on the stable branch by default, allow **~\<your-pc-arch\>** keyword files from this repository, e.g.:

    gentoo_pc ~ # echo '*/*::gentoo-b3 ~amd64' >> /etc/portage/package.accept_keywords

You should now be able to install packages from this repository on your PC! Do so now, to install the `buildkernel-b3` tool:

    gentoo_pc ~ # emerge --ask --verbose sys-kernel/buildkernel-b3

## Creating the Cross-Compilation Toolchain

Now we can install the cross-toolchain itself. Since `crossdev` uses the first overlay it finds as home, you should start by issuing the following, to avoid confusing [layman](https://wiki.gentoo.org/wiki/Layman):
```
gentoo_pc ~ # mdkir /usr/local/portage
gentoo_pc ~ # echo 'PORTDIR_OVERLAY="/usr/local/portage $PORTDIR_OVERLAY"' >> \
  /etc/portage/make.conf
```

Next, if you haven't already done so, convert the relevant /etc/portage files (`package.accept_keywords` etc.) to directories. You can run the following script to do this automatically (credit: [MobileAPES](http://www.mobileapes.com/gentoo/crossdev)):
```
#!/bin/bash
PROFILE_DIR="/etc/portage"

if [ ! -e ${PROFILE_DIR} ]; then
    mkdir ${PROFILE_DIR};
fi;

MYCHOST=$(gcc-config -c | sed -e 's/\-[0-9]*\.[0-9\.]*.*$//g')

for PACK_DIR in package.keywords package.use package.unmask package.mask \
    package.license package.accept_keywords; do
    CUR_DIR="${PROFILE_DIR}/${PACK_DIR}"
    if [ ! -e ${CUR_DIR} ]; then
        mkdir ${CUR_DIR}
    fi

    if [ -e ${CUR_DIR} -a ! -d ${CUR_DIR} ]; then
        mv ${CUR_DIR} ${CUR_DIR}.moving
        mkdir ${CUR_DIR}
        mv ${CUR_DIR}.moving ${CUR_DIR}/${MYCHOST}
    fi
done

echo "Completed!"
```
Then, install `crossdev`, and `dosfstools`, if you don't already have them:
```
gentoo_pc ~ # emerge --ask --verbose sys-devel/crossdev sys-fs/dosfstools
```
Next, let `crossdev` build a cross-toolchain for our target architecture, using 'stable branch' tools (`gcc` etc.):
```
gentoo_pc ~ # crossdev --stable --target armv5tel-softfloat-linux-gnueabi
```
It may complain about `/usr/local/portage/metadata/layout.conf` not existing, but `crossdev` *will* create and populate the file for you, so don't worry. It may take a little time to run.

Once this command completes, congratulations, you have a shiny new cross-compilation toolchain on your PC! There's just one last step: ensure that you have overlays available when cross-emerging. To do so, issue:
```
gentoo_pc ~ # echo 'source "/var/lib/layman/make.conf"' >> \
  /usr/armv5tel-softfloat-linux-gnueabi/etc/portage/make.conf
gentoo_pc ~ # echo 'PORTDIR_OVERLAY="/usr/local/portage $PORTDIR_OVERLAY"' >> \
  /usr/armv5tel-softfloat-linux-gnueabi/etc/portage/make.conf
```
and you're done!

## Next Steps

Now that you have a toolchain, you can make use of it to:
* compile a B3 kernel directly on your PC (see [[this guide|Build a B3 Kernel on your crossdev PC]]); and
* set up `distcc` so that your PC can act as a distributed compilation server for you B3 (see [[this guide|Set Up Your crossdev PC for Distributed Compilation with distcc]]).
