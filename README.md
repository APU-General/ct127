# CT127 Programming for Data Analysis

This codespace holds the Python environment for the module. Lab files are added week by week.

## What is in this repository

| Item | What it is |
| --- | --- |
| `pyproject.toml` | The list of Python packages this codespace uses |
| `uv.lock` | The exact versions that were installed from that list |
| `submissions/` | Homework you hand in. Lab work stays outside this folder |

Hidden from the Explorer: `.devcontainer/` (how the codespace is built), `.vscode/` (editor settings), `.python-version` (Python 3.12) and `.gitignore`.

## Notebooks

Open a `.ipynb` file. If it asks for a kernel, choose **Select Kernel**, then the `.venv` environment. Run a cell with Shift+Enter.

## Python packages

The packages are managed by `uv` and installed in `.venv`. To add a package, run `uv add <name>` in a terminal. `uv` updates `pyproject.toml` and `uv.lock` and installs it. Then restart the notebook kernel.

## Terminal

Right-click a folder in the Explorer and choose **Open in Integrated Terminal**. Check that the prompt ends with that folder name before you run a command.
