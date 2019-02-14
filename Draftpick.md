**[Draftpick](https://git.empiresmod.com/sourcemod/DraftPick)** is a [SourceMod](https://www.sourcemod.net/) plugin by **Mikleo**, it adds commands to help run organized events called [Drafts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Drafts).

***


**Admin [Chat Commands](https://github.com/Xiaminou/HardcoreEmpires/wiki/Chat-Commands):**
* [`setcaptain`](https://github.com/Xiaminou/HardcoreEmpires/wiki/setcaptain)
* [`removecaptain`](https://github.com/Xiaminou/HardcoreEmpires/wiki/removecaptain)
* [`leavecaptain`](https://github.com/Xiaminou/HardcoreEmpires/wiki/leavecaptain)
* [`setteam`](https://github.com/Xiaminou/HardcoreEmpires/wiki/setteam)
* [`reloadteams`](https://github.com/Xiaminou/HardcoreEmpires/wiki/reloadteams)
* [`swapteams`](https://github.com/Xiaminou/HardcoreEmpires/wiki/swapteams)
* [`loadteams`](https://github.com/Xiaminou/HardcoreEmpires/wiki/loadteams)
* [`saveteams`](https://github.com/Xiaminou/HardcoreEmpires/wiki/saveteams)
* [`autopick`](https://github.com/Xiaminou/HardcoreEmpires/wiki/autopick)
* `sm_autobalance`
* [`draft`](https://github.com/Xiaminou/HardcoreEmpires/wiki/draft)
* [`squaddraft`](https://github.com/Xiaminou/HardcoreEmpires/wiki/squaddraft)
* [`autodraft`](https://github.com/Xiaminou/HardcoreEmpires/wiki/autodraft)
* [`autosquaddraft`](https://github.com/Xiaminou/HardcoreEmpires/wiki/autosquaddraft)
* [`rankedmatch`](https://github.com/Xiaminou/HardcoreEmpires/wiki/rankedmatch)
* [`squadlimit`](https://github.com/Xiaminou/HardcoreEmpires/wiki/squadlimit)
* `sm_restartdraft`
* [`pausedraft`](https://github.com/Xiaminou/HardcoreEmpires/wiki/pausedraft)
* [`resumedraft`](https://github.com/Xiaminou/HardcoreEmpires/wiki/resumedraft)
* [`drafttime`](https://github.com/Xiaminou/HardcoreEmpires/wiki/drafttime)
* [`teambalance`](https://github.com/Xiaminou/HardcoreEmpires/wiki/teambalance)
* [`reloaddraftmusic`](https://github.com/Xiaminou/HardcoreEmpires/wiki/reloaddraftmusic)


***


**Client [Chat Commands](https://github.com/Xiaminou/HardcoreEmpires/wiki/Chat-Commands):**
* `sm_rmi`
* `sm_pick`
* `sm_dmusic`

***
**Changelog:**

Visit [Draftpick's gitlab page](https://git.empiresmod.com/sourcemod/DraftPick) for a comprehensive list of changes.

**May 27th 2018:**
  * [Various bug fixes](https://git.empiresmod.com/sourcemod/DraftPick/commit/86a1d86eca04523123e715705febd21571a7435f). (**Mikleo**)
    * Fixes no longer being squadleader after you've been assigned to a team during a draft.
  * [Added a command to balance teams after the draft has ended](https://git.empiresmod.com/sourcemod/DraftPick/commit/86a1d86eca04523123e715705febd21571a7435f). (**Mikleo**)
    * see [`teambalance`](https://github.com/Xiaminou/HardcoreEmpires/wiki/teambalance).
  * [Various bug fixes](https://git.empiresmod.com/sourcemod/DraftPick/commit/ce7e24559b70836950a6e7bffed8a0ec848e5972). (**Mikleo**)
  * [Various bug fixes](https://git.empiresmod.com/sourcemod/DraftPick/commit/4702401798ba66c2e1595c9a60a046f66b173b91). (**Mikleo**)
    * Make sure the Commander does not get switched by [`teambalance`](https://github.com/Xiaminou/HardcoreEmpires/wiki/teambalance).