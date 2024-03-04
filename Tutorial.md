# Introduction

Whether you're a seasoned bug hunter or just starting out, this tutorial will make sure you get a hold of the BugHog basics.
At the end, you will have utilized BugHog to identify the lifecycle of a publicly disclosed bug, by leveraging its _proof of concept_ in more than 100 automated experiments.

Before we set out on our 30-minute adventure, make sure you have access to the following **prerequisites**:
- Docker installation
- Internet connection


# Adventure time!

As you explore the world of web browser, you stumble upon this intriguing artifact - a [dead bug](https://bugs.chromium.org/p/chromium/issues/detail?id=971231) in Chromium.
I say _dead_ because this particular bug has been fixed according to the linked bug report.
Moreover, it's juicy, since the reporter was awarded a bug bounty of $1000!
Such bounties are not uncommon when bugs impact security policies, as is the case here, given that this bug acts as a bypass for the Content Security Policy (CSP).
This piques the curiosity of your inner entomologist, making your mind grind on some very essential questions.

_Where did the bug come from? How long has it been around? Is it truly deceased?_

Alas, the aforementioned bug report offers no solace, leaving us short of the answers to these fundamental inquiries.
But fear not, for BugHog will emerge as your indispensable ally in this quest for truth!
So move aside Pumba, we now have our own bug-obsessed hog to relieve us of our worries!
Let the adventure commence!


## Obtaining BugHog

First, let's summon _the BugHog_.
The fastest way is cloning this repository and downloading the pre-built Docker images.
These commands will set you up:

```bash
git clone https://github.com/DistriNet/BugHog.git BugHog  # Clone repository
cd BugHog
docker compose pull core web worker                       # Download images
docker compose up -d                                      # Run BugHog
```

> :warning: If you're using WSL on Windows, it's important to clone the repository on the WSL file system.

If all goes well, after a few minutes, you should be able to access BugHog's user interface by surfing to <a href="http://localhost:5000" target="_blank">http://localhost:5000</a> with your preferred browser.
While BugHog will work out of the box, some aspects can be configured in more detail if desired.
For now, we will use its default setup.

If something goes wrong, check out the [Troubleshooting](https://github.com/DistriNet/BugHog?tab=readme-ov-file#troubleshooting) section for help.


## Using BugHog for a general analysis

Let's start simple: first, we just want to get a general idea of [our dead bug](https://bugs.chromium.org/p/chromium/issues/detail?id=971231)'s lifecycle!

### Dissecting the bug

Before BugHog can track a bug, it must be aware of its intricacies, or in other words, it needs to know how the bug is reproduced.
BugHog leverages dynamic analysis to infer whether a bug can be reproduced at a certain moment in the development history of a browser, and as such, we will need to be able to reproduce the bug in browser binaries.
Bug reports describe how to reproduce the reported bug, often in specific steps, which is called a _proof of concept_ (PoC).

Indeed, our bug report does exactly this, but still, every bug that is to be evaluated needs its PoC to be integrated into BugHog.
To save you valuable time, this has already been done beforehand; this particular bug has been integrated by the files in [this folder](https://github.com/DistriNet/BugHog/tree/main/experiments/pages/CSP/c971231).
As you can see, it contains the web page that reproduces the bug, based on the report's PoC.

> :bulb: Further details on integrating PoCs can be found [here](https://github.com/DistriNet/BugHog-web/blob/main/experiments/README.md), however, this is not required for completing this tutorial.


### Bisecting the bug

Now that we're sure BugHog is familiar with the bug, it's almost time to unleash it!
We just have to give it a bit more guidance and off we go!

The user interface presented at [http://localhost:5000](http://localhost:5000) might look a bit overwhelming at first, but for this adventure, we'll only need part of its functionalities.

> :bulb: If at any point you are not sure what something means, you can hoover over the little info signs in the UI and BugHog will try to explain it.

1. **Select the bug**

    First, select the bug that we want to trace by clicking the `Project` dropdown menu in the top-left corner and then selecting `CSP`.
    This action will populate the `Experiments` pane with all available experiments of the CSP category.
    Locate our bug, identified as `c971231` (here, the 'c' indicates that this is a Chromium bug, followed by the bug's id), and tick its box to indicate that this experiment should be included in the evaluation.
    Now BugHog knows which bug we want to track.

2. **Select the browser**

    Next, we will indicate which browser we want to evaluate.
    Currently, BugHog supports Chromium and Firefox.
    Since it's a Chromium bug, let's choose Chromium for now; click the `Browser` dropdown menu in the top-left corner and select `Chromium`.

3. **Select the history segment to be evaluated**

    How far do we want to go back in time?
    And do we want to evaluate recent browser versions as well?
    Let's keep it straightforward and run our evaluation from the very first binary that supports CSP until a very recent binary.
    You can configure this in the `Evaluation range` pane by filling in the `Lower rev nb` and `Upper rev nb` fields with 165317 and 1251189 respectively.

    This range roughly represents all Chromium binaries between version 25 and 123, encompassing over a decade of browser development and reaching back to binaries released in the year 2012. 
    So, in a way, you could consider BugHog as a time-traveling hog tracing bugs throughout history.
    That sounds like a query for a generative AI image!

4. **Select the level of concurrency.**

    In the `Evaluation settings` pane, you'll notice that you can specify the number of parallel containers.
    This determines how many containers are allowed to run concurrently; the more containers, the faster the evaluation will progress.
    By default, 8 concurrent containers will be running, but you may want to scale this down depending on your hardware.
    A good rule of thumb is to assign as many concurrent containers as the number of CPU cores you can spare.

5. **Select which experiment to follow**

    The `Results` pane will display the progress and intermediary results of the evaluation.
    Use the `Select an experiment` dropdown menu to select `c971231`.
    This pane will now be updated with the progress and results of the `c971231` bug evaluation.

6. **Let loose the BugHog!**

    As you can see, there are plenty of other configuration options, but for this adventure, we'll stick to the basics.
    Simply press the big ol' green start button to begin trackin'!
    Once clicked, you should notice that this green button eventually makes way for a yellow and red button, and that the `Status` indicates that BugHog is running.


### Analyzing our results

You'll be able to track the pinpointing progress throughout the evaluation by monitoring the `Results` pane. 
Here, you'll see the number of experiments displayed, as well as a Gantt chart.
For now, let's leave BugHog to it and return when about 25 experiments are finished.
This should take around 6 minutes if you're running BugHog with 8 parallel containers.

_A few moments later..._

Welcome back!
If all went well, you should see that at least 25 experiments are finished in the `Results` pane.
Click the yellow button `Stop gracefully` to give BugHog a pat on the back.
This will make it finish the ongoing experiments and stop further tracking (this can take a minute).

Interestingly, it appears our bug was resurrected in the past!
Initially, it seemed to have been introduced around version 40 (hover over the first dot on the `Reproduced` line to verify this), and it was fixed around version 63 (verify this by hoovering over the first dot on the `Not reproduced` line thereafter).
However, around version 74, approximately one and a half years later, it was reintroduced!
In other words, the code base regressed, making this bug a regression bug.
This regression impacted the browser for about two years!
Fortunately, it was fixed for a second and final time around version 91.


## Using BugHog for targeted tracking

Alright, BugHog has helped us to better understand the lifecycle of our bug, but there's more to discover!
What about its origins?
What change to the code base actually introduced this particular bug, for both its first and second introduction?
We can request BugHog to focus on these parts of the lifecycle.


### Changing search strategy

In the previous part of this adventure, we used the default option in the `Search strategy` pane: binary sequence.
Here, BugHog is instructed to just run experiments over the whole browser revision range in a uniform manner.
As you can notice from the Gantt chart, all experiment dots are quite evenly distributed.

This time, we will choose the `Composite search` option.
Essentially, BugHog will first do a general sweep until the `Sequence limit` is reached.
Then, it will start to focus on all parts of the lifecycle where the reproducibility of our bug changes.

To run this new evaluation session, select `Composite search`, indicate a `Sequence limit` of 50 and click the green start button.
All other fields should remain the same.
Don't worry, BugHog will skip all binaries that have been evaluated in the past run, so no CPU cycles will be wasted!
Let's give BugHog 15 minutes and then let's proceed to the next segment of our adventure.

> :bulb: Again, you'll need more time if you've selected less than 8 parallel containers!


### Analyzing our results

BugHog isn't finished yet, but it should have successfully pinpointed the initial bug introduction.
You have the option to stop the evaluation by clicking the yellow button again, or you can allow it to continue.
BugHog will automatically stop once all introductions and fixes are identified to the fullest extent possible, depending on the availability of public revision binaries.

Now, let's delve into the intriguing part: the Gantt chart reveals additional experiment dots.
We'll focus on the first change in reproducibility, which occurs around the experiment dots of version 39.
You can zoom into this region on the Gantt chart by scrolling, where you'll discover that the bug was introduced specifically with code revision 294410.
Since the Chromium source code is publicly available, we can delve deeper into this revision.
The commit meta-data is available [here](https://crrev.com/294410).

This revision marks what's known as a "Blink roll," where an update of the underlying browser engine Blink is integrated into the Chromium code base.
So, it seems the bug stems from a change in the Blink source code.

Let's investigate further by clicking on the first link in the commit message, leading us to the exact set of code changes included in this Blink update.
Reviewing the commit message titles, we find two commits relevant to CSP code, but the lower one is the one we're interested in.
Here, the core functionality of CSP has been modified to address a vulnerability mentioned in [bug 411600](https://bugs.chromium.org/p/chromium/issues/detail?id=411600), which is referenced in the revision message.

As such, we've found out that our bug has been introduced by developers trying to fix another vulnerability!


# Concluding the adventure

Congratulations! :tada:

You have successfully bisected the introduction of a bug!

What did we learn by pinpointing thus far?
- The bug is indeed _dead_, as BugHog could not reproduce it in recent browser binaries.
- It was introduced with revision 294410, which tried to fix another vulnerability.
- Although the bug was fixed at a later time, it was eventually reintroduced, impacting the browser again for quite some time (two years!).

If you're interested in discovering how the bug was reintroduced, feel free to continue pinpointing!
Or maybe you want to find out whether this bug also affect(ed) Firefox?
There seems to be no public report describing this bug on their bug reporting platform, but who knows? :eyes:

You can simply find out by running the evaluation again for Firefox.
Be sure to change the evaluated browser in the dropdown menu at the top of the page and to also change the evaluation range.
To evaluate Firefox's complete development history of CSP, use a revision range of 144546 to 761991.
Note, however, that exact pinpointing of bug lifecycles in Firefox may pose more challenges, because of the limited availability of revision binaries.
This is solved by building the missing binaries yourself and providing them to BugHog, which will be covered in another tutorial.

While this tutorial ends here, you can always [leave a message](https://github.com/DistriNet/BugHog/issues) in case of issues, difficulties or questions!

Lastly, whenever you want to stop BugHog entirely, use the following command inside its project folder:

```bash
docker compose down
```

Happy hogging! :bug: :boar:

<!-- If you're interested in more bug tracking, the following bugs might be interesting to take a look at:
- 1
- 2
- 3 -->
