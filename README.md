# Git Create

Git plugin script to initialize a directory with readme.md and a license.

## Getting Started



### Prerequisites

Intended for use on a linux system with bash. Not tested on windows.

### Installing

Copy git-create file to your bin folder and make sure it is executable.
Copy templates folder to your bin folder.

Open the terminal in the directory you want to initialize as a git directory,
and run the command `git create`.

Takes the following optional parameters:
* `<path>` Create the repository there, absolute or relative, making the directory if needed (prompted for if not given; Enter uses the current directory)
* `-l <license>` Use defined license
* `-r <path-to-remote>` Add a remote origin
* `-f` Force overwrite license
* `-h` Show usage options
* `-v` Display version

If no remote is given and the [GitHub CLI](https://cli.github.com/) (`gh`) is installed and logged in,
it offers to create the repository on GitHub (owner and visibility prompted, private by default) and adds it as `origin`.
Otherwise, or if you decline, it asks for a GitHub user to build the remote URL from.

To add a license, save it as a plain text file in the [templates](templates/) directory.

The [readme](templates/readme) template can be edited as you wish. {license} will be automatically replaced by the name of the license file.

## Authors

* **Joe Rothrock** - *Initial work* - [akmjoe](https://github.com/akmjoe)

## License

This project is licensed under the GPL License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Thanks to [PurpleBooth](https://gist.github.com/PurpleBooth) for the readme template

