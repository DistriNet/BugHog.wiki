# Introduction

Whether you're a seasoned bug hunter or just starting out, this tutorial will make sure you get a hold of the BugHog basics.
At the end, you will have utilized BugHog to identify the lifecycle of a publicly disclosed bug, by leveraging its _proof of concept_ in hundreds of automated experiments.

Before we set out on our 30-minute adventure, make sure you have access to the following **prerequisites**:
- Docker installation
- Internet connection


# Adventure time!

As you explore the world of web browser, you stumble upon this intriguing artifact - a [dead bug](https://bugs.chromium.org/p/chromium/issues/detail?id=971231) in Chromium.
I say _dead_, because this particular bug has been fixed according to the linked bug report.
Moreover it's juicy, as the reporter was awarded a bug bounty of $1000!
As such, curiosity piques your inner entomologist, making your mind grind on some very essential questions.

_Where did the bug come from? How long has it been around? Is it truly deceased?_

Alas, the aforementioned bug report offers no solace, leaving us short of the answers to these fundamental inquiries.
But fear not, for BugHog will emerge as your indispensable ally in this quest for truth!
So move aside Pumba, we now have our own bug-obsessed hog to relieve us of our worries!
Let the adventure commence!


## Obtaining BugHog

First, let's summon BugHog.
The fastest way is cloning this repository and downloading the pre-built Docker images.
These commands will set you up:

```bash
git clone git@github.com:DistriNet/BugHog.git BugHog  # Clone repository
cd BugHog
docker compose pull core web worker                   # Download images
docker compose up -d core web                         # Boot the images
```

If all went well, after a few minutes, you should be able to access BugHog's user interface by using your preferred browser to surf to <a href="http://localhost:5000" target="_blank">http://localhost:5000</a>.
While BugHog will work out-of-the-box, some aspects can be configured in more detail if desired.
For now, we will use its default setup.


## Using BugHog for a general analysis

Let's start simple: first, we just want to get a general idea of [our dead bug](https://bugs.chromium.org/p/chromium/issues/detail?id=971231)'s lifecycle!

### Dissecting the bug

Before BugHog can track a bug, it must be aware of its intricacies, or in other words, it has to know how the bug is reproduced.
BugHog is based on dynamic analysis to infer wether a bug can be reproduced at a certain moment in the development history of a browser, and as such, we will need to be able to reproduce the bug in browser binaries.
Bug reports provide a description on how to introduce the reported bug, often in specific steps, called a _proof of concept_ (PoC).

Indeed, our bug report does exactly this, but still, every bug that is to be evaluated needs its PoC to be integrated in BugHog.
To save your valuable time, this has already been done; our particular bug has been integrated in [this folder](experiments/CSP/c971231).
As you can see, it contains the web page that reproduces the bug, based on the report's PoC.

> :bulb: Further details on integrating PoCs can be found [here](todo), however, this not required for completing this tutorial.


### Bisecting the bug

Now that we're sure BugHog is familiar with the bug, it's almost time to unleash it!
We just have to give it a bit more guidance and off we go!

The user interface presented at [http://localhost:5000](http://localhost:5000) might look a bit overwhelming at first, but for this adventure we'll only need a few of its functionalities.

> :bulb: If at any point you are not sure what something means, you can hoover over the little info signs and BugHog will try to explain it.

1. **Select the bug**

    First select the bug that we want to trace, by clicking the `Project` dropdown menu in the top-left corner and then selecting `CSP`.
    This action will populate the `Experiments` pane with all available experiments of the CSP category.
    Locate our bug, identified as `c971231` (here, the 'c' indicates that this is a Chromium bug, followed by the bug id), and tick its box to indicate that this exeperiment should be included in the evaluation.
    Now BugHog knows which bug we want to track.

2. **Select the browser**

    Next, we will indicate which browser we want to evaluate.
    Currently, BugHog supports Chromium and Firefox.
    Since it's a Chromium bug, let's choose Chromium for now; click the `Browser` dropdown menu in the top-left corner and select `Chromium`.

3. **Select the history segment to be evaluated**

    How far do we want to go back in time?
    Do we want to evaluate recent browser versions as well?
    Let's just keep it straightforward and run our evaluation between versions 24 and 124.
    This can be configured in the `Evaluation range` panel; fill in the `Lower version` and `Upper version` fields.

    This range encompasses over a decade of browser development, reaching back to binaries released in the year 2012.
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
    The information in this pane will now be updates based on the progress and results of this experiment.

6. **Let loose the BugHog!**

    As you can see, there are plenty of other configuration options, but for this adventure, we'll stick to the basics.
    Simply press the big ol' green start button to begin trackin'!
    You should notice that this green button made way for a yellow and red button, and that the `Status` indicates that BugHog is running.


### Analyzing our results

You'll be able to track the pinpointing progress throughout the evaluation by monitoring the `Results` pane. 
Here, you'll see the number of experiments displayed, as well as a Gantt chart.
For now, let's leave BugHog to it and return when about 25 experiments are finished.
This should take around 6 minutes if you're running BugHog with 8 parallel containers.

_A few moments later..._

Welcome back!
If all went well, you should see that at least 25 experiments are finished in the `Results` pane.
Click the yellow button to give BugHog a graceful pat on the back, this will make it finish its current experiments and stop further tracking.

Interestingly, it appears our bug was resurrected in the past!
Initially, it seemed to have been introduced around version 40 (hover over the first dot on the `Reproduced` line to verify this), and it was fixed around version 63 (verify this by hoovering over the first dot on the `Not reproduced` line thereafter).
However, around version 74, approximately one and a half years later, it was reintroduced!
In other words, the code base regressed, making this bug a regression bug.
Fortunately, it was fixed for a second and final time around version 91.


## Using BugHog for targeted tracking

Alright, BugHog has helped us to already better understand the lifecycle of our bug, but there's more to discover.
What about its origins?
What change to the code base actually introduced our particular bug, for both its first and second introduction?
We can request BugHog to focus on these parts of the lifecycle; the code changes that introduced or fixed the bug.

### Changing search strategy

In the previous part of this adventure, we used the default option in the `Search strategy` pane: binary sequence.
Here, BugHog is instructed to just evaluate over the whole browser version range in a uniform manner.
As you notice from the Gantt chart, all evaluations dots are quite evenly distributed.

This time, we will choose for the `Composite search` option.
Essentially, BugHog will first do a general sweep until the sequence limit is reached.
Then, it will start to focus on all parts of our results where the reproducibility of our bug changes.

Select `Composite search`, indicate a `Sequence limit` of 50 and click the green start button.
Don't worry, BugHog will skip all binaries that have been evaluated in the pas run, so no CPU cycles will be wasted!
Let's give BugHog 10 minutes [TODO] and then let's proceed to the next segment of our adventure.

Again, you'll need more time if you selected less than 8 parallel containers!
The evaluation should run until BugHog stops on its own before you can proceed.

> :bulb: Again, you'll need more time if you selected less than 8 parallel containers!
> The evaluation should run until BugHog stops on its own before you can proceed to the last part.


### Analyzing our results

Now this is where it gets interesting: as shown by the Gantt chart, more evaluation dots have appeared.
Let's gracefully terminate our evaluation by clicking the yellow button again.

Let's zoom in at the first change in reproducibility; around the dots depicting the results of version 39.
You can zoom in the Gantt chart by scrolling.




Congratulations!
You have successfully bisected a bug :tada:!

Use the following command to dismiss BugHog:

```bash
docker compose down
```

If you liked this adventure, please leave a :star:!
If you're interested in more bug tracking, the following bugs might be interesting to track:
- 1
- 2
- 3

Or you might as well integrate some new bugs as well?

