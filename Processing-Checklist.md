# MASC images & data -> Snowflake Database

## Pre-reqs:
Cloned https://github.com/mrfrodo24/ea-masclab.git
Camera Field of Views: https://sites.google.com/a/ncsu.edu/cloudprecippatterns2/Home/masc-resource-page
Documentation of processing parameters: https://github.com/mrfrodo24/ea-masclab/blob/master/docs/USER_SETTINGS.md

1. Download raw MASC data
	- Hourly folders, general structure is `prefix_yyyy.mm.dd_Hr_HH`
	- Put into a new directory 
		- For SBU, /home/disk/molari2/SBU_MASC_Data/backup/sbu/MASC1/
		- For ASU, /home/disk/molari2/appstate/masc/
2. Organize into preferred directory hierarchy
	- See organize_masc_dirs.sh in /home/disk/ivanova2/spencerwork
	- Copy this bash script into the directory where all the hourly folders are
	- Change the first two values in the script to match the directory and year being processed
	- End up with a directory hierarchy of month/day/hour
3. Start a screen on molari or ivanova 
	(`screen -S <some_name_here>`), 
	shortcut to detch (Ctrl+A+D), 
	command to reattach (screen -R <screen_name>),
	to terminate an attached session (exit)
4. cd to directory where ea-masclab is cloned
5. start matlab
6. ```>> ea_interactive_masclab```
7. Define the parameters
8. Run Scan & Crop
9. Run modules
10. Export directory stats
11. Remote desktop or connect w/TeamViewer to Ferenginar (`152.1.31.90`) (ask Matt Miller or Spencer Rhodes for credentials).
12. Open the MASC SDB Server app (pick the last modified directory of MASC_DS_FireDAC_Server under `C:\Users\seyuter\Documents\SQLfromDPH\`; e.g. `MASC_DS_FireDAC_Server_20180703` and then run the `.exe` inside).
13. Next copy over the text files.
    - Should be in `C:\Users\seyuter\Documents\SQLfromDPH\Data\masc` (data text files need to go here, under the correct site / camera)
14. Once text files are copied over, click "Load New Data" in the Server app. (if it gives an error, try unchecking and re-checking the Connect Data checkbox in the bottom left).  You should see lots of green boxes in the CodeSite Viewer as it processes the data from the text files into the database.
15. Cropped images need to go in `C:\ferenginar` (organized by site, camera, then year, month (MM) etc)
    - When creating a new site, simply copy images over from the server using WinSCP.  If you're adding/updating images to a new site, might just want to delete the year folder of images and replace them all.  Merging files in the same directories can be done with a tool like WinMerge, but it's not very user-friendly.

If you need to login to the MySQL Database, ask Matt Miller or Spencer Rhodes for credentials.
