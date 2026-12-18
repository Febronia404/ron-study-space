<img src="images/study-banner.svg" width="100%" alt="A quiz card with three answers gets the right one ticked, then the next question slides in, while seven coloured subject chips bob above and a pink progress bar fills" />

*One question at a time, corrected straight away, then the next one slides in.*

<h1 align="center">RON Study Space</h1>

<p align="center"><em>A small site for studying: pick a subject, pick a lecture or a section, and answer one question after another.</em></p>

Live version: https://files.instinct.com/0a6w8fj03exy-ron-study-space

## Why I built it

All my studying is PDFs: lecture slides, section sheets, midterms and question banks. Reading them again is slow, and it's easy to reach a point and tell yourself "I know this" when I don't.

I wanted to practise them the way they come up in an exam: one question after another, corrected straight away, and then go back to only the ones I got wrong. So I pulled the questions out of the files and put them behind a picker.

## What it does

Seven subjects: Computer Networks, OOP (C++), Machine Learning, Computer Vision, Computer Architecture, Information Retrieval and Web Search, and Scientific Writing. Around 3,000 questions.

Inside a subject you can practise **by lecture**, **by section**, **by topic**, **by source** (midterm, quiz, question bank), or all the questions mixed. There is a mode that skips questions you've already answered, and a "Continue where I stopped" button.

Every question says where it came from: the lecture and section, and the exam or bank it was taken from. Questions written for slides that had no questions of their own are marked with their lecture and slide.

Tap an answer and you get right or wrong with a short explanation of the idea. At the end of a set: the score, a line that changes with the score, the questions you got wrong with their explanations, and a button to redo only those.

Progress stays saved until you clear it. If the browser forgets it, the "Keep my progress" box gives you a backup code to bring it back.

The interface is in English, and the feedback after each answer and the closing line are in Egyptian Arabic, because that is the voice I talk to myself in.

## How it's built

One page: HTML, CSS and JavaScript, with no framework, no server, no account and no tracking. The questions are data inside the page, and all the correcting happens in the browser.

The look is the pink and beige I like, and every subject has its own colour.

## Screenshots

Picking a subject:

![Subjects](images/01-subjects.png)

Practising one lecture:

![By lecture](images/02-by-lecture.png)

A question with its sources, after it's been answered:

![A question with the explanation](images/03-question.png)

The end of a set: score, what went wrong, and redoing it:

![The result](images/04-result.png)

## A note on the content

The questions come from my own college material: lecture slides, section sheets and past exams. They belong to the people who wrote them. This is a study site, not a question bank I'm publishing as my own.

## Who's behind it

Second-year AI student. I build small tools for myself instead of waiting for someone else to build them. This is one of them.
