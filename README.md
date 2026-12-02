# CT127 Programming for Data Analysis

This repository holds the Python environment for the module. This will be updated constantly, please check for latest updates.

## What is in this repository

| Item | What it is |
| --- | --- |
| `pyproject.toml` | The list of Python packages this project uses |
| `uv.lock` | The exact versions that were installed from that list |
| `submissions/` | Homework you hand in. Lab work stays outside this folder |

Run the following commands in the terminal:

```bash
source .venv/bin/activate  # activates env in the terminal
uv pip list                # lists installed packages
```

## Notebooks

Open a `.ipynb` file. If it asks for a kernel, choose **Select Kernel**, then the `.venv` environment. Run a cell with Shift+Enter.

## Python packages

All packages in the environment are managed by `uv` and installed in `.venv`.

To add a package, run:

```bash
uv add <name>
```

The `uv` manager updates both `pyproject.toml` and `uv.lock` files and installs it. Then restart the notebook kernel to reflect changes.

See `uv` [documentation](https://docs.astral.sh/uv/guides/projects/).

## Start with your own repository

Create your own repository from this template before you start. Your work is saved there, and you use it to get new weeks.

1. On the template's GitHub page, click **Use this template**, then **Create a new repository**.
2. Choose the owner, enter a repository name and click **Create repository from template**.
3. Open your new repository, click **Code**, then copy the address under **HTTPS**.
4. In a terminal on your computer, clone it:

   ```bash
   git clone <address you copied>
   ```

5. Open the cloned folder in VS Code.

Commit and push your work to this repository as normal.

## Fetching new content

New lab files will be added to the template each week. Your repository does not receive them by itself, so download them with the steps below.

1. Open a terminal at the project's top folder.
2. Add the template as a second remote. Do this once:

   ```bash
   git remote add upstream https://github.com/APU-General/ct127.git
   ```

3. Download the new week. Change `w4` to the week you need:

   ```bash
   git fetch upstream
   git checkout upstream/main -- content/w4
   ```

The folder appears in `content/`. Your other files are not changed.

If step 2 says `remote upstream already exists`, skip it and run step 3.

To refresh a week folder you already have, run the `git checkout` line again. It replaces the files in that folder with the current versions, so copy any work you want to keep first.
