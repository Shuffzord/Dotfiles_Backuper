backup_script.sh: This script creates a comprehensive backup of the user's environment. It performs the following
  actions:
   1. Exports lists of installed Pacman and AUR packages. Ignores the directories from exclude.txt
   2. Copies the ~/.config and ~/.local/share directories.
   3. Compresses all the backed-up files and package lists into a single timestamped .tar.gz archive in the home
      directory.

  restore_script.sh: This script restores the user's environment from a specified backup archive. It interactively
  guides the user through the following steps:
   1. Prompts the user for the path to the .tar.gz backup file.
   2. Asks for confirmation before overwriting the ~/.config and ~/.local/share directories.
   3. Asks for confirmation before reinstalling all Pacman packages from the backup list.
   4. Asks for confirmation before reinstalling all AUR packages (using yay) from the backup list.
<img width="650" height="152" alt="image" src="https://github.com/user-attachments/assets/1c7838cf-bc7f-4a71-af82-13900d83ef32" />
