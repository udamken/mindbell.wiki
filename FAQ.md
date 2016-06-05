### Why doesn't MindBell ring periodically?

* Does it ring when you touch the bell?
* Did you activate the bell by the bell-on button or the first menu entry?
* Do you have any sort of power saver app running that prevents MindBell from working?

### Why does MindBell need permission "read phone status and identity"?

At first let me tell you that MindBell doesn't want to sniff anything out. Neither does MindBell send any information anywhere over the internet or whatsoever. BTW it does not have the permission to access the internet. In _Settings > Apps_ you can see or show all permissions that an app requests.

READ_PHONE_STATE (read phone status and identity) is needed to modify the bell in the notification bar when phone status changes (phone call, flight mode, muted), if requested in the settings. That means the bell in the notification is turned over during incoming or outgoing calls, flight mode or when the phone muted. Just to signal that you won't be disturbed by a ring while on the phone or asleep or meditating or whatever.

To be precise READ_PHONE_STATE is only needed to detect incoming or outgoing calls. Flight mode and muting the phone are signalled to MindBell without this permission. But IMHO turning over the bell when it is muted only makes sense when it's turned over in all those situations. It's a question of reliability of the notification.

### Why doesn't the notification bell turn over during incoming or outgoing calls?

Probably because you did not choose to mute the phone during phone calls or because you denied the permission READ_PHONE_STATE after installation.

### Why doesn't the notification bell turn over every time when muting/demuting?

MindBell doesn't get informed in time about muting/demuting when using oder enabling/disabling the new modes priority-only and do-not-disturb introduced in Lollipop and Marshmallow. There is an open issue for that. As a bypass: Opening and closing MindBell settings updates notification and turns over the bell.