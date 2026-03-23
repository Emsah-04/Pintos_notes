---
tags:
  - Pintos/Memory/FileSystem
  - Pintos/Memory
  - Pintos
---
The file abstraction is provided by the OS and is the smallest allotment of secondary storage known
to the user. Every file has metadata (attributes), for example name, date of creation, protection info,
etc which is stored in the File Control Block (FCB).
Files in a system are organized in directories. A collection of nodes containing information about all
files. Both the directory structure and the files reside on disk.

- Provided by the OS
- Smallest allotment of secondary storage known to the user
	- Typically, contiguous logical address space
- Organized in a directory of files
- Has
	- Attributes (Name, id, size, …)
	- API (operations on files and directories)

#### Meta data
- File attributes – name, date of creation, protection info, ...
- Such information about files (i.e., meta-data) is kept in a directory structure, which is maintained on the disk.
- Stored in a [[File Control Block (FCB)]] data structure for each file