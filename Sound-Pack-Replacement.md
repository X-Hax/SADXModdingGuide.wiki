To edit SADX sound files, you will need the [SA Tools](https://github.com/sonicretro/sa_tools) suite of tools to use **SADXsndSharp**. 

Then you have two possibilities:
1. Replace sounds in the tool, pack the mod back to `.DAT` and use [[regular file replacement|Basic-File-Replacement]] by putting it into `yourmodfolder\system\sounddata\se`.
2. **OR** create a Sound Pack to use uncompressed WAV files (slower load times.)

## Sound Packs
For the moment, contrary to music and voices, the Mod Loader only supports WAV files for Sound Effects.

1. Open the DAT archive in SADXsndSharp.
2. Click "File" -> "Export Sound Pack..."
3. Go to `yourmodfolder\system\sounddata\se` (create the subfolders if necessary). Make sure the name is the same as the DAT archive before saving.
4. You can now replace sounds directly in the folder. 

Nothing else to do, the Mod Loader uses the folder name and the `index.txt` in it to automatically replace the DAT archive when the game is launched.