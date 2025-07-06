# Installing Persepolis on [FreeBSD](https://www.freebsd.org) and [GhostBSD](https://www.ghostbsd.org/)
## Install dependencies
To install Persepolis you need to install this Python3 packages:  
`requests` , `pysocks`, `urllib3`, `setproctitle`, `psutil`, `yt-dlp` , `PySide6`  
You can easily find them in freebsd repository with `package search` command. As you know, the names of these packages change based on the version of Python in the FreeBSD repositories. Always install the latest version.  
At the time of writing, the names of these packages are as follows:  
`py311-requests`, `py311-pysocks`, `py311-urllib3`, `py311-setproctitle`, `py311-psutil`, `py311-yt-dlp`, `py311-pyside6`  

In the next step, you need to install meson and ffmpeg. To make Persepolis more compatible with your desktop, it is highly recommended that you also install the breeze package.