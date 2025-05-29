# This file is part of wordsplit
# Copyright (C) 2025 Sergey Poznyakoff
#
# Wordsplit is free software; you can redistribute it and/or modify it
# under the terms of the GNU General Public License as published by the
# Free Software Foundation; either version 3 of the License, or (at your
# option) any later version.
#
# Wordsplit is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License along
# with wordsplit. If not, see <http://www.gnu.org/licenses/>.

PACKAGE_NAME    := wordsplit
PACKAGE_VERSION = $$(git describe)
PACKAGE_TARNAME = $(PACKAGE_NAME)-$(PACKAGE_VERSION)
PACKAGE_BUGREPORT := gray@gnu.org

CFLAGS = -ggdb -Wall

SOURCES = wsp.c wordsplit.c
OBJECTS = $(SOURCES:.c=.o)
CPPFLAGS = -I.. -DWORDSPLIT_VERSION=\"$(PACKAGE_VERSION)\"

VPATH = .:..

all: check

wsp: $(OBJECTS)
	$(CC) -owsp $(CFLAGS) $(OBJECTS)

wsp.o: wsp.c wordsplit.h
wordsplit.o: wordsplit.c

clean:
	rm -f *.o wsp core

allclean: clean testsuite-clean

# ###################
# Testsuite
# ###################

testsuite package.m4: Makefile

M4=m4
AUTOM4TE = autom4te
AUTOTEST = $(AUTOM4TE) --language=autotest
TESTSUITE = testsuite
TESTSUITE_AT = testsuite.at ../wordsplit.at

package.m4:
	{                                      \
	  echo '# Signature of the current package.'; \
	  echo 'm4_define([AT_PACKAGE_NAME],      [$(PACKAGE_NAME)])'; \
	  echo 'm4_define([AT_PACKAGE_TARNAME],   [$(PACKAGE_TARNAME)])'; \
	  echo 'm4_define([AT_PACKAGE_VERSION],   [$(PACKAGE_VERSION)])'; \
          echo 'm4_define([AT_PACKAGE_STRING],    [$(PACKAGE_TARNAME)])' ; \
	  echo 'm4_define([AT_PACKAGE_BUGREPORT], [$(PACKAGE_BUGREPORT)])'; \
	} > package.m4

EXTRA_DIST = atlocal package.m4 $(TESTSUITE_AT) $(TESTSUITE)
DISTCLEANFILES = atconfig
MAINTAINERCLEANFILES = Makefile.in package.m4

$(TESTSUITE): package.m4 $(TESTSUITE_AT)
	$(AUTOTEST) -I .. testsuite.at -o $@.tmp
	mv $@.tmp $@

testsuite-clean:
	@test ! -f $(TESTSUITE) || $(SHELL) $(TESTSUITE) --clean

check: atlocal $(TESTSUITE) wsp
	@$(SHELL) $(TESTSUITE)
