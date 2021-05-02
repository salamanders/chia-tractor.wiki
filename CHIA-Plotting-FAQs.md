This FAQ is a best guess - I am a humble CHIA farmer asking questions in the keybase threads, just like you!

All answers assume you are on the latest version.

Basics
- [Something isn't right!](#something-isnt-right)

Messing with Settings
- [Should I plot anything other than a K32?](#should-i-plot-anything-other-than-a-k32)
- [Does adding more RAM or Threads to the plot speed it up?](#Does-adding-more-RAM-or-Threads-to-the-plot-speed-it-up)
- [What does the 2nd Temp directory do and when should I use it?](#What-does-the-2nd-Temp-directory-do-and-when-should-I-use-it)
- [Should I ever set the 2nd TEMP directory to the destination?](#Should-I-ever-set-the-2nd-TEMP-directory-to-the-destination)
- [Is plotting to a RAM disk a good idea?](#Is-plotting-to-a-RAM-disk-a-good-idea)
- [Should I mess with the other settings like buckets?](#Should-I-mess-with-the-other-settings-like-buckets)

Good Ideas
- [How do I plot more faster?](#How-do-I-plot-more-faster)

## Something isn't right!

You need port `8444` open to the Internet and routed to your machine.  Double check.  No joke, confirm it at https://www.yougetsignal.com/tools/open-ports/

Also, some people can run multiple machines plotting and harvesting without issue, others run into glitches.  So if things are acting strange, you should be very suspect that your computers are fighting over who gets that external port routing.

## Should I plot anything other than a K32?

**NO**.  While a K33 wins 2x as often as a K32, it is 2x harder to plot, takes up 2x the space, and any halting during plotting hurts 2x more.
UNKNOWN if it is significantly more than 2x harder.  You should stick with K32s.

As of the [the latest I know about](https://chiadecentral.com/chia-plotting-improvements-in-version-1-04/), you need: 
* RAM: 3389 GB
* Temp Space: 256.6 GB

## Does adding more RAM or Threads to the plot speed it up?

**NO**.  It used to, but as of the latest version, the defaults in the GUI are as fast as you get.  Adding more threads or more RAM has marginal effect.

## What does the 2nd Temp directory do and when should I use it?

**UNKNOWN**. All we know is that it does phases 3 and 4 in a different folder.  It is unknown if the copy step from 2 to 3 would have to happen anyway.  (The official docs say it might be useful if you have limited VERY fast storage, and more MEDIUM fast storage, and do Phases 1 and 2 on the VERY fast, and free up space by doing 3 and 4 on the MEDIUM fast, but that is advanced stuff)

## Should I ever set the 2nd TEMP directory to the **destination**?

**UNKNOWN**. We don't know if Phase 3 and 4's actions are more spinning rust friendly - "go through a big file and fill in the blanks" vs the heavy seek-time dependent actions of Phases 1 and 2.

## Is plotting to a RAM disk a good idea?

**NO**. _Check you out with all your RAM, fancy._  On a system where plotting to SSDs took 8-9 hours, a ram disk plot using tmpfs took 7 hours.   But, it doesn't scale, why aren't you plotting more overlapping?

## Should I mess with the other settings like buckets?

**NO**. There are some minor gains possible, but if anything major was possible (more than 5%), it wouldn't be hidden under "Advanced".  Your time is better spent working with "Plot in Parallel", "Add plot to queue", and Plot in Parallel's Delayed Starts.

## How do I plot more faster?

Stop thinking about hours/plot, only worry about **TB plotted/day**.  Let's say you have a 1TB SSD, and got the last 14tb USB3 drive from Best Buy.  Great!  You want to do this three times:

* `Plot Count`: 7
* `Add Plot To Queue`
* `Queue Name` = something different for each of the three.  I suggest "Q1", "Q2", "Q3"

Congratulations, you are now plotting in 3x parallel.  "Wait, I picked `Add Plot to Queue`, why is that used for Plotting in Parallel?" Because you did it 3 times. 

Now you are ready to get fancy.  Instead of 3 different queues, try the `Plot in Parallel` option for 21 plots, a 3 hour delay and see what happens.  Presto: staggered plotting, which should be faster because you don't have 3 all doing stage 1 at once.  _Pretty soon you will be up all night thinking about better staggering strategies._

Have fun!