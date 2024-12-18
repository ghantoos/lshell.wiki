Hello,

I think I have a specific use case since I don't find the info online after many hours of research and tries...

I have a user which is in a group. I have set allowed and forbidden characters for the group:

[default]
allowed         : ['exit','ping']

[grp:foo]
allowed         : + ['head']

##  a list of forbidden character or commands
forbidden       : [';', '&', '|','`','>','<', '$(', '${', '$', '..', '*', '?', 'lsudo', 'lpath', 'bg', 'clear', 'fg', 'jobs', 'cd', 'help', 'history']

[my_user]
allowed         : 'all'
prompt          : "%u@%h"

My issue is that "forbidden" is defined in the group section, which applies to the user as well since he's in the group. I can override the "allowed" directive, but can I also override the "forbidden" directive (like maybe "forbidden : []" or something similar) ?
I'm trying to find a way to pur the user ouside the group to solve this differently but so far it's not possible.

Do you have a solution or hints at least for me?

Thanks a lot!

Romain