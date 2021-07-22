# Variables

I recommend clicking on the link for each variable that is shown [like this](https://github.com/Cangey-Profile/lyss/wiki) for more info.

| Name | Description |
| --- | --- |
| `member` | The [member](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Member) that joined the server. |
| `guild` | [Guild](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Guild) the member joined. |
| `bot` | [ClientUser](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.ClientUser) of the bot. |
| `invite` | The [invite](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Invite) used to join the server. |

Example: `Example: Welcome {member.mention} to {guild.name}! They have used {invite.code} to join the server (invite created by {invite.inviter.name})`

# Embeds 

To have an embedded events announcer you have to send a special JSON representation of the embed.

1. You can use [this tool](https://embedbuilder.nadekobot.me/) to generate JSON representations.
2. Copy the JSON from the left and paste it into [hastebin](https://hastebin.cc/). Save it (Ctrl + S or the save button on the right)
3. Copy the URL and paste it into Discord.
4. Your final command would then be `welcomer #general https://hastebin.cc/theurl`.