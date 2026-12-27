
##Documentation commands:

man -- thorough built-in linux manual. provides info on what the command does, what options it has and much more.
tldr -- way shorter analogue of man with use case examples
apropos (man -k) -- look for a command that does certain thing (e.g apropos "network")

Commands that are built-in into shell (most frequently the commands that apply changes to the *shell programm itself*) might not have a man page. the manual for them is provided by shell built-in command -- help.
We can check whether the command is builtin via *type* command. (e.g. type export)
There's also *info* command that reads documentation stored in info format.

Linux has hierarchal file system structure. The default working directory for a user can be accessed via cd or cd ~ . The path to the default dir is /home/user

##Directory moving commands

cd -- change directory
mv -- move file/directory or rename file or directory (renaming a file using an already existing name inside the directory leads to the dest file being overwritten by source file. option -i asks you before overwriting and also mv -b creates a backup of overwritten file).
mkdir -- create an empty directory
touch -- create an empty file and update the file's timestamps.
rmdir -- delete an empty directory
rm -- delete a file (does not actually get rid of the data on the drive, but unlinks the file name from the space taken up by it, marking this space as free-to-overwrite).
rm -r -- recursively delete the directory and its contents
pwd -- print working directory
pushd -- create a stack of working directories, allowing you to keep the track and switch between them easily
popd -- move to the next dir in the stack and remove the current directory from the stack

You can change directories either using absolute or relative addressing. e.g. cd /var/log is an example of absolute addressing, moving you to the desired dir no matter your current working directory. cd / => cd var => cd log moves you to the same dir, but using relative addressing this time.
cd / moves you to the root directory.
cd ~ moves you to your user's default directory.
cd .. takes to the previous directory in the hierarchy.
cd - takes you to the previous directory you worked in.