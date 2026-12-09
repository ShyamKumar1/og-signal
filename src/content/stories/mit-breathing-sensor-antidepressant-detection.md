---
title: "A bedside radio sensor can tell when someone is taking an antidepressant"
dek: "MIT CSAIL trained a model on breathing during sleep and reached about 84 per cent discrimination, rising to 87 per cent on held-out data."
channel: "ml"
research: true
publishedAt: "2026-12-09T22:30:00+05:30"
readingTime: 3
tags: ["mit csail", "machine learning", "health", "sleep"]
sources:
  - title: "An AI sensor can tell from thin air when someone is taking an antidepressant"
    url: "https://news.mit.edu/2026/ai-sensor-can-tell-when-someone-takes-an-antidepressant-1209"
    publisher: "MIT News"
    published: "2026-12-09"
  - title: "Detecting antidepressant use from sleep breathing with a contactless radio-frequency sensor"
    url: "https://www.nature.com/articles/s41551-026-01830-4"
    publisher: "Nature Biomedical Engineering"
    published: "2026-12-01"
paper:
  title: "Detecting antidepressant use from sleep breathing with a contactless radio-frequency sensor"
  venue: "Nature Biomedical Engineering"
  url: "https://www.nature.com/articles/s41551-026-01830-4"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

Researchers at MIT's Computer Science and Artificial Intelligence Laboratory published an open-access paper in Nature Biomedical Engineering on 1 December describing a model that detects antidepressant use from breathing during sleep. The breathing is recorded by a contactless radio-frequency sensor in the bedroom. No wearable and no scalp electrodes.

## The signal is already in the breathing

The approach builds on an observation about antidepressants: they change sleep, including patterns of brain activity and the timing of REM sleep. The standard way to measure those changes is scalp EEG, which is impractical to wear at home every night.

The team's route around that is to learn the relationship between breathing and brain activity. It trained the model on simultaneous breathing and EEG recordings so that it learned to predict brain activity from breathing. A second component then used what the first had learned to detect antidepressant use.

Once trained, the system needs only breathing, captured by tracking the rise and fall of a person's chest with radio waves. The sensor never touches the sleeper.

## 62,606 nights of data

The team tested the model on 62,606 nights of sleep from 20,552 people across six datasets. About 1,800 of those people were taking antidepressants, roughly 8.8 per cent of the total.

Shown two nights of sleep, one with antidepressant use and one without, the model correctly told them apart about 84 per cent of the time. On a separate dataset it never saw during training, that rose to 87 per cent.

## Strongest on SSRIs and SNRIs

Performance was around 90 per cent for selective serotonin reuptake inhibitors such as sertraline and fluoxetine, and around 95 per cent for serotonin and norepinephrine reuptake inhibitors such as venlafaxine. It was lower for older tricyclic antidepressants and lowest for atypical drugs such as bupropion.

The model was not fooled by other psychiatric medications such as benzodiazepines, antipsychotics and anticonvulsants, or by sleep apnoea, body weight or depression itself. The signal grew stronger as doses increased. For one participant with detailed dosing records, about four consecutive nights of data were enough to reliably detect a change in dose.

## A year of nightly scores

In the in-home dataset, participants monitored nightly for a year or more showed the score rise when they started a drug, taper when they stopped and fluctuate when they took medication inconsistently, according to lead author Ali Mirzazadeh. That is the pattern the paper reports, and it is what a signal to a clinician would need to track.

The target is a known gap. Roughly half of people with major depression are no longer taking their medication as prescribed within six months of starting.

## Two uses, one study design

The researchers see two near-term uses. The first is an early signal to a psychiatrist that a patient may have stopped. The second is an objective adherence check in clinical trials, where silent discontinuation can make a drug look less effective than it is.

The study was retrospective, drawing on existing sleep data, and medication use in those datasets was largely self-reported. Mirzazadeh said a causal claim would need a prospective study. Retrospective accuracy on recorded nights is not the same as a warning that arrives in time to help.

## Not ready for the clinic

Roy Perlis of Massachusetts General Hospital, who was not involved, said the study is not ready for real-world application but shows the potential of standard machine learning on passive sensors.

The authors are careful about the boundary too. They say the system should be used only with explicit informed consent, as a supporting signal for a conversation with a clinician, not as a verdict on its own. A bedroom sensor that infers medication from breathing is a privacy claim as much as a technical one, and the paper's framing puts the clinician in the loop by design.

The next step the authors describe is a prospective study, which is also the step that would test whether the signal holds when someone is watching for it.
