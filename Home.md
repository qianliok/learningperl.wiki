# Perl Training 2015 - Learning Perl

From Aug 2015, members of the Dev Team are undertaking structured Perl training, covering the chapters in [O'Reilly's Learning Perl](http://techbus.safaribooksonline.com/book/programming/perl/9781449311063) book.

We will cover one chapter per week, with the solutions to the exercises pushed to the [learning-perl git repository](https://github.com/qianliok/learningperl). 

## Prerequisites

* A [github](http://www.github.com/) account.
* A copy of (or access to) [Learning Perl (6th Edition)](http://techbus.safaribooksonline.com/book/programming/perl/9781449311063) in your choice of format.
* No previous Perl experience is required for this training.

## Participants

| Name            | Username | Github ID         |
| --------------- | -------- | ----------------- |
| David Cox       | dcox     | [codavex](https://github.com/codavex) |
| Qian Li         | qli      | [qianliok](https://github.com/qianliok) |
| Jonathan Peace  | jxp      | [JPeace2](https://github.com/JPeace2) |
| Daniel Jones    | dtj      | [thatguy59](https://github.com/thatguy59) |
| Mark Wignall    | mdw      | [MarkWignall](https://github.com/MarkWignall) |
| Kris Stewart    | kds      | [glaKris](https://github.com/glaKris) |
| Sebin George    | sxg      | [sebing](https://github.com/sebing) |
| Pratyusha Doddapaneni  | pxd      | [dpratyusha](https://github.com/dpratyusha) |
| Rafael Doblas    | rwd      | [LordRafa](https://github.com/LordRafa) |

## Timetable

We will attempt to cover one chapter of the book a week, with a meeting at the end of the week to discuss what we've learned.

1. **Thursday -> Tuesday**: Read the current week's chapter and submit solutions to the repository (see below) no later than 09:00 on the Wednesday
1. **Wednesday**: Review day.  Perform peer review of your allocated targets' work, as indicated on the respective chapter Wiki page.
1. **Thursday**: Attend a 1 hour meeting to have a light-hearted discussion about the week and any related topics.
1. Repeat until the book is complete.

## Meeting Lead

Each week, we will have a meeting lead to run that week's review meeting, task includes:
* Create the weekly review schedule page before 17:00 on Friday, so people know who they will review for the coming week. **Note: we've now come full circle so it should be quite easy to find a page with the table you need already.**
* Ensure people submit their homework before Wednesday morning. 
* Setup the laptop and run the review meeting. 
* Merge up all the pull request after the review meeting. 
* And more? :)

Meeting lead is selected in turns, as **qli->mdw->kds->sxg->dcox->dtj->rwd->jxp->pxd**. If the meeting lead is not available for that week, the next people will act as the meeting lead in his/her turn. 

## Task Submission

1. Clone the [learningperl](https://github.com/qianliok/learningperl) repository
1. Create a new branch for the week named &lt;username&gt;\_chapterNN (e.g `ard_chapter01`) and _check it out_.
1. Write your solutions in a directory named after you in the correct subdirectory for the current chapter (e.g. `/chapter01/ard/`) - please don't put them in the root or `chapterNN` directories.
1. When you are done, push your branch to origin.
1. Via the web UI, submit a pull request. This will provide a nice reviewable set of diffs for your reviewers.
1. Ideally, don't push any more changes to your branch once you've created the pull request.

## Review Procedure

Each person's work should be reviewed by 2 people, and each person should review 2 people's work every week, on some kind of rotation. I.e. you should not be reviewing the same person's submissions every week.

To see whose work you will review, go to the relevant chapter's Wiki page and find your name in the first column of the table.  Look to the right to see where the 2 "X" marks lie - those are your targets! 