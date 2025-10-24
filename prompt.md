@audio_utils.py @powerpoint/convert-notes.py   create a new python program 
it takes areguments:
- required: file name of text file to be converted
- optional: voice name to use for TTS
- optional: directory to save the output MP3 files

This program will be similar to powerpoint/convert-notes.py however it takes a single text file in any format and converts it to a single MP3 audio file. 

put the new python program in the top level directory. name it "create_audio.py"


@create_audio.py modify create_audio.py to have a third optional command line argument: the text to speech function to be used. there are two possible values: "speak" or "speak11". the default is "speak".