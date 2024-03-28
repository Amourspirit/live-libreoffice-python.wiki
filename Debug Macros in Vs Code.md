## Debug Macros

<p align="center">
<img src="https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/18041899-4b7c-466b-ac30-a8dde6f7b753" alt="OooDev Logo" width="650" height="366">
</p>

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [Debug Macros](#debug-macros)
  - [Prerequisites](#prerequisites)
  - [Getting Started](#getting-started)
  - [Debug Macro](#debug-macro)
  - [Ending Session](#ending-session)
  - [Togging Debugger](#togging-debugger)
  - [Quick Start](#quick-start)
  - [Debug console](#debug-console)
  - [Trouble Shooting](#trouble-shooting)

<!-- /code_chunk_output -->



It is possible to debug LibreOffice macros in VS Code Using `debugpy` with  [Live LibreOffice Python](https://github.com/Amourspirit/live-libreoffice-python).

### Prerequisites

There is a python script in the `macro` folder.

`dbs.py` Python Script:

**NOTE:** `ooodev_ex` should be replaced with the name of the module that contains the macro that you want to debug.

```python
import importlib
import debugpy

debugpy.listen(8550)
debugpy.wait_for_client()  # blocks execution until client is attached
print("Debug Proceeding ...")

# replace ooodev_ex with the name of your module here
from macro import ooodev_ex as my_macro

def mod():
    return my_macro

def rl():
    importlib.reload(my_macro)

# make sure this is not run as macro in LibreOffice
g_exportedScripts = ()
```

This is the entry point for debugging. It will listen on port `8550` for a connection from VS Code.

The `dbs.py` script has several parts.

```python
import debugpy

debugpy.listen(8550)
debugpy.wait_for_client()  # blocks execution until client is attached
# ...
```

This above section is what allows VS Code to connect to the script. Note that the port, `8550`, is the same a found in the `launch.json` file.


```python
from macro import ooodev_ex as my_macro
```

This above section import the current module being debugged `ooodev_ex` should be the name of the module that contains the macro that you want to debug.

```python
def mod():
    return my_macro

def rl():
    importlib.reload(my_macro)
```

The `mod()` method gives an easy way to get access to your macro module during debug.

Example:
```python
from macro import dbs
mod = dbs.mod()
mod.say_hello()
```

The `rl()` method is for convenience to reload your module without having to reload the console.

After making changes to your module:
```python
dbs.rl() # reload module
```


### Getting Started

#### Open Macro
Open the your macro up in VS Code Editor and set a break point.

A break point is set by left clicking on the in the code editor to the left of the line number.

![Set Break point](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/76ca55b5-c993-43b1-a1e1-0681f83aef40)

#### Load Office Program

First start VS Browser. This can be done by click on VS Browser in the lower right corner of Vs Code.

![Start VS Browser](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/5096a758-5306-4197-92c4-47240cec08b3)

The opened window will look something the following.

![VS Browser Loaded for Localhost with LibreOffice Start Toolbar](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/990e2ff3-e4e7-4578-b840-b070318c94ab)

Next, click a button to open a LibreOffice Program, Writer in this case.

![LibreOffice Toolbar with mouse over Writer button](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/b3e0ca34-1615-4783-b6e3-8e88c8564bd7)

This will start the app in the browser window.

![LibreOffice running in Web Browser Window](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/b6489f03-fee0-4056-a2f9-219259a48267)

**Note:**

When running in Codespace (remote Development Container) the URL to connect to LibreOffice will be different.

To get Remote address:

Find the Forward address in the PORTS of VS Code. Copy the address that for port `3002` and paste it into the browser window.

![Getting Port url from VS Code Ports](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/fd459a42-08d3-43a6-bf83-bce10ce7fac2)

Remote URL Connection.

![LibreOffice running in Remote Connection Web Browser](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/211eaf15-b6ad-49c6-983c-fa69f0491975)


#### Load Console

Load the console built into `Live LibreOffice Python` .
In the terminal:

```bash
console
```

This will start a specially configure python console.

![Console started in VS Code Terminal](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/b62ccfb4-2dfc-481e-aad2-c5e54da38b40)

See Also: [Console](./Console)

#### Import

Import `dbs` from macro folder. This will prime the macro for debugging.

Remember the `wait_for_client()` call. When `dbs` is imported it will wait for VS Code to connect before continuing.

```python
import debugpy

debugpy.listen(8550)
debugpy.wait_for_client()  # blocks execution until client is attached
# ...
```

Run the import line:

```python
>>> from macro import dbs
```

![Console From macro import dbs](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/f23dabca-f58f-468b-a54f-2044a344638a)

Click the Run and Debug button in Vs Code.

![VS Code Run and Debug Button](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/4b1246df-3248-4e97-a602-8c5856b16430)

Select the `Macro Attach` option.

![Run and Debug Config Option Macro Attach](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/ac137fb2-6a30-49e8-a152-7d25a6e73420)

Click the Start Debugging button or pres the `F5` key.

![Start Debugging Button](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/1b7c2d9c-50a0-4447-8cec-9ffcf9300651)

This will attach Vs Code debugger to the `dbs` module.

The VS Code toolbar will pop up.

![Vs Code Debug Toolbar](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/4398f120-0b86-448d-803b-15baa3df15b0)

### Debug Macro

Okay, now that the debugger is attached the macro can be invoked from the command line.

Get access to your macro module.

```python
>>> mod = dbs.mod()
```

Remember in `dbs.py` we set:

```python
from macro import ooodev_ex as my_macro

def mod():
    return my_macro
```

So `mod` will now be an instance of your macro module, `ooodev_ex` in this case.
Alternatively we could just use `from macro import ooodev_ex` and use `ooodev_ex`  instead of `mod`; However, now each time a change is made to the `ooodev_ex` module the console and debugging session would need to be restarted to pick up the changes.

By using the `mod = dbs.mod()` we can make changes without restarting the console and debugging session.

After changing you macro module call:

```python
>>> dbs.rl()
```

This will re-import the module and your changes will be reflected.

### Ending Session

To end the session type `exit()` in the terminal window.
This will terminate the python session and stop Vs Code Debugging session.

![Console after exit is entered on the command line](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/696568e0-69cb-4b94-b204-20377d905e70)

### Togging Debugger

The debugger can be turned on and off while the `dbs` script is running.
To turn off debugging use `Shift + F5`  keys or the toolbar.

![disconnect debugger](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/485c313f-9eb9-40b0-b2ca-7469b38e5e30)

To turn on use `F5` key.

### Quick Start

Once the above steps have been taken set the debug configuration starting new sessions is quicker.

With LibreOffice running in browser.
 - start console by typing `console` in the terminal
 - run the import `from macro import dbs`
 - Press the `F5` key to instruct Code to attach to the debug instance.
 - Import your module via `mod = dbs.mod()`, `mod` can be any var name of your choosing.

### Debug console

After a break point has been hit you can use the debug console to interact with the code.

![Debug Console](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/59ecc923-8637-4327-8b5d-72fb0d4b502d)

You can interact with the current state of code by typing in the debug console.
The result above is from typing `ft` into the debug console when the code was run to line `44`.

### Trouble Shooting

If you see the following error:
```
RuntimeError: Can't listen for client connections: [Errno 98] Address in use
```

This usually means there is another console session running in the background.

The solution is, exit the current console

```python
exit()
```

Running the `jobs` command will show other running jobs.

```bash
(libreoffice python template-py3.11) root ➜ /workspace/libreoffice_python_app (develop) 
$ jobs
[1]+  Stopped                 console
```

Run the `fg` command with the job number to enter back into the process. You may have to press `enter` after `console` appears to get back the `>>>` prompt.
At the `>>>` prompt type `exit()`, this will end the session. Now starting a new session should work.

```bash
$ fg 1
console

>>> exit()
```

### See Also

- [Console](./Console)
- [Debug Macros in Terminal](./Debug-Macros-in-Terminal)
- [Linux Linking Paths for Development](https://python-ooo-dev-tools.readthedocs.io/en/latest/guide/virtual_env/linux_linking_paths.html)
- [Guide on embedding python macros in a LibreOffice Document](https://python-ooo-dev-tools.readthedocs.io/en/latest/guide/embed_python.html)
