## What The Hell Is It?
Short script to push my changes to my Github repository. Basically the script removes old .debs, packages the new ones, then creates your **Packages** and **Packages.bz2** files. Then it will ask if you want to push it to your repo.
*Note: This is HEAVILY customized to my setup, so you're gonna have to edit the hell out of it*

## Compatibility
| System/Software | Works? |
| Linux Subsystem on Windows | Yes |
| Cygwin for Windows | Not Tested |
| Mac OSX | Not Tested |

Test it if you like, tell me if it works or not!

## Prerequisites 
You must create a file in the directory before your repository folder. The file's name should be **packages** and have the following format:
```
#!/bin/bash
dpkg-deb -bZgzip projects/exampletweak YourRepo.github.io/debs
```
That script is called to packages the project folders into debs.