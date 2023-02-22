# Welcome to the zypper-onlinesearch wiki!

*Zypper-Onlinesearch* is a Zypper plugin that aims to bring the software search through portals like *software.opensuse.org*
directly at the terminal, without losing a web interface's ease of use and interactivity.

As always with my projects, it started as a personal script to test the power of the Ruby programming language, and slowly
has been structured as an application able to solve an actual use case keeping it very simple to use.

The permitted operations are:
- Search for a term as it would be in the edit box on the web page;
- list the application pages, when available, related to the research and be able to *open* them;
- display the relevant info on the application page;
- show the URLs for each repository that provides the application packages.

Besides that:
- Multiple search engines can be queried for a single search (*Packman* and *software.opensuse.org* are the only known);
- the research can be limited to a specific search engine;
- the ability to filter the repositories on the application page, for the current distribution (default);
- the ability to extend the repositories list on the application page to all the supported distro;

## Search for a term

The first operation we do while looking for an application is searching for a term and waiting for the result list,
to know whether that term is associated with a real application or a package with a similar name is present.

This operation is performed through the `--search` switch (`-s`):
```shell
$ onlinesearch -s qmmp
```

The online web pages of the supported engines will be queried and the results are shown in a table:
```shell
====================================================================================================
Parameters: Engine: packman | Query: qmmp | Cache: On (2023-02-23 16:37)
====================================================================================================
    # |       Page       | Description 
----------------------------------------------------------------------------------------------------
    1 | qmmp             | Qt-based Multimedia Player
----------------------------------------------------------------------------------------------------
    2 | qmmp-plugin-pack | Extra plugins for Qmmp
----------------------------------------------------------------------------------------------------

====================================================================================================
Parameters: Engine: opensuse | Query: qmmp | Cache: On (2023-02-23 16:37)
====================================================================================================
    # |              Page              | Description 
----------------------------------------------------------------------------------------------------
    1 | qmmp                            | Qt-based Multimedia Player
----------------------------------------------------------------------------------------------------
    2 | libqmmp1                        | Qmmp library
----------------------------------------------------------------------------------------------------
    3 | libqmmp-devel                   | Development files for libqmmp
----------------------------------------------------------------------------------------------------
```

To limit the results to only one, let's say the *opensuse* engine:
```shell
$ onlinesearch -s qmmp --engine opensuse
```

