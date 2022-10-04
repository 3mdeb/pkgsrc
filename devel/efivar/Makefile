DISTNAME =		efivar-38
CATEGORIES =		devel

MAINTAINER = 		<bla@bla.bla>
HOMEPAGE =		https://github.com/rhboot/efivar
COMMENT =		tools and libraries to work with EFI
LICENSE =		gnu-lgpl-v2.1 # or later

# The project is Linux-oriented, using fork with BSD-specific changes so that
# patches are manageable and can be potentially sent upstream.
#
# The fork also uses unreleased changes as some of them fix build on systems
# that don't use glibc.
MASTER_SITES =		${MASTER_SITE_GITHUB:=3mdeb/}
GITHUB_PROJECT =	efivar
GITHUB_TAG =		bsd-v1
EXTRACT_SUFX =		.tar.gz

USE_TOOLS +=		gmake

# Specify lib directory name.
MAKE_FLAGS =		LIBDIR=${PREFIX}/lib
# Instruct dynamic linker to give preference to /usr/pkg/lib.
MAKE_FLAGS +=		SOFLAGS=-Wl,-rpath,${PREFIX}/lib

.include "../../mk/bsd.pkg.mk"
