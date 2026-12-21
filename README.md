# RON Study Space

*A small site for studying: pick a subject, pick a lecture or a section, and answer one question after another.*

**Live: https://febronia404.github.io/ron-study-space/**

## What it does

Seven subjects: Computer Networks, OOP (C++), Machine Learning, Computer Vision, Computer Architecture, Information Retrieval and Web Search, and Scientific Writing. Around 3,000 questions.

Every subject has four tabs: **الشرح** (the explanation), **التعريفات** (the definitions), **الاختبار** (practice questions) and **الميدترم والكويز** (the past papers, one card per paper, each opening only that paper's questions).

Inside a subject you can practise **by lecture**, **by section**, **by topic**, **by source**, or all the questions mixed. There is a mode that skips questions you have already answered.

Every question says where it came from: the lecture and section, and the exam or bank it was taken from. Questions written for slides that had no questions of their own are marked as written for you, with the lecture or video they came from.

Tap an answer and you get right or wrong with a short explanation. At the end of a set: the score, a line that changes with the score, and the questions you got wrong with their explanations.

The interface is in English; the feedback after each answer and the closing line are in Egyptian Arabic.

## Progress

Answers, scores and the place you stopped are kept in the browser. Opening the link again returns you to the same subject, the same set and the same question, with your filters as you left them. Nothing is sent anywhere.

There is a **Start over** panel on each subject page and on the picker: it clears the saved answers and scores for one subject, or for everything. The questions stay; only the progress goes.

## How it is built

One page: HTML, CSS and JavaScript, no server, no account, no tracking. The questions are data inside the page and all the correcting happens in the browser. Hosted on GitHub Pages.
