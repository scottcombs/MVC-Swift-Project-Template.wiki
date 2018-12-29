# Where are the Project Templates and how can I make my own?

As of Xcode 10, the templates are in 2 sub-directories inside of the Xcode package. Go to Applications/Xcode.app and right-click to Show Package Contents.

**For AppleTVOS:** /Applications/Xcode.app/Contents/Developer/Platforms/AppleTVOS.platform/Developer/Library/Xcode/Templates/

**For iPhoneOS:** /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/Xcode/Templates/

**For WatchOS:** /Applications/Xcode.app/Contents/Developer/Platforms/WatchOS.platform/Developer/Library/Xcode/Templates/

**But For MacOS:** /Applications/Xcode.app/Contents/Developer/Library/Xcode/Templates/

Inside each Templates folder you will find sub-folders, File Templates & Project Templates. We will be concerned with the Project Templates. Specifically, we will be looking at: /Applications/Xcode.app/Contents/Developer/Library/Xcode/Templates/Mac/Application/Cocoa Document-based App.xctemplate because this template closely matches what our Project Template needs to do.

I suggest copying the Cocoa Document-based App.xctemplate folder and reviewing it from the copy.

Inside the folder you will find 4 files.
![](http://nutznboltzllc.com/nbuser/wiki_files/cocoa_document_files.png)

The TemplateInfo.plist is the file that does all the work. We will be working on this copy to do all the Apple voodoo magic. The plist is difficult to modify, so I used a text editor like Atom or Textmate to review my edits.

Now, we need to prepare for our custom project. To do that we must create a User level folder. Under your User folder, go to your Library: ~/Library/Developer/Xcode/

Here you might need to create the Template folder. Inside the Template folder, create 2 folders: ~/Library/Developer/Xcode/File\ Templates and ~/Library/Developer/Xcode/Project\ Templates

You should have something like this:
![](http://nutznboltzllc.com/nbuser/wiki_files/template_heirarchy.png)

Good! We are now ready to start making our own Project Template.
