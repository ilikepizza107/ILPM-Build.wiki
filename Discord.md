### Changing the Discord Status
 To customize the "Playing" status for your build, first go to https://discord.com/developers/applications and create an app. Name it whatever you want to show up in Discord.

After that, the website give you an application ID. Copy that, and add this line to the rest of the Get-Content lines:

       -(Get-Content ${{ github.workspace }}\Ishiiruka\Source\Core\UICommon\DiscordPresence.cpp) -replace '622143930900807680', '943192319790833735' | Out-File -encoding ASCII ${{ github.workspace }}\Ishiiruka\Source\Core\UICommon\DiscordPresence.cpp

622143930900807680 Is the old P+ ID

943192319790833735 is the ID for the ILPM Build
 
 