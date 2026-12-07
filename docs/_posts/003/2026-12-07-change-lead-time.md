---
layout: post
title:  "Inside Change Lead Time"
date:   2026-12-07 16:00:00 -0400
categories: update
---

It's more than just deployment frequency.

<!--more-->

According to [DORA's software delivery metrics](https://dora.dev/guides/dora-metrics/), change lead time is _the amount of time it takes for a change to go from committed to version control to deployed in production._

Essentially, time equates to value.  In this article, we're going to take a deeper look at the factors that influence change lead time, and also demonstrate:
* Pitfalls of lowering change lead time through deployment frequency alone.
* How tracking changes from inception, rather than commit, can lead to higher delivered value. 

### Continuous Delivery: Mission (Partially) Accomplished

Let's use [DeliveryLens](https://github.com/bvett/delivery-lens) (v0.5.2) to demonstrate how delivered value is affected by deployment interval.  DeliveryLens runs simulations that track the amount of time required for a simulated workload (defined as tasks) to be processed through a development -> QA -> deployment workflow.  It calculates _loss_ as the depreciated value of the tasks, measured from time of _creation_, not commit. See [The Value of Value]({% link _posts/001/2026-11-14-value-of-value.md%}) for further explanation.

This first scenario is configured with a team of 5 developers, and plots the total loss against deployment intervals ranging from t=30 to t=0 (continuous delivery).   While time values are unit-agnostic, thinking of time in terms of days can be a helpful way to become familiar.

![02a-vl-dl](/images/003/02a-vl-dl.png)

This demonstrates how using the deployment interval to reduce change lead time lowers loss from ~80% to ~54%.

However, organizations that focus too heavily on metrics rather than outcomes might latch on to the ~26% reduction of loss and declare 'mission accomplished'.   This makes an incorrect assumption that deployment interval is the _only_ way to improve change lead time. 

Instead, by measuring delivery in terms of value rather than cadence reveals an opportunity to understand and reduce the 55% loss that remains.  

### When Solutions Precede Understanding

So the team has attempted to lower their change lead time by adopting an interpretation of continuous delivery and yet the customers are still complaining.   Time to bring more developers into the project, right?   Let's see what happens if the team size is doubled to 10 developers:

![vl-dl](/images/003/02a-02b-vl-dl.png)

Not much changed.  What's going on here?

### Finding the Sources of Loss

The _Mean Stage Loss_ plot provides a breakdown of loss by workflow stage:  
* *Waiting for Development*: Waiting in the project's backlog.
* *Development*: Time spent developing the task. 
* *Waiting for QA*: Dev-complete tasks waiting to be tested in QA.
* *QA Testing*: Time spent testing.
* *Waiting for Deployment*: Waiting for the next deployment window. (0 for continuous deployment)
* *Deployment*: Time it takes to deploy the task into production.

Below is an annotated side-by-side comparison of the 5- and 10-member development teams:

![02a-2b-msl](/images/003/02a-02b-msl.png)

As expected, adding more developers reduced loss from tasks waiting in the backlog by about 10%.  However, this is offset by a similar increase in loss while waiting for QA to occur.  

### Identifying Resourcing Bottlenecks
The Resource Backlog plot can help identify where loss is occurring due to limited resources.

![rb](/images/003/02a-02b-rb.png)

This shows the amount of time (as a percentage of total simulation time) spent waiting for development, qa, and deployment resources to become available.  In this scenario, adding developers improved servicing of the development backlog, but resulted in an increased demand for QA resources.

The Resource Backlog plot will generally mirror Mean Stage Loss, since waiting for a resource will accrue loss.  However, it will highlight cases such as presented here with Deployment, where process delays caused by waiting for a deployment window to open (and not a resource constraint) will appear in Mean Stage Loss plot but not Resource Backlog.

- As a side note, with the current version (0.5.2) the percentages decrease inverse to the deployment interval.  This is due to the percentages being calculated relative to the total simulation time, and simulations with longer cadences tend to run longer.

So why then did adding extra developers only shift the loss to the QA stage?  Investigating how QA is performed in this fictional organization would reveal that QA (and Deployment) are manual and labor-intensive.  Though contrived for demonstration purposes, it reflects organizations that have not adopted a DevOps mindset, especially those where the development and QA functions are organizationally distant and operated with independent priorities.

### Automate, Automate, Automate!

Let's go back to the previous team size (5) and update the simulation with automated QA and deployment:

![02a-03-msl](/images/003/02a-03-msl.png)

As this updated Mean Stage Loss plot shows, automating QA and deployment has eliminated queuing loss for QA while also reducing loss from executing QA test cycles and deployment.

This is also reflected in the corresponding Resource Backlog view...

![02a-03-rb](/images/003/02a-03-rb.png)

...and this shows a modest reduction in loss:

![02a-03-vl-dl](/images/003/02a-03-vl-dl.png)


### When Busyness and Value Diverge

We're not done yet.  The Resource Utilization plot identifies cases where resources are not being applied to value-generating activities. The example below is filtered to show how the resources are utilized in a cadence=0 scenario.

![ru](/images/003/03-ru-c0.png)

It categorizes a resource's time as:
* *Idle*: Resource is waiting for work.
* *Interrupted* : Resource had to pause work to handle unscheduled work, like support.
* *Productive* : Resource is working towards the completion of a task.
* *Unproductive* : Resource spent time working on a task, but was unsuccessful.  This happens when a QA test fails.

Nearly 6% of development capacity is being consumed by support.  Similarly, this scenario is configured so a degree of development rework is being generated by those QA failures. 

These data points would not be captured when tracking change lead time from commit.

Let's simulate what happens if support is eliminated and QA isn't finding any faults:

![ru](/images/003/05-ru-c0.png)

Here we see that the development resources are fully utilized, and there are no longer QA failures.

Let's revisit what this means for overall loss:

![02a-03-05-vl-dl](/images/003/02a-03-05-vl-dl.png)

By pursuing further improvements in change lead time after the team of 5 had met a target deployment interval target, an additional 12% reduction in loss was achieved.

Now that we've applied automation and addressed interruptions and rework, let's bring in those 5 developers again to our optimized environment:

![02a-03-05-06-vl-dl](/images/003/02a-03-05-06-vl-dl.png)

Now, the benefit of adding more developers is notable, with loss having been reduced to around 25%.

### Summary

Maintaining a value-based view on delivery provides a way of assessing the performance of a software delivery ecosystem and protects against becoming overly-focused on individual metrics.

This article presented a simulation where focusing on delivery interval alone to lower change lead time had a restricted benefit.  Using plots available in DeliveryLens, we saw how to identify and address loss that was occurring before changes are committed, and identify bottlenecks that were blunting the gains of frequent deployments.




