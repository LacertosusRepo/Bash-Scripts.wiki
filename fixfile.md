## What The Hell Is It?
When editing files on my Linux Subsystem (on windows), using my normal text editor [Notepad++](https://notepad-plus-plus.org/) would lead to issues with Linux finding the file or opening. UNIX doesn't like Windows DOS format _(especially Theos :( )_. So this script basically duplicates the file to restore Linux being able to open and edit the files, respectively.

## Compatibility
| System/Software | Works? |
| Linux Subsystem on Windows | Yes |
| Cygwin for Windows | Not Tested |
| Mac OSX | Not Tested |

Test it if you like, tell me if it works or not!

## Prerequisites 
Only one:
* dos2unix : apt-get install dos2unix