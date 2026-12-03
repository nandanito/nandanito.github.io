---
layout: post
title: "The fertility gain that was one word per sentence"
excerpt: "A headline number in my romanization study, an 8.81x drop in tokens per word for Japanese, was an artifact of counting words by splitting on spaces in a language that does not use them. The table that produced it already showed the opposite result."
modified: 2026-11-12
category: notes
permalink: /writing/notes/:title/
tags: [QMI Lab, Tokenization, Evaluation, Methodology]
author: nandan
comments: false
share: false
---

In April I passed the first decision gate of my [romanization study](/research/qmi-lab/) on one number: writing Japanese in Latin letters cut the Llama 3.1 tokenizer's fertility, its tokens per word, by a factor of 8.81. The number was wrong, and the table that produced it showed as much two columns to the right.

<!--more-->

## What the number measured

Fertility is tokens divided by words, so it needs a word count. My code got one by splitting each sentence on whitespace. Japanese is written without spaces, so every native-script sentence counted as a single word, and the native "fertility" of 16.54 was the number of tokens in a sentence. The romanizer inserts spaces between words, so the romanized text got a real word count and a fertility of 1.90. The 8.81 was a per-sentence quantity divided by a per-word quantity.

It also matched what I expected. A logographic script, an English-centric vocabulary, and a large gain from moving to Latin letters made a tidy story, and I did not check a result that agreed with me.

## How it was found

In July I put the plan through an adversarial review: a reviewer instructed to write the strongest attack on every claim, with evidence. This was the first finding, and it needed no new computation. The same table had a tokens-per-sentence column. Native Japanese: 16.6 tokens per sentence, next to a fertility of 16.54 tokens per word. That is one word per sentence. And the romanized row in that column read 20.2, so the romanized sentences were longer, not shorter. The table contradicted its own headline.

A comment in the code, directly above the split, said that Japanese has no spaces and needs different handling. The handling was never written.

## The corrected measurement

Words are now counted in the native-script sentence with a segmenter suited to the language (SudachiPy for Japanese, punctuation excluded), and that one count is the denominator for every rendering of the sentence. On the same sentence set, Japanese averages 13.06 words per sentence, and the Llama 3.1 tokenizer spends 1.27 tokens per word on native script and 1.66 on Hepburn romanization.

The better metric needs no definition of a word at all: tokens in the native sentences divided by tokens in the romanized ones. For Japanese that ratio is 0.77, which means the romanized text is about 30% longer.[^romanizer] Hindi in scholarly transliteration comes out at 0.83 and Vietnamese with diacritics stripped at 0.84. The one rendering that gets shorter on this tokenizer is Hindi in the informal ASCII spelling people type, at 1.20.

So the question the study started from, whether a token saving outweighs the meaning lost to homophones, had no saving on one side of it for this tokenizer. The gate was decided again on different grounds, and the plan was rewritten around the corrected measurement.

## What I changed

The fertility function now refuses to score a romanized rendering unless it is given the native sentence to count words in, and the segmenter refuses to whitespace-split a script that has no spaces. Vietnamese was a quieter case of the same problem: its spaces separate syllables, not words, so its column is labelled tokens per syllable.

The check I skipped takes one line: print the denominator. A words-per-sentence figure of 1.0 for Japanese would have stopped the result before it reached a README. Since then, any ratio I report gets its numerator and denominator printed per condition before I read the ratio itself.

The project README carries the correction, with the old figure named. Nothing from this study is published yet; the corrected tokenizer analysis is the part that is finished.

[^romanizer]: The July review computed 0.82 from the original table (16.6 against 20.2 tokens per sentence). A later fix to the romanizer, which had been writing some loanwords in their English spelling, moved the romanized count to 21.66 against 16.58 and the ratio to 0.77.
