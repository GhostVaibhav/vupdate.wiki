## Main things

The architecture consists of 5 main things -
1. `vupdate`
2. `vparse`
3. `vdownload`
4. `vconsolid`
5. `vpack`

We'll discuss them one by one.

### 1. `vupdate`

- This is the **main application** that we're primarily building. This automatically consists of `vparse`, `vdownload` and `vconsolid`.
- A schematic is shown below which shows the architecture of the actual application -
![image](https://github.com/GhostVaibhav/vupdate/assets/48472541/a731a4d6-6577-436b-a801-c9568c89aa5d)
- `vlib` will be explained further on the page.
- `vupdate` generates an executable, which is a standalone updater that can be used with any application. The invocation involves specifying a `config.json` which contains a key `server` specifying the file server to download from.
- In summary, `vupdate` is like the main logic application.

### 2. `vparse`

- This is a **module** that is **yet to be implemented**.
- It will consist of functions that will perform tasks related to parsing (like parsing the URL, parsing the file path, and getting its various properties, etc.).
- This module is still `under review` for implementation.

### 3. `vdownload`

- This is a **module** that handles the downloading of files and temporarily storing them.
- Primarily, the `curl` library is used here. `Filesystem` is also used extensively here.

### 4. `vconsolid`

- This is also a **module** that handles the relocation of files downloaded.
- Usually this is called in succession to `vdownload`.
- Its functionality heavily revolves around the usage of `filesystem`. Functions that involve tasks like moving files to certain directories, creating directories, etc. are performed in this module.

### 5. `vpack`

- This is a **standalone application** that is created for indexing the files on the server in a format known to the `vupdate` application.
- This application spits out a `filelist.json` file that is initially downloaded from the server for verification purposes.

## But, what is `vlib` then?

- `vlib` is also a work-in-progress library to the `vupdate` application. It would be available as a static or dynamic library for other applications to link to, extending the functionality and easing integration with other applications.
- It is still under review phase and is subject to completion till **20 Nov 2023**.

## What if I have more doubts regarding the project?

- The best way is to go through the implementation of the project files on your own. I'm pretty sure you can get through it with ease.
- If you still can't understand, you are always welcome to ping me through my website @ https://ghostvaibhav.codes. I will get back to you ASAP.