Advanced options can be configured by adding files to the working directory. These options are not intended for the majority of usecases.

* If `nosteam.txt` is present in the working directory, Steam integration will be disabled.
* If `manifest.json` is present in the working directory and is a valid manifest, it will be preferred over fetching from this GitHub.
* If `voicedl.txt` is present in the working directory and contains a valid value, a download method for voice files can be forced.
  * `direct` forces usage of direct downloads. This is the default behaviour and is usually the fastest as it downloads from CDN available links. 
  * `mega` forces downloads from MEGA. The links used are the same as the ones linked to in the PC Gaming Wiki guides for the *Sky* trilogy. Because of bandwidth limits, forcing `mega` often means that voice patches for all three games can not be installed within the same session.
  * `torrent` forces downloads from the Internet Archive webseed torrents. This is the slowest method but most reliable and resilient.
    * The torrent format is of a single torrent of 7z files with voice files contained in the `ogg/` folder. The name of the 7z file for each game is the formatted `asset` in the manifest, and only that file will be downloaded.