This code contains useful libraries that are expected to be used and maintained by different researchers and students at [University of Twente](https://www.utwente.nl/en/). If you would like to collaborate on the development of this or any projects of the [Brains Research Group](https://www.utwente.nl/en/brains/), you will be required to create a GitHub account. GitHub is based on the Git distributed version control system, if you are not familiar with Git, you can have a look at their [documentation](https://git-scm.com/).  If Git commands feel daunting, you are also welcome to use the graphical user interface provided by [GitHub Desktop](https://desktop.github.com/).

The development will follow the Github fork-and-pull workflow. You can have a look at how it works [here](https://reflectoring.io/github-fork-and-pull/).  Feel free to create your own fork of the repository. Make sure you [set this repository as upstream](https://help.github.com/en/articles/configuring-a-remote-for-a-fork), in order to be able to pull the latest changes of this repository to your own fork by [syncing](https://help.github.com/en/articles/syncing-a-fork). Pull requests on the original project will be accepted after maintainers have revised them. The code in this repository follows the [PEP8](https://www.python.org/dev/peps/pep-0008/) python coding style guide. Please make sure that your own fork is synced with this repository, and that it respects the PEP8 coding style.


## Development environment

We recommend you to use the open-source development environment of [Visual Studio Code](https://code.visualstudio.com/download) for python, which can be installed following the official [guide](https://code.visualstudio.com/docs/setup/setup-overview). For Ubuntu users, it is recommended to be installed using snap: ````sudo snap install --classic code````.

This project follows PEP8 formatting and the NumPy style of documentation. In order to follow these, we recommend you to use some packages and extensions. The formatter YAPF makes sure the code follows almost all PEP8 formatting rules. Any problems not fixed by YAPF will be detected by the linter flake8 and can be fixed manually. Flake8 also serves as a good general linter. Additionally, mypy can be used to detect typing issues. Finally, a docstring generator helps with putting the documentation in the right format.

Here are the steps for making these packages work:

 * Open your conda terminal and activate the environment (if you do not have it activated already):  ````conda activate bspy-instr````
 * Install the packages from pip:
   * ````pip install yapf==0.31.0````
    * ````pip install flake8==3.9.1````
    * ````pip install mypy==0.812````
 * From the same terminal, Open Visual Studio Code with the command: ````code````
 * Go to the extensions marketplace (Ctrl+Shift+X)
 * Install the following extensions:
   * Python (Microsoft)
    * Python Docstring Generator (Nils Werner)
 * On Visual Studio Code, press Ctrl+Shift+P and write "Open Settings (JSON)". The configuration file should have the following settings:

````
{
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": false,
    "python.linting.mypyEnabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.flake8Args": [
        "--max-line-length=120",
        "--ignore=W503,W504,E126",
    ],
    "editor.formatOnSave": true,
    "python.formatting.provider": "yapf",
    "autoDocstring.docstringFormat": "numpy"
}
````

In order to add these args, click on the configurations (gear icon on the bottom left of visual studio), and then click on settings. You can find "flake8" on the search bar and click on "add item", under the "Flake8 Args" section. Add each line individually.

These rules have been disabled because they go against the PEP8 recommended style. More info [here](https://www.flake8rules.com/rules/W503.html).