* Non-binaries
  * Non-binaries <=1 MB are tracked with vanilla git
  * Non-binaries >1MB and <=10MB are tracked with git-lfs
  * Non-binaries >10MB are not tracked
* Binaries
  * Binaries are never tracked by vanilla git.
  * Binaries <=10MB are tracked with git-lfs.
  * Binaries >10MB are not tracked.
