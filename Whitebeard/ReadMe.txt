CREATING CUSTOM MEDIA FOR CUSTOM LORDS

1) Creating a CustomMedia folder for your Custom Lord

To create custom media files for your custom lords (videos, speech and text), you first need to navigate to the CustomMedia folder in your Stronghold Crusader Definitive Edition settings folder. To find the settings folder click on the Open Settings Folder button within the in-game Game Options panel. Within the CustomMedia folder you then need to create a new folder with the name that matches exactly your custom lord.

e.g. if you create a Custom Lord in the Castle and CPU Lord Editor and name it "Lord Firefly" you will need to create a folder within the CustomMedia folder called "Lord Firefly".


2) Creating custom media files

In the folder you have created you will need to place your media files. There will be 30 speech files, 4 videos files and 1 text file. See the file list at the end with an explanation of each file.

To help get started we have included a set of example files (from The Jewel) within the game files, which have the correct file names. To find these files: Within your Steam Library right click on Stronghold Crusader: Definitive Edition and go to the Manage menu and choose Browse Local Files. Now browse to "Stronghold Crusader Definitive Edition_Data\StreamingAssets\CustomMediaExample".

To test the custom media, you can copy the files inside CustomMediaExample folder into your CustomMedia folder for your lord. This will now give your lord custom videos, speech and text. If you have copied the example files correctly your lord will be using videos, speech and text belonging to The Jewel.

You can now create your own files using the same naming structure to customise your lord.

To change the text that displays alongside the speech, edit the "text.txt" file.  The lines in this txt file match the file names of the equivalent speech files.

There are also 4 video files: angry.webm, happy.webm, neutral.webm and sad.webm are in the .webm format. WebM is an open-source, royalty-free media file format maintained by Google that uses the VP8 video and Vorbis audio codecs. Instructions on how to encode your videos in this format are below.

You can then share these with other players however you wish. Note: the custom media will match to any lord with the identical name. e.g. if you have a lord you created called "Lord Firefly" and you also downloaded another lord called "Lord Firefly" from the Steam Workshop, the media files within "CustomMedia\Lord Firefly" will apply to both these lords.


3) Encoding custom media videos

a) Download the FFmpeg Essentials Build from https://www.ffmpeg.org/download.html#build-windows
b) Open the .7z file and copy the files within the ffmpeg folder to c:\ffmpeg (or another folder of your choosing).
c) Press Windows Key+R and type cmd. Press Enter. This will open a Command Prompt.
d) Run the following command (assuming your files are in mp4 format):

cd /d "C:\path_to_videos" & (if not exist output mkdir output) & for %i in (*.mp4) do "C:\ffmpeg\bin\ffmpeg.exe" -i "%i" -vf "scale=348:348:force_original_aspect_ratio=increase,crop=348:348" -c:v libvpx -qmin 0 -qmax 50 -crf 23 -b:v 2M -c:a libvorbis "C:\path_to_videos\output\%~ni.webm"

Customise these paths depending on where ffmpeg is installed and where your video files are located:

C:\path_to_videos - this is the path to your videos
C:\ffmpeg - this is the path to your ffmpeg files

The command line above will perform the following tasks:

- the videos are encoded using VP8 codec (libvpx)
- the videos are encoded using Vorbis codec (libvorbis)
- the videos are scaled to 348x348 size
- the videos are cropped if they are not square
- crf 23 (Constant Rate Factor) ensures the video is high quality
- qmin 0 and qmax 50 ensures the compression used stays within the recommended "quality window"
- b:v 2M ensures the video does not exceed an average bitrate of 2Mbps


4) Custom media files

Video files (348x348):

angry.webm - Angry response video
happy.webm - Happy response video
neutral.webm - neutral response video
sad.webm - sad response video


Speech files (including video that plays alongside the speech):

about2siege.wav - Message sent to allied player when the lord is about to siege an enemy - neutral.webm
add_player.wav - Played when lord is added to a game (custom skirmish lobby)
ally_need_help.wav - Asking an allied player for help because the lord is about to be attacked by an enemy - neutral.webm
angry_castle_damaged.wav - Angry reaction to their castle being damaged - sad.webm
angry_siege_lost.wav - Angry reaction to their siege army having to retreat because they lost the siege - angry.webm
boast_of_kill.wav - Boast to allied player after killing an enemy lord - happy.webm
cant_attack.wav - Unable to agree to allied player's attack request because the lord needs help themselves - sad.webm
cant_help.wav - Unable to agree to allied player's "Defend Me" request because the lord needs help themselves - sad.webm
congrats_on_kill.wav - Congratulations to allied player for killing an enemy lord - happy.webm
defeat.wav - Message sent to other players when they have been defeated - sad.webm
die_ally.wav - Message sent to allied player when the lord has been defeated - sad.webm
kick_player.wav - Played when lord is removed from a game (custom skirmish lobby)
kill_npc.wav - Victory message when the lord has defeated an enemy lord - neutral.webm
kill_player.wav - Victory message when the lord has defeated the player - angry.webm
nerv_pre_siege.wav - Message sent out when the lord is feeling nervous because you have a greater army than them - neutral.webm
nerv_weak.wav - Message sent out when the lord is feeling like they are losing - neutral.webm
not_sending_goods.wav - Refusing an allied player's request for goods - angry.webm
request_goods.wav - Requesting goods from an allied player - neutral.webm
sent_goods.wav - Message when goods are sent to an allied player - neutral.webm
taunt1.wav - Taunting the player - angry.webm
taunt2.wav - Taunting the player - angry.webm
taunt3.wav - Taunting the player - neutral.webm
taunt4.wav - Taunting the player - angry.webm
team_losing.wav - Message sent to allied players when team is losing - sad.webm
team_winning.wav - Message sent to allied players when team is winning - happy.webm
thank_goods.wav - Thanking an allied player for sending goods - happy.webm
victory_good.wav - Boasting about victory in a battle - happy.webm
victory_harass.wav - Boasting about successfully harassing an enemy - angry.webm
will_attack_enemy.wav - Agreeing to allied player's attack request - happy.webm
will_send_troops.wav - Agreeing to allied player's "Defend Me" request - neutral.webm
wont_attack.wav - Unable to agree to allied player's attack request because the lord does not have enough troops to help - sad.webm
wont_help.wav - Unable to agree to allied player's defend me request because the lord does not have enough troops to help - angry.webm


Text (speech) file:

text.txt - customisable text for each of the speech lines