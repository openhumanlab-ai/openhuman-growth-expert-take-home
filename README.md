# Growth Expert · Full-stack AI engineering take-home

**Build a working AI web app that helps a growth lead make one decision.** You have up to six hours to build it and seven minutes to demo it live. We’ll run your app and try new inputs ourselves.

[Read the two-page assignment brief](Growth-Expert-Brief.pdf)

## The decision

> We’re making less money per new user. Our team wants 20% off the first year for everyone. I’ve got one engineer this week. What should we do?

Maya leads growth at Fretday, a fictional guitar-learning app. Her team needs to understand where money is being lost, what a fair peer comparison looks like, what to do first, how to hand the plan to an engineer and how to respond when a test result arrives.

Maya, Fretday, the meeting notes, support comments, peer benchmarks, cohort totals and experiment results were invented for this exercise. All data is synthetic. Use only the supplied case data.

## Before you start

1. Download this repository using **Code → Download ZIP** or clone it. Build in your own private workspace. Keep your solution private and submit it separately. Please don’t open a pull request here.
2. If you use AI coding assistants, start a dedicated session for this exercise. Save your prompts, visible replies and follow-ups as you go. The [submission checklist](#submission) explains how to redact and include them.
3. Choose your stack, interface and model. Connect the browser to a backend that reads the data, calculates the metrics and runs the agent. A local app is fine. We need the running product and source code. Slides, mockups and recordings alone don’t count.

## What we will try in the app

- Start the app using your README. Open a browser and run the Monday analysis through your backend.
- Inspect a number behind the agent’s recommendation, challenge its advice and copy or save the proposed plan.
- Add the later result and compare the original decision with the agent’s updated advice.
- Repeat with replacement files in the same format. The app must compute fresh results without source edits or manually rewriting the answer. A documented file swap and restart is fine.

## Two moments in the same account

1. Use [the Monday snapshot](data/01_monday.json) alone. It is 14 September 2026. The team has one engineer for a week. Record a recommendation before any later evidence is available to the application or model.
2. When you are ready, [the result file](data/02_result.json) advances the clock to 28 September. Add it to the same case. Show what the team knew before, what it knows now and what should happen next. The readout belongs to an existing test. It cannot tell you the outcome of an unrelated proposal.

Treat the files as two separate inputs. Give a real model a meaningful decision to make and show how you check it against the data. If the model is unavailable, surface the failure and label any saved example clearly. Keep keys on the server and out of the submission.

## Monday snapshot

`business` describes the offer and the decision. `periods` gives inclusive UTC dates for two consecutive 14-day windows of new customers. The recent window is the latest with complete follow-up. `as_of` is the date on which the information is available. All amounts are in USD. There are no exchange rates, taxes, fees or renewals to calculate.

Each row in `cohorts` groups different people by first eligibility date, mobile platform and acquisition channel. People appear in exactly one row. All outcome columns cover the first 14 days beginning on the eligibility date. In this dataset every payer viewed the offer and started checkout. Each person can pay or get a full refund at most once.

| Field | Meaning |
| --- | --- |
| `id` | Reference for this aggregate row. |
| `cohort_date`, `period` | First eligibility day and comparison window. |
| `platform`, `channel` | Platform and acquisition source at first eligibility. |
| `eligible` | All new people eligible for the annual plan, including people who never saw the offer. |
| `offer_viewers` | Eligible people with a recorded view of the offer. |
| `checkout_starters` | Viewers who tapped Continue. The store sheet may or may not have opened. |
| `payers` | People with a settled charge, including later refunds within the window. |
| `refunded_payers` | Payers with a full refund in that window. |
| `net_d14_usd` | Total first-payment receipts after those refunds for the entire row. |

**Business measure.** Use total net receipts divided by everyone eligible, including nonbuyers. Sum the numerator and denominator over the population of interest before dividing. A relative change is the difference divided by the earlier value. A change from 4% to 6% is 2 percentage points.

**Peers.** Each entry in `benchmarks` is a fictional distribution of app-level net receipts in USD. `window_days` and `denominator` define the metric. `p25`, `p50` and `p75` give the lower quartile, median and upper quartile across `peer_apps` music learning apps. The peer sets may overlap. A peer statistic is context, never a forecast for Fretday.

**Notes.** `evidence` contains dated accounts from different sources. Use their IDs to show which claims they support. Individual comments are illustrative. There is no survey sample or person-level join.

## Existing experiment and later result

`experiment` describes the scope, assignment, timing and agreed decision rule. The result’s `experiment_id` refers to that experiment. Its two `arms` are mutually exclusive. Each arm reports assigned people, payers, refunded payers, the amount kept per non-refunded purchase, and total net receipts. These people belong to a later cohort. Keep them separate from the Monday funnel.

- Compare the variant with control on net receipts per **assigned** person over 14 days, including nonbuyers.
- The refund measure is refunded payers divided by all payers in that arm. Its change uses percentage points.
- The agreed commercial rule uses observed values at full follow-up. Passing it makes the variant eligible for consideration in the tested segment. It does not prove repeatability or license a wider rollout. Explain any remaining uncertainty. A formal statistical test is optional.

## Submission

Spend up to six hours. Share a separate private repository or a source ZIP with your hiring contact. Include these deliverables.

1. **Working app and source code.** Include the frontend, backend, the prompts or instructions used by the running agent, and a small repeatable check for an important failure.
2. **Run instructions.** Include a short README with setup and run steps, how to replace the data, a sample configuration without secrets, key tradeoffs and any unfinished work.
3. **Prompting history.** Include an `ai-history/` folder with the AI assistant conversations you used to plan, build, debug or test the product. Include your prompts, the assistant’s visible replies and your follow-up instructions in chronological order. Name the tool for each session. If you used no AI assistant during development, state that in your README.

Use a native export or a chronological transcript in Markdown, text or JSON. Check the export for unrelated sessions, attachments and hidden metadata. An export is enough without a separate write-up. If your tool omits any exchanges, identify those gaps. Share only sessions for this exercise. Redact credentials, personal information, proprietary material and unrelated conversations before sharing.

Start your seven-minute live demo in the running app. We’ll then take the controls and discuss one design choice together. AI coding assistants are welcome. No hosting or paid service is required.
