- https://aistudio.google.com/
- https://aistudio.google.com/api-keys
- https://ai.google.dev/gemini-api/docs/speech-generation
  - voice name

- ElevemLabvs
- https://elevenlabs.io/
- https://elevenlabs.io/app/developers
- https://github.com/elevenlabs/elevenlabs-python
- https://elevenlabs.io/app/default-voices
  - voice id, not voice name


 ## Examples
 ### Google Gemini
 >> ./create_audio.py -o gemini devops-llm.txt 
   - uses default voice "Sadaltager"
   - very inexpensive
   - voices are ok, obviously AI generated

 ### ElevenLabs
 >> ./create_audio.py -v 2EiwWnXFnvU5JabPnv8n -o eleven -f speak11 devops-llm.txt
   - uses voice id "2EiwWnXFnvU5JabPnv8n" (Daniel)
   - way better voices
   - more expensive

### Bash

```bash
#!/bin/sh
./create_audio.py -o gemini -o gemini devops-llm.txt 
./create_audio.py -v 2EiwWnXFnvU5JabPnv8n -o eleven -f speak11 devops-llm.txt
```