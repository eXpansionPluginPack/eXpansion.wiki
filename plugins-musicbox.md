## MusicBox Manager
Adding music to your server couldn't be easier!

1. Create new folder for musics to be added your trackmania server `c:\tm_music\`
2. Place music what you want to hear at server (.ogg files) to the folder
3. MusicBox manager can be found at `Tools/MusicBoxManager` folder at `expansion` base folder.
4. Run MusicBoxManager 
5. select `[File]` --> `[Import]` 
6. select your music folder for example `c:\tm_music`
7. edit file descriptions, if metadata is missing for the music files
8. select `[File]` --> `[Save]`
9. Upload your music folder to web provider (ftp, sftp, scp, whatever)
10. test that the music files and index.csv are accessible by visiting your uploaded music folder..
   (or see example of the files at [[http://reaby.kapsi.fi/ml/musictest]])
11. go to expansion settings at game either using chat commmand `/adm settings` or using menu
12. click force music tab and enter the music folder address to the input box example: `http://reaby.kapsi.fi/ml/musictest` and save
13. start musicbox plugin and skip map once

note:
in case you don't have windows or for some reason don't want to run musicmanager you can create the music index.csv file manually, see example at [[http://reaby.kapsi.fi/ml/musictest/index.csv]]

note 2:
You can edit easily the file with excel or openoffice calc