eXoDOS project, myabandonware

DOSBox, DOSBox-ECE, DOSBox-Staging, DOSBox-X

How to convert an eXoDOS game to a standalone (assuming you have the DOSBox variants all installed):

- decompress the game folder from the desired game's zip file in $EXODOS_ROOT/eXo/eXoDOS/

- take note of the name of the game's folder in that zip file... you'll need it in the next step:

- open then $EXODOS_ROOT/Content/!DOSMetadata.zip file and find the game folder name, and extract the dosbox.conf file to the same dir you have the game folder in

- open the dosbox.conf file, and at the bottom of the conf files, remove /eXoDOS from the file paths

- take note of the kind of dosbox.conf file it is: vanilla Dosbox, Dosbox-ECE, or DOSBox-Staging

- Extract supporting files (manuals, code wheels, etc) from $EXODOS_ROOT/Content/GameData/eXoDOS and make sure to check the Extras folder (it's like five subfolders deep) in addition to the Manuals folder. 

