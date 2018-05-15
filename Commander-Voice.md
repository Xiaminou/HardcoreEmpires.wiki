Commander Voice is a special voice added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol) that is only transmitted to your Commander.

In order to use this feature you have to bind a key to it. Navigate to your empires folder and to the cfg folder and edit autoexec.cfg with this:

`alias +voicerecord_comm "+voicerecord;+sc_voicerecord_comm"`   
`alias -voicerecord_comm "-voicerecord;-sc_voicerecord_comm"`   
`bind [KEY] "+voicerecord_comm"`   
Where "KEY" is a key on your keyboard, for special keys look [here](https://developer.valvesoftware.com/wiki/Bind).