# Quiet Kill
A FolkPatch lua plugin that kills background user apps with one tap. Nothing runs automatically, nothing touches system apps. You press the button, it kills.

## Whitelist
Apps in the whitelist are skipped. Add packages two ways:

Config field- comma-separated in manager UI. Example: com.whatsapp, com.spotify.music

whitelist.txt- Add the package name manually in `/data/adb/plugins/quiet-kill/whitelist.txt` and list one package per line. Example:
com.whatsapp
com.spotify.music
