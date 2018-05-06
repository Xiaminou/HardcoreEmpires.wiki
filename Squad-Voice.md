Squad Voice is a special voice added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol) that is only transmitted to members of your squad.

In order to use this feature you have to bind a key to it. Navigate to your empires folder and to the cfg folder and edit autoexec.cfg with this:

`alias +voicerecord_squad "+voicerecord;+sc_voicerecord_squad"`   
`alias -voicerecord_squad "-voicerecord;-sc_voicerecord_squad"`   
`bind "KEY" "+voicerecord_squad"`   
Where "KEY" is a key on your keyboard, for special keys look [here](https://developer.valvesoftware.com/wiki/Bind).