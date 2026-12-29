# Third-party parts of Jelas

Jelas.exe has these linked into it. Their authors keep their copyright.

| Part                     | Version           | Licence                                                  | Home                                             |
| ------------------------ | ----------------- | -------------------------------------------------------- | ------------------------------------------------ |
| SQLite3 Multiple Ciphers | 2.8.0             | MIT                                                      | https://github.com/utelle/SQLite3MultipleCiphers |
| SQLite                   | part of the above | Public domain                                            | https://sqlite.org                               |
| Monocypher               | 4                 | BSD-2-Clause OR CC0-1.0                                  | https://monocypher.org                           |
| qt5-qtbase               | 5.15.18           | LGPL-3.0-only OR GPL-3.0-only WITH Qt-GPL-exception-1.0  | http://qt.io/                                    |
| glib2                    | 2.84.3            | LGPL-2.0-or-later                                        | http://www.gtk.org                               |
| gettext                  | 0.23.1            | GPL-2.0-or-later AND LGPL-2.0-or-later                   | http://www.gnu.org/software/gettext/             |
| harfbuzz                 | 10.2.0            | MIT                                                      | http://www.harfbuzz.org                          |
| freetype                 | 2.13.3            | FTL OR GPL-2.0-or-later                                  | http://www.freetype.org                          |
| libpng                   | 1.6.58            | Zlib                                                     | http://www.libpng.org/pub/png/                   |
| libjpeg-turbo            | 3.1.0             | Zlib AND BSD-3-Clause AND MIT AND IJG                    | https://github.com/libjpeg-turbo/libjpeg-turbo   |
| zlib                     | 1.3.2             | Zlib                                                     | https://www.zlib.net/                            |
| pcre2                    | 10.44             | BSD-3-Clause                                             | http://www.pcre.org/                             |
| bzip2                    | 1.0.8             | LicenseRef-Callaway-BSD                                  | http://www.bzip.org/                             |
| win-iconv                | 0.0.8             | LicenseRef-Fedora-Public-Domain                          | https://github.com/win-iconv/win-iconv           |
| winpthreads              | 12.0.0            | BSD-3-Clause AND MIT AND LicenseRef-Fedora-Public-Domain | http://mingw-w64.sourceforge.net/                |
| GCC runtime              | 14                | GPL-3.0-or-later WITH GCC-exception-3.1                  | https://gcc.gnu.org                              |

Of gettext, only the library `libintl` is used, under the LGPL.

## Qt, GLib and libintl under the LGPL

These are used unchanged, as packaged by Fedora 42. Their source is at
https://src.fedoraproject.org/rpms/mingw-qt5-qtbase, https://src.fedoraproject.org/rpms/mingw-glib2 and
https://src.fedoraproject.org/rpms/mingw-gettext. All licence texts are in [LICENCES.txt](LICENCES.txt).

You may link Jelas again with your own version of them, and take it apart as far as that needs. Each release has
`Jelas-relink.zip` with the compiled parts of Jelas and the link command. A program linked that way runs, but Jelas
does not accept it as an update.
