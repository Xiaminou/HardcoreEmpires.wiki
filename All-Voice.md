All Voice is a special voice added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol) that is transmitted to everyone. It is only available for admins.

In order to use this feature you have to bind a key to it. Navigate to your empires folder and to the cfg folder and edit autoexec.cfg with this:

`alias +voicerecord_all "+voicerecord;+sc_voicerecord_all"`   
`alias -voicerecord_all "-voicerecord;-sc_voicerecord_all"`   
`bind [KEY] "+voicerecord_all"`   
Where "KEY" is a key on your keyboard, for special keys look [here](https://developer.valvesoftware.com/wiki/Bind).