# Getting started
### Requirements
Make sure you have:

1. Android Studio
2. JDK 7u80
3. GitHub

### Cloning the app
Now, open up the GitHub client, sign in, and clone a repository.
For Mac users, that's the plus sign on the top left. 

### Setting up
Now open the app inside Android Studio.
Gradle may say something along the lines of "compileSDK 22 requires JDK 7".
This is not an issue, it just means that it can't find the SDK.
Click the option that lets you select the JDK location, and navigate to `/Library/Java/JavaVirtualMachines/jdk1.7.0_60.jdk/Contents/Home`.
Note that the base directory is `/Library/` not `/System/Library/`, which is where it probably defaults you to.

# Now what?
You should now have a project opened.
Try building it -- if you've done it correctly, it should build without complaining.

If that works, then try running it.
Click the first run option, then start the emulator with the Nexus 5 x86 API 22 configuration.
The emulator will take a little bit to boot up, but don't worry -- you'll just keep it running in the future so you won't have to wait that long every time. It might take a while, but it should pop up the app!

### So what's going on?
To save resources, stop the app by going back to the run menu.
So let's break it down.
You'll have two main folders to worry about: `java/` and `res/`.
The `java` folder is where all of the Java code lies, and the `res` folder will contain the resources.
The way Android does things is by separating the layout (`res`) from the code (`java`).

To start, expand `res/layout` and click on `activity_main.xml`.
This is the primary activity, which in Android is roughly equivalent to a screen or a page.
Notice how the designer pops up to let you manage things.
Of important note: on the bottom of the designer, you can switch between "Design" and "Text".
When you drag and drop things on the visual designer, it auto-generates the text, but the two are just different ways of achieving the same end result.
Now click on the `Hello World` text on the app.
See how it says `@string/hello_world`?
If you go to Properties, you can scroll down to "text" and see the same thing.
This just means that it's referencing an outside value.
To see this value, you can go to `res/values/strings.xml` and you'll see the corresponding value.

This is how you'll be determining how things look.
Hugely important is that we have to make sure our app works on many screen sizes which may be different in a multitude of ways, from resolution, to pixel density, etc.
This means that whenever you're specifying layouts, you should check them across a variety of devices!
On the top of the designer, note how a "Nexus 4" is selected.
Try selecting a "Nexus 6" and note how everything gets smaller because the Nexus 6 has many more pixels.
**Whenever you're designing, make sure that it looks good and consistent on multiple screen sizes!**
It may well be that you'll have to programmatically (that is, in the Java code) specify some extra stuff to make it right.

On the code end, I'm not all too familiar myself, so you'll have to work through tutorials.
I would highly recommend learning the difference between an activity and a fragment, and focus heavily on using fragments as possible.

# What about Git?
Git is just a versioning tool.
Our codebase will be constantly changing and you probably won't be the only doing it.
Thus, git allows you to save your changes as a "commit" and store them, along with some log of what you did.
This means that anyone can see the history of your code, and can revert if you make any bad changes.
Basically, a much nicer way of doing things than worrying about making backups manually.

Git is handled partially on your end and partially on the GitHub servers.
When you commit, it just makes the change on your disk.
We can't see it at all!
It's only when you push to origin that anyone will be able to see your changes -- the GitHub app shows this as "sync", but you should still read up on the way git works.

But one huge strength of git is in branches.
This allows you to make your own copy of the code, and work on it in isolation, committing to it as per usual.
Whenever you're done with a significant feature, you can then "merge" your branch back into the "master" branch.
This is hugely important for working together!
If you're all working on the same branch, you'll probably interfere with each other's files, and git will get very confused.
You'll want to make your own branch for your own commits.
For example, if you're working on a feature, like the charity donation, then you'll make a branch (say, called charity-donation), and do your work there.
When you're ready, merge, and fix the conflicts if any occur.

### Huge and important note about git!
We're open sourcing everything.
This means that everything you commit is there for the world to see.
Sometimes, firstly, you may have files you don't want to commit.
These files and wildcards will go in `.gitignore`.
Take a look at that file, in the root directory of the repository.
You'll notice that it includes files like `build/`, which means "exclude the entire build directory from being committed.
In general, the rule of thumb is that the repository should contain everything it takes to build the app and run it, but as little as possible to achieve that goal.

But the reason I'm saying this is because we're probably going to have application secrets that we're going to use!
**Remember not to commit or push any of these (e.g. passwords)!**


# So what now?
You guys are going to be mostly on your own to figure things out -- I'm always here if you have questions, but remember that I'm not particularly experienced in this front.
Whenever you have a problem, you're likely going to have to resort to Google, StackOverflow, or other open-sourced GitHub code to figure out how to solve it.






