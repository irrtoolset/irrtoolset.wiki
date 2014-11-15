# IRRToolSet Installation

## Prebuilt packages

IRRToolSet is part of the standard package set for Debian, Ubuntu, FreeBSD and Mac OS/X (macports).  Unless you're doing development work, it's probably more sensible to use these pacakges than compiling a local version.

## Source download 

Releases can be found on the ISC FTP site:

    ftp://ftp.isc.org/isc/IRRToolSet/

The following compilation steps should work:

      # ./configure
      # make
      # make install

## IRRToolSet development

The IRRToolSet source tree is hosted on github.com/irrtoolset/irrtoolset. You can download and compile the source using:

    % git clone https://github.com/irrtoolset/irrtoolset.git
    % cd irrtoolset
    % libtoolize
    % autoreconf -i
    % ./configure
    % make

## Platform specific development notes

### Mac OS X

Some of the Mac development tools are slightly dated and have problems.  It is necessary to install a more recent version of ''bison'' and ''libtool''.  You will need to use ''glibtoolize'' instead of ''libtoolize''.

### Debian / Ubuntu

Would recommend the following:

    apt-get install build-essential libtool git bison flex libreadline-dev autoconf automake

## Solaris 11

irrtoolset compiles correctly when using OpenCSW tools. You'll need to change your shell PATH variable to select the correct GCC version in /opt/csw; otherwise, both GCC and GNU ld will get very confused.

If you're using gcc4, then you will need to issue the following commands before running configure:

    $ export CXXFLAGS=-R/opt/csw/gcc4/lib
    $ export CFLAGS=-R/opt/csw/gcc4/lib
