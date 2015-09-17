## Getting Started - Chat I/O
So, you've got your references set up and you want to get coding. Well done! Here's where to start.

### The Server class
The `Server` class is the central class of AMCSAPI, and everything you do with this API revolves around it. Each instance represents a single Minecraft server. To get started, first we have to declare one.
```vb.net
Imports AMCSAPI
''Your class declaration here!
Public Class MyRandomMinecraftProject
    Dim WithEvents mc As New Server("localhost", 25565)
```
This will create a Server class called mc with the IP localhost on port 25565. So, what can we do with our new instance?

### Connecting to an actual server (chat)
```vb.net
Private Sub ConnectButton_Click(sender As System.Object, e As System.EventArgs) Handles ConnectButton.Click
    mc.authenticate("username/email", "password")
    mc.startChatConnection()
End Sub
```
The above snippet will do 2 things:  
1. Give AMCSAPI Minecraft account details (this only stores them. AMCSAPI won't authenticate until it's required.)  
2. Connect to the server and start receiving chat.

Okay, so you've got a connection up and running, the player has joined the server, and all seems to be going well. So how do you actually receive a message?
AMCSAPI gives you chat messages via an event, chatMessageReceived. This event works just the same as every other event, so this should all make sense:
```vb.net
Private Sub mc_chatMessageReceived(e As ChatReceivedEventArgs) Handles mc.chatMessageReceived
    MessageBox.Show(e.message) ''The chat message with all the colour codes removed.
    MessageBox.Show(e.messageRaw) ''The raw chat message.
End Sub
```
And there you have it! You're now receiving chat messages without hardcoding a single packet or redirecting a single console output. And sending a message is even simpler: once you have your chat connection running, just do this:
```vb.net
mc.sendChatMessage("Your text here")
```
Oh, and to stop your chat connection just run `stopChatConnection()`.

### Where to next?
Try reading through [this](https://github.com/QuarkTheAwesome/AMCSAPI/wiki/Server-List-Ping) article on getting the server list info.