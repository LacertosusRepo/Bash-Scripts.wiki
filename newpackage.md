## What The Hell Is It?
I am super lazy, that's why I make these scripts. This one creates a project folder for a new tweak I want to package and send to my GitHub repo. It makes the required folders, control file _(with customized editing as you go)_, then can allow you to import your latest deb version AND unpack it.

## Compatibility
| System/Software | Works? |
| Linux Subsystem on Windows | Yes |
| Cygwin for Windows | Not Tested |
| Mac OSX | Not Tested |

Test it if you like, tell me if it works or not!

## Prerequisites 
Edit or create a .nicrc file! Usually it looks something like this:
```
package_prefix = "com.lacertosusrepo"
username = "LacertosusDeus <LacertosusThemes@gmail.com>"
```
Just remove the spaces next to the **=** sign, like this:
```
package_prefix="com.lacertosusrepo"
username="LacertosusDeus <LacertosusThemes@gmail.com>"
```