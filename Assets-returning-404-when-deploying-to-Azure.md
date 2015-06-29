Hi there, 

I'm trying to get a basic setup running with IdentityManager and MembershipReboot.
It's working fine on my local machine but when I deploy to an Azure WebApp it fails to load.
Checking the HTML content of the main page it's bringing up the main HTML but the other assets (eg. Content.Bundle.min.css and Scripts.Bundle.js) are returning 404.
I've tried to stick as close as possible to the GitHub samples so I have set runAllManagedModulesForAllRequests="true" in my config file, but still no joy.
I'm using HostSecurityConfiguration rather than LocalHostSecurityConfiguration as I thought that could be the issue, would a misconfigured HostSecurityConfiguration result in this kind of error perhaps?
I'm on the latest versions of both IdentityManager and IdentityManager.MembershipReboot

Any help would be appreciated...