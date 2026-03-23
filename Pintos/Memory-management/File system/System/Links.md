---
tags:
  - Pintos/Memory/FileSystem
  - Pintos
  - Pintos/Memory
---
A link is a reference to a file in a file system, allowing multiple directory entries to point to the same file or data. This makes it possible to access a file from different locations without duplicating its contents.
There are two types:
- Hard links
	- Direct pointer (block address) to a directory or file, both the original file and hard link are indistinguishable
	- The file is not deleted until all hard links are removed
	- Cannot span partition boundaries
- Soft links (symbolic links)
	- Special file that contains a path to another file
	- Still valid if file moves on disk
	- If the original file is deleted, the symlink becomes broken (dangling link).
	- Not as efficient as hard links (one extra block read)

![[Pasted image 20260323102753.png|400]]