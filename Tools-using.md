# Tools Currently Using

* Windows 10.0.19045 22H2 not 11 (need to get off, command line python tools work very badly)
### C++ Development
* Qt 6.5.3, not 6.6 yet
    * windeployqt gathers all the dlls into the final exe directory. Not really that many or that big.
* Qt Creator 11.0.3 (latest always) (Sep 2023)
* C++17/20/23, not sure which is fully active (latest always)
* MinGW 11.0.1 MinGW-W64 x86_64-ucrt-mcf-seh (latest always) (under gcc)
* gcc 13.2 (latest always, but managed by MinGW install)

### PowerShell Development
* Visual Code 1.84.2 (for PowerShell dev)
* PowerShell 7.4.2 Core for running simple SQL and file loops, especially if I need excel.
    * psexcel 1.0.2
    * C:\Windows\assembly\GAC_MSIL\Microsoft.Office.Interop.Excel\15.0.0.0__71e9bce111e9429c\Microsoft.Office.Interop.Excel.dll
        - Excel.Application com object
           - Workbooks.open, SaveAs type 62 (UTF8), Close, Quit
* psqlodbc_x64.msi (for PowerShell only) https://ftp.postgresql.org/pub/odbc/versions/msi/psqlodbc_15_00_0000-x64.zip

### Database Development
* postgreSQL 15.4 not 16 (local)
    * unaccent extension (works!)
* pgAdmin 4.7.8 (latest always) (2023) (for not table work, just types, enums, ddl creation)
* pg_dump for DDL (only tool that works)
* DBeaver 23.2.2 community (latest always) (Oct 2023)
### File Gathering
* qBitTorrent 4.6.1 (latest always (except 4.6.2 is pointless)) (I2P) - GNU General Public License, version 3 or GPLv3+
       * Qt 6.4.2
       * libtorrent-rasterbar 1.2.19.0
       * Boost 1.83.0
       * OpenSSL 1.1.1w
       * zlib 1.3
* Jackett 0.21.1078 (latest always, autoupgrade)
### Video Play
* VLC 3.0.19 (latest always)
* X-plore (FireTV) 4.32 ($6) (almost dead, buggy as hell)

### Code Repository
* GitHub
* git 2.42.0.windows.2

### Design
* drawio v22.1.2 for flowcharting the bigger picture, all the different tasks, logging files found, downloaded, starting downloads, renaming, publishing, 
  pulling TMDB and IMDB metadata and loading and splitting json into columns, etc.
* Google Keep (less, hope to replace with actual app)
* CA ERwin Data Modeler 7.3.0.1666 (dead) (2008)

# Tools I'm Considering

* 

# Tools Will Not Be Using

* Visual Studio
* Microsoft SQL Server

# Tools Tried Using but Failed

* boost 1.83.0 (stacktrace)
* cygwin (breaks Qt minGW build if anywhere in path, though probably a partial install might work)
* MSYS2
* PGXN - extensions to postgres not installing on Windows.
    * ddlx PostgreSQL extension 0.27.0 (Oct 2023) "DDL eXtractor functions for PostgreSQL" on PGXN (failed to install)
* pip - installed packages, but then I didn't use, or couldn't.

# Tools Planning to Use

* WebUI API (part of qBitTorrent)
* FFmpeg 6.0 (if needed to extract video meta data like resolution)
* QT Test (when??)
* Kubuntu (another machine)

# Tools I Stopped Using

* MindManager 21.0.261 (ERDs work better for me for structural design)
* FileBot ($6) Bought. Fakes you out that you can use it for free, but it won't fix a name til you do buy. And the output is COMPLETELY UNCONFIGURABLE.

# Tools I may Need Someday

* (DOS cat) (not much)
