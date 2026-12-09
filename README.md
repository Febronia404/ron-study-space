# RON Study Space

A practice-question site for my college subjects. You pick a subject, then a lecture, a section or an exam paper, and answer multiple-choice questions one at a time. After every answer it tells you whether you were right and why.

Live: https://files.instinct.com/0a6w8fj03exy-ron-study-space

## Why I made it

My revision material is a pile of PDFs: lecture slides, section sheets, midterms and question banks. Reading them again is slow, and it is easy to skip the parts I already know while telling myself I studied them.

I wanted to practise them the way they come in the exam, one question at a time with the answer checked straight away, and then go back over only the questions I got wrong. So the questions from those files sit behind a picker instead.

## What it does

Seven subjects: Computer Networks, OOP (C++), Machine Learning, Computer Vision, Computer Architecture, Information Retrieval and Web Search, and Scientific Writing. Around 3,000 questions in total.

Inside a subject you can practise by lecture, by section, by topic, by source (midterms, quizzes and question banks), or everything shuffled. There is also a mode that skips the questions you have already answered, and "Continue where I stopped".

Every question carries where it came from: the lecture, the section, and the exam paper or bank it appeared in. Questions that were written for slides that had none of their own are labelled with the lecture and slide they belong to instead.

Tap an answer and you get right or wrong plus a short explanation of the idea behind it. At the end of a set you get the score, a line that changes with the score, the questions you missed with their explanations, and a button to redo only those.

Progress stays until you reset it. If the browser forgets it, the "Keep my progress" box gives you a backup code you can paste back later.

The interface is in English and the feedback after each answer, and the line at the end, are in Egyptian Arabic. That part is for me, and it is how I talk to myself about my own studying.

## How it is built

One static page: HTML, CSS and JavaScript, no framework, no server, no accounts and no tracking. The questions are data in the page and all the checking happens in the browser.

The look is the soft pink and beige I wanted, with the subjects colour-coded so I can find mine quickly.

## Screenshots

The subject picker:

![Subject picker](images/01-subjects.png)

Practising one lecture at a time:

![By lecture](images/02-by-lecture.png)

A question with its sources, answered:

![Question with feedback](images/03-question.png)

The end of a set: score, the questions I missed, and redo:

![Result](images/04-result.png)

## Note on the content

The questions come from my own college material: lecture slides, section sheets and past papers. They belong to the people who wrote them. This is my revision tool, not a question bank I am publishing as my own.
