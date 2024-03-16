## Debug Macros

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [Debug Macros](#debug-macros)
  - [Debugging using PDB](#debugging-using-pdb)
  - [Getting Started](#getting-started)
  - [Summary](#summary)
  - [See Also](#see-also)

<!-- /code_chunk_output -->


### Debugging using PDB

[pdb] is built into python. This makes it handy to access.

In you macro code simply set a break point using the `breakpoint()` method.


### Getting Started

#### Open Macro

Open the your macro up in VS Code Editor and set a break point.

A break point is set by calling `breakpoint()` in the code editor at the line you want to break at.

Example macro with `breakpoint()` set.

```python
def write_hello(*args) -> None:
    try:
        doc = WriteDoc.from_current_doc()
    except Exception as e:
        _ = MsgBox.msgbox(f"This method requires a Writer document.\n{e}")
        return
    breakpoint()
    cursor = doc.get_cursor()
    cursor.goto_end()
    al = Alignment().align_center
    ft = Font(size=36, u=True, b=True, color=StandardColor.GREEN_DARK2)
    cursor.append_para(text="Hello World!", styles=[ft, al])
 # ... other code
```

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

Import `ooodev_ex` from macro folder whereas `ooodev_ex` is the name of the macro file.

```python
>>> from macro import ooodev_ex
```

Run the macro with the breakpoint set. The console will stop at the breakpoint.

```python
>>> ooodev_ex.write_hello()
[6] > /workspace/libreoffice_python_app/macro/ooodev_ex.py(40)write_hello()
-> cursor = doc.get_cursor()
(Pdb++)
```

Optionally `sticky` can be turned on to see where the code is at in the editor.

`sticky` is a feature of [pdbpp] which is installed in the container.

```python
(Pdb++) sticky
```

This will give a display similar to the following.

![PDB Plus Plus Stick turned on](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/2d03822a-22b4-454f-bacc-baed13142f01)

#### Navigation

At the prompt you can type `n` to go to the next line.

```python
(Pdb++) n
```

![image](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/37bc576b-8fb4-48ee-b709-989576194713)

At the prompt you can type `c` to continue the code execution.

```python
(Pdb++) c
```

For more options you can type `help` at the prompt.

![image](https://github.com/Amourspirit/live-libreoffice-python/assets/4193389/cdbdc486-0c51-4056-9336-04b6d34bf29c)

There are many commands that can be used with [pdb]. See the [pdb] documentation for more information.

### Summary

This is a quick overview of how to use the built in debugger in python. There are many more features that can be used. See the [pdb] documentation for more information.

A better option is to [Debug Macros in Vs Code](./Debug-Macros-in-Vs-Code) in most cases.

### See Also

- [Debug Macros in Vs Code](./Debug-Macros-in-Vs-Code)
- [Console](./Console)
- [Linux Linking Paths for Development](https://python-ooo-dev-tools.readthedocs.io/en/latest/guide/virtual_env/linux_linking_paths.html)
- [pdb]
- [pdbpp]


[pdb]:https://docs.python.org/3.10/library/pdb.html
[pdbpp]:https://pypi.org/project/pdbpp/
