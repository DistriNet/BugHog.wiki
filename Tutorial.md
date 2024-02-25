# Introduction

Whether you're a seasoned bug hunter or just starting out, this tutorial will make sure you get ahold the BugHog basics, to employ as a bisection tool for browser bugs.
Essentially, by integrating the _proof of concept_ of a bug in BugHog, it will aid in pinpointing its lifecycle within the source code history of the browser.
In what follows, we will take on an adventure that doubles as a basic tutorial for using BugHog.

Just make sure you have access to these **prerequisites** before setting out:
- Docker
- Internet connection


# Adventure time!

As you explore the world of web browser, you stumble upon this intriguing artifact - a [dead bug](https://bugs.chromium.org/p/chromium/issues/detail?id=709946) in Chrome.
I say _dead_, because this particular bug has been fixed according to its linked bug report.
Still, curiosity piques your inner entomologist, making your mind grind on some very essential questions.

_Where did the bug come from? How long has it been around? Is it truly deceased?_

Alas, the aforementioned bug report offers no solace, leaving us short of the answers to these fundamental inquiries.
But fear not, for BugHog emerges as your indispensable ally in this quest for truth!
So move aside Pumba, as we now have our own bug-obsessed hog to relieve us of our worries!
Let the adventure commence!


## Obtaining BugHog

First, let's summon BugHog.
The fastest way is cloning this repository and downloading the pre-built Docker images.
These commands will set you up:

```bash
docker compose pull core web worker  # Download images
docker compose up -d core web        # Boot the images
```

If all went well, you should be able to visit BugHog's user interface by using your preferred browser to surf to <a href="http://localhost:5000" target="_blank">http://localhost:5000</a>.
While BugHog will work out-of-the-box, some aspects can be configured in more detail if desired.
For now, let's dive in and use its default setup.


## Using BugHog for a general analysis

Let's start simple: for now, we just want to have a general idea of [bug](todo)'s lifecycle!

### :a: Getting a scent of the bug

Before BugHog can track a bug, it must be aware of its intricacies, or in other words, it has to know how the bug is reproduced.
BugHog is based on dynamic analysis to infer wether a bug can be reproduced at a certain moment in the development history of a browser, and as such, we will need to be able to reproduce the bug in browser binaries.
Bug reports provide a description on how to introduce the reported bug, often in specific steps, called a _proof of concept_ (PoC).

Indeed, our bug report does exactly this, but still, the PoC needs to be integrated in BugHog.
To save your valuable time, this has already been done; our particular bug is integrated in this folder.
As you can see, TODO contains the web pages that reproduce the bug and TODO lists the URLs that BugHog should visit in this experiment.

> :bulb: More information on how to integrate proofs of concept into BugHog can be found [here](todo).


### :b: Tracking the scent

Now that BugHog knows the scent of the bug, let's let it loose!
We just have to give it a bit more guidance and off we go!

The user interface presented at [http://localhost:5000](http://localhost:5000) might look a bit overwhelming at first, but for this adventure we'll only need a few of its functionalities.

> :bulb: If at any point you are not sure what something means, you can hoover over the little info signs and BugHog will try to explain it.

1. **Selecting the bug**

    First select the bug that has been integrated, by clicking the project dropdown menu in the top-left corner and then selecting CSP.
    A whole lot of experiments will appear; and here tick the box of TODO in the `Experiments` panel.
    Now BugHog knows which bug we want to track.

2. **Selecting the browser**

    Next: which browser do we want to evaluate.
    Currently, BugHog supports Chromium and Firefox.
    Since it's a Chromium bug, let's choose Chromium for now.

3. **Selecting the history segment to be evaluated**

    How far do we want to go back in time?
    Do we want to evaluate recent browser versions as well?
    Let's just keep it straightforward and run our evaluation between v20 and v120.
    This can be configured in the `Evaluation range` panel.

    This range amounts for over a decade of browser development, going back to binaries released in the year 2012
    So I guess you could consider BugHog as a time-traveling hog tracing bugs throughout history.
    Sounds like a query for a generative AI image!

4. **Selecting the level of concurrency.**

    You'll see that you can indicate the number of parallel containers in the `Evalation settings` pane.
    This stands for the number of containers that is allowed to run concurrently; the more the faster the evaluation will progress.
    By default, 8 concurrent containers will be running, but you might want to scale this down depending on your hardware.
    A good rule of thumb is to assign as many concurrent containers as the number of CPU cores you can miss.

5. **Letting loose the BugHog!**

    As you can see, there are plenty of other configuration options, but for this adventure, we'll stick to the basics.
    Just press the big ol' green start button and track the bug's lifecycle!
    You now should see that this green button made way for a yellow and red button, and that the `Status` indicates that BugHog is running.


### :c: Analyzing our results

You'll be able to track the pinpointing progress throughout the evaluation by looking at the `Results` pane.
Here, the number of experiments is displayed, as well as a Gantt chart.
For now, let's just leave BugHog to it and come back in five minutes.

_Five minutes later..._

Welcome back!
By looking at the Gantt chart...
Click the yellow button to give BugHog a graceful pat on the back, this will make it stop tracing.


## Using BugHog for targeted tracking

Alright, BugHog has helped us to already better understand the lifecycle of our bug, but there's more to discover.
What about its origins?
What change to the code base actually introduced our particular bug?
In addition, how was it fixed?
[mentioned in bug report?]

We can request BugHog to focus on these parts of the lifecycle; the code changes that introduced or fixed the bug.


:a: **Changing search strategy**

In the previous part of this adventure, we used the default option in the `Search strategy` pane: binary sequence.
Here, BugHog is instructed to just evaluate over the whole range in a consistent manner.
As you notice from the Gantt chart, all evaluations dots are quite evenly distributed.

This time, we will choose for the `Composite search` option.
Essentially, BugHog will first do a general sweep until the sequence limit is reached.
Then, it will start to focus on all parts of our results where the reproducibility of our bug changes.

Select `Composite search`, indicate a `Sequence limit` of 200 and click the green start button.
Don't worry, BugHog will skip all binaries that have been evaluated in the pas run, so no CPU cycles will be wasted!
Let's give BugHog 10 minutes and then let's proceed to the next segment of our adventure.

> :bulb: Depending on the number of concurrent containers, BugHog might need more than 10 minutes.
> The evaluation should run until BugHog stops on its own before you can proceed.

:b: **Analyzing our results**

Now this is where it gets interesting: as shown by the Gantt chart, more evaluation dots have appeared near the segments where reproducibility changed!
Let's zoom in to the first


Congratulations!
You have successfully bisected a bug :tada:!

If you liked this adventure, please leave a :star:!
If you're interested in more bug tracking, the following bugs might be interesting to track:
- 1
- 2
- 3

Or you might as well integrate some new bugs as well?
