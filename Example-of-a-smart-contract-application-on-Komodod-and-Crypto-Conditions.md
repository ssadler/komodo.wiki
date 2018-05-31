_Note: This is more of an explanation of why it won't work than anything else, unfortunately_.

1. Download komodod software, get it building locally (OK).
1. Create your application as a new module within komodod, building directly inside of the komodod codebase (way too harsh a programming experience, forget it basically) [0].
1. Test your application, build your frontend and client software.
1. Find the notaries and convince them to run your application (There is no protocol for this! The notaries don't know who you are or why they should run your application and contact you when it breaks).
1. When you need to update it, coordinate all the notaries to update. If something goes wrong, coordinate all the notaries to work with you to fix it.

* 0: We could spend alot of time making this easier, ie, have a single binary that we distribute in order for people to run their applications in their choice of language. However, then they'd need to convince notaries to run their custom virtual machine also; another thing that the notaries won't want to do, and why should they?