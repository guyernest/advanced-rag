# The course as a book

This folder holds the *Mastering LLM with Advanced RAG* course in written form:
an [mdBook](https://rust-lang.github.io/mdBook/) with one chapter per video
lesson, the transcript of each video, and a description of each lesson that a
teaching app can follow.

**Status: two lessons written.** The 21 lessons, their order, their videos and
their transcripts are here. Lessons 0.0 and 1.0 have notes, questions and flash
cards. The other 19 are drafts: their chapters are headings without text yet, and
they have no questions or cards.

## What is here

- `src/`: the book. `SUMMARY.md` lists the chapters by unit; each chapter is one
  lesson. Read it with `mdbook serve` in this folder.
- `transcripts/`: the transcript of each video, as WebVTT.
- `course.toml`: the course, its units and the order of the lessons.
- `lessons/`: one file per lesson, with its YouTube video, its length and a
  proposed split of the video into parts of about three minutes.
- `bank/`: the questions and flash cards, one file per written lesson.
- `sources/`: the inputs the structure was generated from, namely the lesson list
  (`lessons.toml`) and the transcripts as they were supplied.

The videos are the playlist
[Advanced RAG](https://www.youtube.com/playlist?list=PLHbVjDZiq5Cv1I_jFzz6nKS0sUP_qXMOc).
The notebooks for the labs are at the top of this repository.

## Notes on the transcripts

- The transcripts are machine-made captions and have not been proofread.
- In `1.0-simple-rag-concepts.vtt`, the hours of the third and fourth cues were
  mistyped as `01:` in the supplied file and are corrected to `00:` here.
- A transcript may end a few seconds before its video does: the videos close
  with a short silent ending.

## Checking the structure

`just lint` checks that the course, the lesson files and the transcripts agree
with each other. It uses a `course-pkg` command from separate course tooling that
is not published yet, so it runs only where that tooling is checked out
(`COURSE_COACH` names its folder).
