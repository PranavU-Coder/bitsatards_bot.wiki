# Preface

Personally I don't know where to start, but if I were to pinpoint a starting point to this project it was at the time me and [PixelHalide](https://github.com/PixelHalide) were discussing how to predict difficulty of MET-exam for his [site](https://www.rankpredictor.in/). 

While formulating and failures in the way, I decided to experiment with another entrance examination which is notorious for varying-difficulty each year and had enough datapoints for me to work on and experiment with and that exam was as you guessed it: _**BITSAT**_

(_also partially cause incase this experimentation grew more than it was intended to then lets say i knew r/bitsatards mods pretty well who would help me further help and promote my cause_)

So today, the experiment clearly grew a lot since it was started and is currently deployed on the intended server and there is a website that has been made for the same to increase outreach so maybe now is the time to pivot to how I formulated this and how exactly my bot works.

# Data Collection

Around 8th November I had started data-acquisition for this, the initial data was scrapped manually by creating spreadsheets from: [this site is inactive now](https://www.bitsadmission.com/fd/BITSAT_cutOffs.html) which took considerably long amount of time since before BITSAT-2022, exams were conducted out of 450 so I applied linear-scaling pre-2022 scores against 390:

```
score*390/450
```

so a score in 2021 which may have been lets say 300 would now be 260, This is **EXTREMELY** important to consider while making predictions cause without such scaling of data it will seem like for no reason the scores went down otherwise.

another approach is to have a column statically hard-coded with MAX_MARKS for years before 2022 and after 2022, this can be useful in situation that BITS Admission changes their maximum-attainable marks again in upcoming years, I still chose to linear-scaling because such scaling is extremely useful for observing **TRENDS** over the years via plot-viz.

after obtaining and scaling the data, I have uploaded the final [dataset](https://www.kaggle.com/datasets/pranavunni/bitsat-cutoff-dataset-2017-2025) on kaggle so I can comfortably make updates whenever needed.

Since then around December 20th while experimenting I hit a roadblock which was these **NEW** branches that BITS introduced in 2024-2025, since there were only 1-2 datapoints it is genuinely impossible for the model to make any reasonable generalizations or patterns which it can learn from and so the results of predictions were a tragedy, and I had to make a decision whether to keep those results or omit these branches since these results are genuinely horrible. There is a possibility to augment/artificially generate data to get datapoints for this but that proved to be extremely futile and tiresome, one can argue that maybe take the avg or median 'score' trend and make some generations on that basis _HOWEVER_ it is important to note that not each branch followed the same trend for a particular year making it an extremely arbitrary decision on me to decide which branch would possibly see an upwards or a downwards trend for a particular year in time.

<img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/e238028d-5a33-49c5-a32a-6e29cb3c5ba8" />

Take B.Pharma as an instance, it was at its highest around 2013, then slowly dropped and follows general trend during covid-years but instead increases 
<img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/9a817bdb-e12e-4e8c-b2a2-6a75dad4c97a" />

on the other hand take a look at CSE, it was at its highest around 2016, then remains constant around 320's to 330's and follows general trend during covid-years but experiences a sharp decline in 2025 

This can be observed for many branches when you contrast them against each other, thus it is quite evident that such assumptions for new branches would just prove to be illogical hence I made the decision to **OMIT** these newer branches.

A decision was made around the same day which was to extend the dataset to 2013 to get as many datapoints which was possible and would prove to be useful without causing _data drift_ which happened regardless anyways. All new data was again manually sourced from [collegepravesh](https://www.collegepravesh.com/engineering-colleges/bits-pilani/#cutoff) since that site where I originally sourced from had an unexpected PORT error and was cross-verfied against multiple sources to make sure the data-collected was accurate.

## Data Drift

A really brief section but still had to talk about this, so what exactly is this phenomenon and why is it important? Well it is important to understand that not all data is _equally important_ since there could be many factors that could realistically influence the datapoint which might/might not be accounted for necessarily and this can be observed with older data where it can rather negatively affect in 'regression-purposes' than help so leading to a degradation in final-prediction.

This can be seen in B.Pharma and M.Sc. degrees which had much higher cutoff scores before 2017 which could possibly reflect maybe in interest in those degrees at that time, so a score such as 200+ for b.pharma doesn't make sense for current year's worst-possible predictions since the interest in that branch is pretty-low in today's terms.

Another example is the MET exam. Pre-2024, rank was solely based on the MET-exam score. In 2024, they introduced a _BOARDS BAND-GAP_ system. This means a score of 140 in 2023 is fundamentally different from a score of 140 in 2024 because the target function (how rank is calculated) changed. Including pre-2024 data without adjustment would be redundant and just degrade the performance of the model. (This however leans more towards *Concept Drift* than data-drift)

There are thoughts of removing these redundant datapoints but that decision was never finalized.

# Situational-Predictions

This concept is inspired from how we normally consider this idea of +- 5/10 marks to cutoff, that in worst case bits pilani CSE cutoff might increase by 15 marks for instance. This was a step in the right-direction since this brought me closer to the concept of getting 'difficulty', now it is important to **REMARK** that there is no way to predict difficulty for entrance exams since I do not work in the bits-admission council to set papers and get an idea so the concept of three situations helps getting predictions for particular difficulty.

Initially I asked a peer who was really good at ML and in such regards how to proceed with this, which was where I arbitrarily assigned difficulty for each branch of every campus for each year. This is to get information on labels assigned and their ranges to make an approximate on that basis. The initial labels were "easy", "moderate" and "hard". However my assignment wasn't extremely accurate and it didn't really respect the trend of these branches.

Which finally led to do min-max scaling to get details more accurately, max-score ever ever recorded was assigned with 1.0  in "coefficient of difficulty" whereas the min-score ever recorded would be assigned to 0.0 in the same label.

This is useful especially to understand statistical-deviations in each branch, to get predictions for every situation I trained a model which was a polynomial regression of degree: 2 which was chosen since it had the lowest RMSE on test-dataset. the model itself doesn't matter as you can achieve these same scores by applying standard-deviation but the notebook is still preserved cause there are future-ideas on factors that influence BITSAT cutoff scores (discussed later in this wiki) and it would nice to work on top of an existing-notebook than from scratch.

For Most-Likely situation, I chose 0.5; For Worst-Case: 0.8 and Best-Case: 0.2.

Thus it is very likely to be inferred that this is "Quantile Estimation" or "Range Interpolation" in data-science terminology

If you want the absolute worst and best-case scenarios just check out 2016 and 2021/2022 cutoff scores

Worst Case

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/ed4d31ea-6079-46ce-a2fc-79d773a70079" />

Best Case

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/3b1f252b-7abb-4240-a634-72dba412ddf4" />

Finally as it would on website, this is not really a by-definition ML-model as the current feature-set is not enough to make definitive predictions for these purposes.

Which is why I consider this right now to be more of a **STATISTICAL-VALIDATOR** at the moment.

## Future Plans For Model

While I haven't started working on it yet, there were plans to include various features which majorly influence BITSAT scores.

Quite many were thanks to the recommendations of my [cracked friend](https://github.com/0xMukesh):

* JEE Mains
* Other important entrances such as: MET, UGEE
* BITS Fees over the years 
* Desirability index
* Other Misc. Factors (I have mostly grouped them right now cause I don't really know how to proceed with these)

(1) JEE Mains has the biggest role and maybe the biggest factor to what may affect bits scores each year, since mathematical deduction suggests this as every single person who has written bitsat has 100% written JEE mains prior, this means BITSAT cutoff scores are directly influenced by JEE mains scores as well, it is important to know the **NUMBER OF CANDIDATES** registered and **HOW MANY APPEARED** each year, the **PERCENTILE NEEDED FOR SITTING IN JEE ADVANCED** as these factors are major considerations to take in account. There are other factors such as how many students chose NIT/IITs over BITS since they are the main competitor to BITS campuses in terms of favor-ability but such data is not something that can really be dug upon. For now these two factors should be first accounted.

(2) Other entrances such as MET and IIIT also play a role as well in determining, although it can't be found how many of the candidates would write such exams alongside BITSAT which is why it is harder to consider this as a major factor but regardless there are many people who usually leave MIT CSE-Core for BITS circuital, same case with students who get CS at Thapar who leave their seat for the same reason since BITS is a more prestigious college in comparison, the other entrance which rivals BITSAT is UGEE. Again since it is harder to pinpoint how many candidates would have written both exams, thus it is hard to compute this effectively.

(3) A big factor many people look at BITS is its high-fees, for many years people would accept this high amount since it meant an elite-college and good curriculum and obviously high-return since BITS placements rival with those of top-IITs. So it is essential to factor in both the **ROI** (Return-on-Investment) and the Fees itself since it risen considerably in past few years, again it is hard to compute this factor compared to the ones mentioned above but it is important to take-in-account since many students end up not taking BITS even with a decent branch for the same reason that is that the fees are a bit too high (I know quite many acquaintances who did this).

(4) Now inside bits itself in campuses, not each branch and campus are valued the same. 
Now the general consensus for campuses is: Pilani, Goa, Hyderabad while for branches is (I'm not gonna take exact branch-names): CSE > Electronics-related branches > Chemical > Mechanical > Civil >= Dual-Degrees (with exception of M.Sc. Economics) and misc. branches such as manufacturing/b.pharma etc.

So it can be argued that for career-prospect wise people might pick something like Electronics & Instrumentation goa over mechanical in Pilani since circuital-branches are more valued than mechanical. However... as recently as 2025, mechanical in Pilani was valued at 235 over ENI in goa which was at 234.

People value Pilani campus much higher than other campuses and to take this in account as well, it is important to look at both **BRANCH_VALUE** and **CAMPUS_VALUE** as factors to compute as well, while many leave a decent college's CS program for circuital, many who don't get circuital or might get mechanical/chem choose not to take those branches and decide to stay in their college's program for same reason which is the value that degree and campus provides.

(5) There are other factors such as: seat-matrix (**EXTREMELY IMPORTANT**) and now one may wonder how does this help determining difficulty of paper itself and the answer is **YOU CAN'T**.

Paper-difficulty is something bits-admission council sets and even if you know the difficulty of the exam you can't effectively make a prediction from that. Lets take JEE Mains 2023 as instance which had near to 10 lakh registered candidates and papers were considered generally moderate and the cutoff-scores were also reasonable, in sharp-contrast 2024 had a lot of candidates nearing to 12.5 lakh registered candidates and exam papers were roughly on same level as previous year's, in some cases even harder than last year but the cutoffs **MASSIVELY INCREASED** so maybe candidates registered is a main factor right? not-quite, in 2025 it was said that there were about 13 lakh registrations. Now I personally haven't written exam for 2025 but cutoff scores **DROPPED MASSIVELY** with respect to 2024. So currently a statistical-validator helps in this situation when not many factors are taken in account since it accounts historically how high and how low a branch's cutoff scores can realistically vary by.

Bits has one more thing in contrast to NITs and that is no-attendance policy (well they do have an attendance policy, a tiny bit but it is far less strict than any other college) which makes them stand out so much more compared to the likes of IIIT and NITs.

But these factors are so hard to take in account for, it can be entirely dropped or maybe put in review once model-interpretability is done
# Limitations

Model's predictions are only as good as the data you feed it, now as I mentioned above, the knowledge of seat-matrix dating all the way back to 2013 would be a stepping-stone as it would help me understand how many candidates did make in BITS finally from each campus and in what branch. Unfortunately BITS doesn't reveal this information publicly and they are not subject to RTI since they are a private institution and neither do I know someone from BITS admission who could possibly get me this information.

Now I could look at placement-stats and make a rough assumption of how many students there would be in total then divide in accordance to BRANCH_VALUE but this would be in plain-ignorance of the fact that campus' placements often don't include students whose GPA don't meet the requirement to sit in placement, students who are interested in higher studies, students who might have chosen to apply off-campus etc etc.

Not having such valuable data is a detriment but I will have to work with what I have and can have possibly. There are many other factors I might have missed on but further introspection and experimentation will be the only solution and it is important to **NOTE THAT NO MATTER HOW ACCURATE THE MODEL IS IT CAN NEVER PREDICT THE EXACT SCORE**, that is simply not possible.

## Special Thanks

* [PixelHalide](https://github.com/PixelHalide)
* [Mukesh](https://github.com/0xMukesh)
* [Arkadeep](https://github.com/ObnoxiousOrca)
* [Comrade Cosmos](https://github.com/ComradeCosmos)

And everyone else who helped me on this formulation and project, this wouldn't have been possible alone.

### Author

- [PranavU-Coder](https://github.com/PranavU-Coder) 