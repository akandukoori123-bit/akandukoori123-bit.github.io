---
title: "AUMP: early warning for relative bradycardia in ICU patients"
date: 2026-06-10 09:00:00 -0400
categories: [Projects, Machine Learning]
tags: [ml, healthcare, time-series, icu]
pin: true
---

**AUMP** is an early-warning model I built on my own. It predicts relative
bradycardia, a sustained fall of at least 20% below a patient's own trailing
6-hour heart-rate baseline, from heart rate alone.

It started in spring 2026 as a prototype on simulated data, which I extended for
the Kaggle Gemma 4 hackathon. That prototype is what the public
[GitHub repository](https://github.com/akandukoori123-bit/AUMP) holds. I have
since rebuilt the project on real ICU data, as a PhysioNet-credentialed
researcher:

- **Minute-level:** the MIMIC-III Waveform Database Matched Subset, 3,400
  patients with one heart-rate value per minute.
- **Hourly charted:** MIMIC-IV nurse-charted heart rate, 65,365 patients with
  about one reading per hour.

The work is written up in an unpublished draft and is still in progress. Where
it stands:

- On minute-level data, a one-channel LSTM has higher AUPRC than a six-feature
  logistic regression from 5 to 60 minutes ahead. That still holds after I
  refit the regression, but the lead is less than half the size my first
  analysis showed, and at 60 minutes it is borderline.
- A first analysis also showed the LSTM raising far fewer false alarms than
  logistic regression in a replay of stored recordings. When I refit the
  regression, that advantage disappeared: the gap had come from how the
  baseline was trained.
- When I audited the event definition, I found that only about a third of
  these events ever go below 60 beats per minute. AUMP predicts relative drops
  in heart rate, not necessarily slow heart rates.
- Along the way I also found and fixed three measurement defects that had
  produced confident wrong results.

AUMP is a research project. It has not been clinically validated or deployed.
The real-data code is not public yet and is available on request.
