# Project Name

Replace Strings in Files and Filenames - A Python Script

## Description

This Python script replaces a given string with another string recursively in all file contents and file names within a directory.

## How it works

1. The replace_file_name function takes a file path, an old string, and a new string as arguments. It uses os.path.dirname and os.path.basename to separate the directory path and the file name from the file path. It then replaces the old string with the new string in the file name using the replace method, and creates a new file path by joining the modified file name with the original directory path using os.path.join. Finally, it renames the file using os.rename.

2. The replace_in_directory function now calls replace_file_name on each file in addition to calling replace_string_in_file, so that both file contents and file names are modified.

3. To use the script, call replace_in_directory with the directory path, the old string to replace, and the new string to replace it with.

**Note that this script will modify the contents and names of all files and directories in the specified directory tree, so use with caution! It's a good idea to make a backup of the directory before running the script.**

## Installation

1. Clone the repository or download the script file.
2. Install Python 3.x or later if not already installed.
3. Install any necessary Python packages by running `pip install -r requirements.txt`.

## Usage

1. Open the terminal or command prompt.
2. Navigate to the directory containing the script.
3. Run the script using the command `python replace_strings.py <directory_path> <old_string> <new_string>`.

Replace `<directory_path>` with the path to the directory containing the files to be modified.
Replace `<old_string>` with the string to be replaced.
Replace `<new_string>` with the string to replace it with.

Note: The script will modify the contents and names of all files and directories in the specified directory tree, so use with caution! It's a good idea to make a backup of the directory before running the script.

## Examples

Replace all occurrences of the string "old" with "new" recursively in the current directory:


