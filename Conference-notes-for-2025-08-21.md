XALT Zoom Mtg Aug. 21 at 15:00 UTC
- Q/A
- Bug Report: What to do if using FILE transport and HOME and/or USER are null?
- Changing Python3 <-> MySQL  interface to PyMySQL (3rd time the interface has changed)
- Switching to system call to get entropy means that UUID v7 can be supported on much older kernels. Discussed last meeting. (Frontera: 3.10)
- Testing shows that XALT can now safely be used in apptainer containers
  - Using containers allows XALT to be built with very old gcc \& libc.so
  - show examples
- Let's discuss the design choices.
  - Plan to force users to add **--with-containerSupport=yes/no**
  - This is to tell sites that XALT now supports apptainer containers
  - Saying **yes** will require an **apptainer** installation
  - Also root will be required to build XALT w/ container support.
  - Thought about using Charlie Cloud (no sudo) instead but it requires kernel > 4.4
  - Once installed XALT does **NOT** use a container, only when building.
  - XALT will use **apptainer** to build XALT library with ubuntu:16.04
  - This works with ubuntu:14.04 containers.
  - XALT needs gcc more modern than the one on 14.04
  - The generated libraries will be pull from container
  - Sites will assign  **APPTAINERENV_LD_PRELOAD** to **XALT_CONTAINER_LD_PRELOAD**
  - This new env. var points to **xalt/version/xalt_container_lib/lib64**
- At the meeting, someone brought up **podman** as an alternative to **apptainer**
  - **podman** does not require root to build a container.
- This is ready for testing in (of course) the testing branch.

## Next Meeting Sept. 18, 2025