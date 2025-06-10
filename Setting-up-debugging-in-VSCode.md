To set up debugging in VSCode, we need:

- To install `debugpy` in the Uyuni container.
- To configure VSCode's file mapping (mapping files on local system to files on the remote system).
- To modify the Python script we want to debug.

> [!IMPORTANT]
> In this document, we are modifying the Uyuni server container's ephemeral filesystem layer.
> Reprovisioning the container undoes the modifications.

# Installing Debugpy

First, ssh to your server and execute `mgrctl term` to gain access to the container.

The easiest way to install `debugpy` is to use zypper:

```
zypper in python3-debugpy
```

However, frequently, this is not possible, e.g. the server container has no access to external repositories that have the `python3-debugpy` package. In that case, we can use `pip` in a virtual environment to install debugpy:

```shell
# Create a new virtual environment
python3 -m venv venv
# Install debugpy into the venv
venv/bin/pip install debugpy
# Move the debugpy from the venv into the system's site packages
cp -r venv/lib/python3.6/site-packages/debugpy* /usr/lib/python3.6/site-packages/
# Verify you can import debugpy from python
python3 -c 'import debugpy' && echo "success"
```

> [!IMPORTANT]
> If you are debugging the Salt Bundle, you can use `pip` directly from the bundle.
> For example, `/usr/lib/venv-salt-minion/bin/pip install debugpy`.
> After that, you can verify the debugpy import by executing `/usr/lib/venv-salt-minion/bin/python3 -c 'import debugpy' && echo "success"`.
