# Intellij: Setting Up Remote Server
JetBrains Official Documentation: https://www.jetbrains.com/help/idea/2016.1/creating-a-remote-server-configuration.html

## Screenshots for using our server

With intelliJ open, go to Tools -> Deployment -> Configuration
[[Images/RemoteServer/1.png]]

Click the '+' in the top left to configure communication with new remote server.
Then fill out the dialog as you see in the screenshot below. [!Except the location of your key]
If you'd like the key, email me.
[[Images/RemoteServer/2.png]]
After it's all filled out, click 'Test Connection'. You should see the following.
Click Yes.
[[Images/RemoteServer/3.png]]
Click Ok.
[[Images/RemoteServer/4.png]]
Check if it worked....
[[Images/RemoteServer/5.png]]
You should now see the remote servers file structure in the left pane.
[[Images/RemoteServer/6.png]]
You can now create/edit/delete file on the remote server.

##To SSH into server
Tools -> Start SSH session
[[Images/RemoteServer/7.png]]

Select the server to SSH into...
[[Images/RemoteServer/8.png]]
You should now have a SSH console in the bottom pane.
[[Images/RemoteServer/9.png]]

