⚠️ NOTE: This wiki is no longer maintained. Go to [the VARGRAM documentation website](https://pgcbioinfo.github.io/vargram/) for installation instructions and tutorials.

## 🧬 Installing VARGRAM

Make sure that you have 🐍Python version ≥ 3.11 installed. Navigate to your terminal emulator (Terminal on Mac and Command Prompt on Windows) and determine the current version on the command line by entering `python --version`. If you do not have Python installed, you may [download Python with Anaconda](https://anaconda.com/download). 

As an optional step, you may create a virtual environment, which is essentially an isolated folder structure, where you will install VARGRAM. In this way, you can avoid running into package dependency conflicts. If you downloaded the Anaconda distribution, you may create an environment called, say, `myvargram` with Python version 3.12 using `conda`:
```
conda create --name myvargram python=3.12
```
To access this environment, simply run `conda activate myvargram`. On the command line, you should see `(myvargram)` before your username, indicating that you are in the `myvargram` environment. To exit the environment, run `conda deactivate`.

In your created environment, VARGRAM can be installed using [pip](https://pip.pypa.io/en/stable/):
```
pip install --pre vargram
```
The `--pre` flag is necessary as the latest available version is a pre-release (although it is already perfectly usable). (`pip` should already be installed when you create an environment as above.)

## 🖥️ Installing Nextclade

[Nextclade](https://clades.nextstrain.org/) is an open-source tool that performs several tasks including sequence alignment, translation, mutation calling, phylogenetic placement, and more. It has a web app version and a CLI tool. VARGRAM uses [Nextclade CLI](https://docs.nextstrain.org/projects/nextclade/en/stable/user/nextclade-cli/index.html) for alignment and mutation calling, capturing its [analysis output file](https://docs.nextstrain.org/projects/nextclade/en/stable/user/output-files/04-results-tsv.html).

To install Nextclade CLI, run the necessary command from [the Nextclade tutorial](https://docs.nextstrain.org/projects/nextclade/en/stable/user/nextclade-cli/installation/standalone.html) based on your OS. The commands download the latest Nextclade CLI version from GitHub, renames the Nextclade file to `nextclade` and makes it executable.

Finally, Nextclade has to be added to the path.

## 🛣️ Add an executable to the path

The 🛣️path is a list of directories of executables. On macOS or Linux, you can view the path by typing `echo $PATH`. On Windows, type `echo %PATH%`. If our Nextclade executable is added to the path, then Nextclade CLI commands can be run anywhere.

### 🐧 Linux & 🍎 macOS
1. Determine whether you are using `zsh` or `bash`. Type `echo $SHELL` to know. 
2. Run `echo 'export PATH="$PATH:/path/to/your/nextclade/directory/"' >> ~/.zshrc` if you are using `zsh` or `echo 'export PATH="$PATH:/path/to/your/nextclade/directory/"' >> ~/.bashrc` if you are using `bash`.
3. Run `source ~/.zshrc` for `zsh` or `source ~/.bashrc` for `bash`.
4. To verify, run `echo $PATH` and you should see the directory of your Nextclade executable. 

### 🪟 Windows
1. Open the Settings app.
2. Navigate to `System > About > Advanced system settings`.
3. Click on `Environment Variables`.
4. In the "System variables" section, select `Path` and click on `Edit`.
5. Click on `New` and then type or paste the path of the directory containing the Nextclade executable.
6. Click `OK` to close the pop-up windows.
7. To verify, open the Command Prompt and run `echo %PATH%` and you should see the directory of the Nextclade executable.