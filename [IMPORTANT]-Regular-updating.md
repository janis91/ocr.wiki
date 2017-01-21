The ocrmypdf command actually has many dependencies which get updated from time to time via package managers like `apt-get` or `apt`. During some updates the ocrmypdf command can break and the ocrmypdf project has to update.

So often an upgrade of the package _ocrmypdf_ should be the solution for any pdf processing issues.
As I do not know how one has installed the ocrmypdf package (there are different ways to do it) I will just give an example for the python pip3 managed package:

    pip3 install ocrmypdf --upgrade

_Hint: you might install it with sudo (if you have it globally available)._

[Here](https://help.nextcloud.com/t/nc11-ocr-2-0-0-cant-ocr-a-pdf/7835) is an example for an issue.