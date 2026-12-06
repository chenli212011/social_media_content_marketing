# TikTok Watch-Through and Retention: Algorithm Signals, Creator Metrics, and Empirical Evidence

Research date: 2026-12-06. Budget used: about 38 web searches and about 63 tool calls, under the 50/90 cap. Scope: TikTok first; Reels and Shorts appear only for comparison. Hook and editing techniques are deliberately left out because other researchers cover them.

Source-quality legend used below: **[Official]** = TikTok, ByteDance, Meta, or Google first-party. **[Journalism]** = NYT, WSJ, TechCrunch, or similar. **[Peer-reviewed/academic]** = ACM, AAAI, KDD, or arXiv. **[Vendor]** = an analytics or marketing firm, usually with no disclosed methodology. **[Secondary]** = reporting about a source I could not open myself.

---

## Q1. What exactly does TikTok say, and what is credibly known, about completion and watch time as ranking signals?

### Takeaway
TikTok's own statements confirm that finishing a video and time spent viewing it are explicit prediction targets in For You ranking. TikTok has never published weights. The 2021 leaked "TikTok Algo 101" document (reported by NYT) shows a weighted sum of predicted likes, comments, plays, and *estimated playtime*, serving the business goals of "retention" (users returning) and "time spent". WSJ's 2021 bot experiment found that watch time and lingering, including rewatching and pausing, did more to shape recommendations than likes or shares. More recent academic data-donation work (CHI 2026) also found that likes and shares barely move the next recommendations. Anyone who says completion is "the #1 signal" with a specific weight is speculating.

### Cited Findings
**TikTok official statements**
- **[Official] 2020.** In "How TikTok recommends videos #ForYou" (June 18, 2020), TikTok calls finishing a long video a strong signal: "A strong indicator of interest, such as whether a user finishes watching a longer video from beginning to end, would receive greater weight than a weak indicator, such as whether the video's viewer and creator are both in the same country." It also says factors are "weighted based on their value to a user". Device and account settings "receive lower weight." Its named interaction examples are likes, shares, follows, comments, and content created. Video information covers captions, sounds, and hashtags. — [TikTok Newsroom](https://newsroom.tiktok.com/en-us/how-tiktok-recommends-videos-for-you)
- **[Official] Current transparency page (© 2025).** The page says the system predicts the probability that a user will "Spend a certain amount of time viewing a video", "Finish, skip, or favorite a video", and "Like, share, comment on, or mark a video as 'Not Interested.'" It then says: "By combining prediction scores for each of these interactions, we can arrive at an overall score for each video." Personalization draws on "Videos you've recently interacted with, including those you watched, finished, liked, or skipped." The page publishes no weights. — [TikTok Transparency Center: Recommendation system](https://www.tiktok.com/transparency/en/recommendation-system/)
- **[Official] Monetization.** In the March 18, 2024 Creator Rewards Program announcement, the payout formula weighs "originality, play duration, search value and audience engagement", and "Play duration accounts for both watch time and finish rate." This covers *monetization*, not ranking. It is still TikTok's clearest public statement that watch time and finish rate are tracked as quality measures. — [TikTok Newsroom, Mar 18 2024](https://newsroom.tiktok.com/introducing-the-new-creator-rewards-program)

**The leaked "TikTok Algo 101" document (NYT, Dec 5, 2021, Ben Smith)**
- **[Secondary/Journalism]** The document gives a "highly simplified" scoring equation: `Plike × Vlike + Pcomment × Vcomment + Eplaytime × Vplaytime + Pplay × Vplay`. P means a predicted probability, E an estimate (here, of playtime), and V a value weight. The system "gives scores to all the videos based on this equation." A TikTok spokesperson confirmed the document was authentic and said it was written to explain the algorithm to non-technical employees. Gizmodo could not obtain a copy. — [Gizmodo, Dec 6 2021](https://gizmodo.com/leaked-tiktok-doc-reveals-its-obvious-secret-to-an-addi-1848166901)
- **[Secondary]** The stated "ultimate goal" is adding daily active users, which the document links to two metrics: "retention" (whether a user comes back) and "time spent". The document also suggests penalizing videos from categories the user already watched that day (to keep the feed diverse) and penalizing videos that explicitly ask for likes. Video "quality" partly reflects the creator's upload rate and monetization. **The leaked document itself does not mention rewatches**; that detail comes from the WSJ test. — [DeepLearning.AI The Batch, Dec 15 2021](https://www.deeplearning.ai/the-batch/what-makes-tiktok-tick); [Gizmodo](https://gizmodo.com/leaked-tiktok-doc-reveals-its-obvious-secret-to-an-addi-1848166901)
- Note: I could not open the NYT original (fetch blocked), so these details come through secondary outlets.

**WSJ bot investigation (July 2021)**
- **[Secondary/Journalism]** WSJ ran 100 bot accounts with assigned interests. The bots lingered on or rewatched matching videos and skipped the rest. TikTok worked out their interests, in some cases in under 2 hours. WSJ concluded that watch time, including whether the user clicked away immediately, paused, or rewatched, was the most important signal, more than likes or shares. TikTok replied that bots do not represent real users, whose interests are more varied. — [Tubefilter, Jul 21 2021](https://tubefilter.com/2021/07/21/tiktok-recommendation-algorithm-wall-street-journal-guillaume-chaslot/); [The Batch](https://www.deeplearning.ai/the-batch/what-makes-tiktok-tick)

**ByteDance Monolith paper (2022)**
- **[Peer-reviewed workshop]** "Monolith: Real Time Recommendation System With Collisionless Embedding Table" (Liu et al., ByteDance; arXiv 2209.07663; ORSUM workshop @ RecSys 2022). The paper is about *infrastructure*: online training, a collisionless embedding hash table, and a real-time Kafka/Flink "online joiner" that pairs user actions with features. Its example actions are "click on an item or like an item etc." It **never mentions "watch time"** and **does not name TikTok**; it mentions "short-videos ranking" only in general terms and says it runs in BytePlus Recommend. Online training beat batch training: Criteo AUC was 79.80 vs 79.43 at a 30-min sync, and a production Ads model gained 14–18% AUC in an A/B test. — [arXiv/ar5iv 2209.07663](https://ar5iv.labs.arxiv.org/html/2209.07663)
- Relevance: Monolith supports the claim that ByteDance recommenders update on user feedback within minutes. It does **not** tell us how watch time is weighted.

**Independent academic evidence on signals**
- **[Peer-reviewed] CHI 2026, Masood et al., UIUC, "Counting How the Seconds Count".** The study combines 100 data donations (3.9M unique videos) with a 68-person browsing study. **Likes and shares did not noticeably change the next recommendations.** Watch time was concentrated: about 50% of daily watch time went to a user's top 5 content clusters, out of about 52.5 clusters recommended per day. Daily time on TikTok rose over time while the average like count of recommended videos fell. — [arXiv 2503.20030](https://arxiv.org/html/2503.20030v2)
- **[Peer-reviewed] CHI 2024, Zannettou et al., data donations.** 347 users and 9.2M views (2020–2022). Only about 10% of views came from followed accounts, and that share stayed flat even as follow counts grew from about 40 to 350. The authors infer, without proving it, that the algorithm limits followed content in order to maximize attention and retention. — [arXiv 2301.04945](https://arxiv.org/html/2301.04945v2)
- **[Peer-reviewed] Industry recsys literature (Kuaishou, Huawei/Renmin, ByteDance authors).** These papers treat watch time as the main objective in short-video ranking. The KDD '24 "Counterfactual Watch Time" paper says "improving customers' mean watch time (MWT) is the main target" and "watch time has been commonly employed as an indicator of user interest." — [arXiv 2406.07932 (KDD '24)](https://arxiv.org/html/2406.07932v2)

**Reels comparison**
- **[Official, via journalism]** In January 2025, Instagram head Adam Mosseri named watch time, likes, and sends as the top three Reels ranking signals. He told creators to watch average watch time, likes per reach, and sends per reach. — [Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-2025/738034/)

### Inferences
- The ranking score is a *multi-objective prediction*: P(finish), E(time spent), P(like), P(comment), P(share), P(skip), P(not interested), and so on, combined with value weights. Completion and watch time are named targets, not side effects. TikTok's 2020 wording, "finishes watching a *longer* video", suggests that finishing a long video counts for more than finishing a 7-second clip. That reading fits the duration-bias literature (Q4).
- The *rewatch* signal is supported by the WSJ bot study and by metric definitions that count replays: Ads "average play time … including any time spent replaying", and Dash Hudson retention can exceed 100%. TikTok has never officially confirmed rewatch as a ranking feature.
- Creator-facing blogs that rank "completion rate > watch time > shares > comments > likes" with point values (e.g., VEED) are invented. Nothing primary supports a specific ordering beyond "watch and finish behavior matters a lot and likes matter less than people think."

### Gaps
- No primary source gives numeric weights for the signals, and none says whether *rewatch* is a distinct ranking feature.
- I could not read the NYT original or the leaked document itself, so the details above are secondhand.
- The effect of the January 2026 US joint venture's algorithm "retraining" on watch-time weighting is unknown. The deal closed Jan 22, 2026; the US entity will retrain a licensed copy of the algorithm on US user data under Oracle oversight ([TechCrunch, Jan 23 2026](https://techcrunch.com/2026/01/23/heres-whats-you-should-know-about-the-us-tiktok-deal); [Times of Israel/AP](https://www.timesofisrael.com/tiktok-finalizes-deal-to-create-us-entity-and-retrain-algorithm-avoiding-ban/)). I found no measured data on how ranking changed afterward.

---

## Q2. What analytics do creators use, and how do they read retention graphs to find and fix drop-off?

### Takeaway
TikTok Studio, launched May 2024 to replace Creator Tools and Creator Center, shows these per-post metrics: total play time, average watch time, "watched full video" %, a second-by-second retention curve, the timing of likes, traffic source (For You, Search, Profile, Sound, etc.), and new vs returning viewers. The official documentation I could reach does little beyond naming the metrics; almost all guidance on reading retention curves comes from practitioners and vendors. The common heuristics are: some drop in the first 2–3 s is normal and a cliff there means the hook failed; a sudden mid-video dip means the content at that moment broke expectations; compare only videos of similar length; repeated drop-off points across many videos matter more than a single one. Advertisers get extra tools: second-by-second "Key Frame Analysis" in Ads Manager, and frame-by-frame graphs for competitors' ads in Creative Center Top Ads.

### Cited Findings
- **[Official]** TikTok Studio was announced May 24, 2024 for creators 18+. It replaces Creator Tools in the app and the Creator Center web app, and offers "insights into the performance of their account and content, as well as audience behavior and monetization." — [TikTok Newsroom, May 24 2024](https://newsroom.tiktok.com/helping-creators-bring-creativity-to-life-with-tiktok-studio?lang=en); Buffer notes the analytics match what "More insights" shows on an individual post — [Buffer](https://buffer.com/resources/tiktok-studio/)
- **[Official]** Creator Academy lists average watch time and "watched full video", the percentage of viewers who watched the whole video. The page did not render fully when fetched, so I confirmed it only through search snippets. — [TikTok Creator Academy: Analytics intro](https://www.tiktok.com/creator-academy/en/article/tool-analytics-intro)
- **[Vendor, detailed list, Sept 2025]** Sotrender lists these per-post metrics: total and average time watched; "Full video watched", defined as the share of viewers who started on a given day and reached the end; "Video view retention", the % of viewers still watching at each second; "When viewers liked the video", the exact second of each like; traffic sources (For You, Search, DM, Sound, with For You and Search usually dominant); new vs returning viewers; and followers vs non-followers. Its reading guidance: "A steep drop in the first 2–3 seconds is normal on TikTok"; a sudden later drop means the content there "stopped holding interest or missed viewer expectations"; and the like-timing chart shows which moments landed. — [Sotrender](https://www.sotrender.com/blog/2025/09/tiktok-post-analytics/)
- **[Vendor]** Comparisons must account for length. A 15-s video averaging 12 s did better than a 60-s video averaging 15 s. A creator rule of thumb is average watch time above half the video length, though this is "not a TikTok target". Watched-full % falls as length rises, so compare only similar-length posts. — [Post-Bridge](https://www.post-bridge.com/blog/tiktok-analytics); [Buffer](https://buffer.com/library/tiktok-analytics/)
- **[Vendor]** Metric definitions vary by tool. Agorapulse's "completion rate" is average watch time divided by duration, which is not the same as TikTok's "watched full video" %. — [Agorapulse](https://support.agorapulse.com/en/articles/8778560-tiktok-content-metrics-posts-performance)
- **[Vendor, retention-ratio definition]** Dash Hudson/Dash Social define TikTok "Retention Rate" as average time watched divided by video duration. It can exceed 100% when viewers rewatch. — [Dash Hudson benchmark PDFs](https://pages.dashhudson.com/hubfs/Benchmarks/2023/retail-industry-benchmarks-1h.pdf) (definition summarized via search; see also [eMarketer KPI page](https://www.emarketer.com/industry-kpis/tiktok-average-retention-rate))
- **[Vendor, practitioner diagnostics. Directional only, no sample disclosed]** OpusClip (Nov 2025): read the graph after every post. A sharp drop in the first 3 s means a weak hook. A drop around 8–10 s means the hook's promise wasn't followed up quickly. A collapse around 35 s in otherwise strong retention calls for a mid-video re-hook. — [OpusClip](https://www.opus.pro/blog/tiktok-length-format-retention-data)
- **[Vendor]** Shortimize: TikTok's chart shows second-by-second drop-off and the point of maximum drop-off. A steep fall at 3 s points to the hook; a dip at 15 s to lost momentum. Compare within length groups and across ≥10 similar videos. Retention charts exist **only for your own videos**; for competitors you see only public counts. — [Shortimize](https://www.shortimize.com/blog/compare-watch-time-tiktok-vs-reels-vs-shorts)
- **[Official, Ads]** TikTok Ads Manager definitions:
  - 2-second and 6-second video views.
  - "Average play time per video view … including any time spent replaying".
  - Views at 25/50/75/100%.
  - "Focused view": ≥6 s, or the full video if shorter than 6 s.
  - — [TikTok Ads Help: Video play metrics](https://ads.tiktok.com/help/article/video-play?lang=en)
  - Video Insights' "Key Frame Analysis" graph shows two chosen metrics "broken down in seconds" across the creative; the figures are estimates. — [TikTok Ads Help: Video insights](https://ads.tiktok.com/help/article/video-insights?lang=en)
- **[Official, competitor analysis]** In Creative Center Top Ads, any ad can be explored with "a second-by-second, frame-by-frame graph" to find "the most successful engagement moment". A vendor guide says the graph covers CTR, CVR, clicks, conversions, and retention, with CTR shown as an industry percentile. — [TikTok Ads Help: Top Ads](https://ads.tiktok.com/help/article/top-ads); [Moda](https://moda.app/blog/tiktok-creative-center)
- **[Vendor, ad hook metrics]** Common ad formulas: hook rate = 2-s views ÷ impressions; hold rate = 6-s views ÷ 2-s views. One source says no TikTok hook-rate benchmark has been published and advises comparing against your own account median. — [Billo](https://billo.app/blog/hook-rate/)
- **[Official, Search]** Creator Search Insights launched March 13, 2024. It shows topics people search for and has a "content gap" filter for topics searched often but covered by few videos. Search value feeds into Creator Rewards payouts. — [TikTok Newsroom, Mar 13 2024](https://newsroom.tiktok.com/creator-search-insights)

### Inferences
- In practice the diagnostic is two-dimensional: *where* the curve breaks (timestamp) and *how big* the break is relative to similar-length videos. The like-timing chart, the TikTok Studio counterpart to YouTube's "key moments," is underused as a source of positive evidence about what to keep or expand.
- Because creators can't see competitors' organic retention curves, competitor analysis is indirect. Creators infer from public view, like, and share counts and the visible structure of top videos. Ad Creative Center Top Ads is the only official place to see a second-by-second graph for other people's content.

### Gaps
- I could not reach an official TikTok support or Creator Academy page that explains how to *interpret* the retention graph, or the exact UI labels. Whether TikTok Studio currently shows a callout like "most viewers stopped watching at X" could not be confirmed; an exact-phrase search returned nothing.
- I found no official statement of when the per-second retention graph launched.

---

## Q3. What benchmark numbers exist for completion rate and average watch time, and how do they vary by length?

### Takeaway
No benchmarks are official. The credible numbers fall into two groups. *Brand* accounts see low watch-through: Dash Social's H1-2025 sample of 970 brands found that on average only about 10% of viewers finish a TikTok and they consume about 30% of it, and other Dash data cited by eMarketer gives 21–35% average retention by industry. *All-content, user-side* data looks much higher: in donated data, about 45% of views were watched to the end with 82% median "attention", because users' feeds contain many short videos. Completion falls steadily as length increases, but *absolute* watch time and reach rise with length. Buffer's 1.1M-video study found 60s+ videos had median reach of 432 and watch time of 11.3 s, against 194 and 3.1 s for 5–10 s videos. The widely repeated rules like "aim for 70% completion" have no disclosed data behind them.

### Cited Findings
**Brand and industry benchmarks (vendor panels)**
- **[Vendor, disclosed sample]** Dash Social, 2025 Social Media Benchmark Report: TikTok. The sample is 970 companies, Jan 1–Jun 30 2025. The report says: "On average, only 10% of users watch a full TikTok. Viewers typically consume about 30% of a video." It also gives an overall engagement rate of 4.0% ((likes+comments+shares)/views) and says reach grew 25% and views 26% over six months. — [Dash Social TikTok benchmark PDF (2025)](https://pages.dashsocial.com/hubfs/social-media-benchmark/2025/H2/tiktok.pdf) (text extracted from the PDF)
- **[Vendor via eMarketer, paywalled; figures from search snippets]** Dash Social data:
  - Q3 2026: travel led TikTok average retention at 34.6%, up from 29% in Q3 2025. Food & beverage reached 32.3%, up from 23%.
  - An earlier eMarketer item: audiences watch about 21% of the average *branded* video.
  - Another eMarketer item: viewers watch an average 31% of a brand's video, with media and entertainment highest at 34%.
  - Retention here means average % of the video watched.
  - — [eMarketer: TikTok retention improves…](https://www.emarketer.com/content/exclusive-data--tiktok-retention-improves-practical--experience-driven-videos-hold-attention); [eMarketer: viewers skip two-thirds of avg brand video](https://www.emarketer.com/content/tiktok-viewers-skip-two-thirds-of-average-brand-video); [eMarketer KPI page](https://www.emarketer.com/industry-kpis/tiktok-average-retention-rate). Caveat: the periods and samples differ, so the 21% and 31% figures aren't directly comparable.
- **[Vendor]** Socialinsider's 2026 benchmarks cover 40.7M videos from 257K brand accounts. Average engagement rate by views was 4.20% in 2025, up from 3.85% in 2024. No completion or watch-time metric is published in the open summary. — [Socialinsider](https://www.socialinsider.io/social-media-benchmarks/tiktok)

**User-side (data donation) baselines**
- **[Peer-reviewed] CHI 2024, 347 users, 9.2M views.**
  - 45% of views were watched to the end.
  - 24% were skipped before reaching 20% of the video, and 40% before 50%.
  - Median attention (view time ÷ length) was 82%.
  - No participant finished more than 65% of their videos; 70% of participants finished 30–50%.
  - Followed-account videos were finished less often (38–42%) than non-followed ones (44–46%).
  - Median daily time on TikTok was about 27 min (1,622 s), and about 90 videos were viewed per day.
  - — [Zannettou et al., arXiv 2301.04945](https://arxiv.org/html/2301.04945v2)
- **[Peer-reviewed] WebSci '26 companion.** "fraction of videos watched until the end rarely exceeds 60%" and stays stable over time. — [Coimbra Vieira et al., MPIDR listing](https://www.demogr.mpg.de/en/publications_databases_6118/publications_1904/journal_articles/exploring_the_limits_of_predicting_user_watching_behavior_with_short_form_videos_on_tiktok_8988/)
- **[Peer-reviewed] Cross-platform datasets.** Mean full-play ("complete ratio") was 17.5% on KuaiRand (Kuaishou), 45.5% on WeChat Channels, and 32.8% on an undisclosed industrial dataset. — [KDD '24 Counterfactual Watch Time, Table 1](https://arxiv.org/html/2406.07932v2)

**By length**
- **[Vendor, large n, correlational]** Buffer, Mar 17 2025, about 1.1M TikToks, median per bucket:

  | Length | Share of videos | Median reach | Median watch time |
  |---|---|---|---|
  | 5–10 s | 22.2% | 194 | 3.1 s |
  | 10–30 s | 33.7% | ~254 (implied) | not reported |
  | 30–60 s | 27.3% | 302 | 6.9 s |
  | 60 s–10 min | 12.3% | 432.5 | 11.3 s |

  The 60s+ bucket has +43% reach and +64% watch time over 30–60 s. Buffer gives no controls for account size or niche. — [Buffer](https://buffer.com/resources/longer-tiktoks-get-more-views-data/)
- **[Vendor]** Fanpage Karma, 32,000 TikToks over one month:
  - Completion rate "decreases roughly linearly" as length increases, and 0–10 s videos have by far the highest completion.
  - 0–10 s also has the highest reach per follower.
  - 30–90 s videos get about twice the interaction rate of very short or very long ones.
  - Reach drops significantly beyond 90 s.
  - About 72% of TikToks are under 60 s.
  - — [Fanpage Karma](https://www.fanpagekarma.com/insights/optimal-tiktok-video-length/)
- **[Vendor, NOT a study, labelled estimates]** ttcalculator's length table: about 89% completion at 7 s, about 55% at 30 s, about 8% at 10 min, and 16.9% for a 3-min video, which still yields about 30 s average watch. The site says these are "representative benchmark estimates, not the output of a proprietary study." — [ttcalculator](https://ttcalculator.net/learn/completion-rate-by-video-length/)
- **[Vendor, undisclosed sample]** OpusClip: 21–34 s videos average 62% completion vs 48% for >60 s, and "strong hooks keep 80–90% through 3 s". No methodology is given. — [OpusClip](https://www.opus.pro/blog/tiktok-length-format-retention-data)
- **[Secondary]** NP Digital's March 2025 study of 200 long-form videos found TikTok long-form videos average 26 s of watch time. I saw this only in a search snippet; the source page was blocked. — [Neil Patel](https://neilpatel.com/marketing-stats/video-watch-time/)

**Early-seconds benchmarks (ads, TikTok-commissioned)**
- **[Official/vendor research]** TikTok Marketing Science: 50% of ad recall and awareness impact occurs in the first 2 and 2.5 s respectively, and the first 6 s capture about 90% of cumulative ad-recall impact. In a MediaScience lab study (n=343, US, 18–45), ads on screen ≤6 s still delivered 38% of the recall of ads viewed ≥20 s. — [TikTok for Business: MediaScience study](https://ads.tiktok.com/business/vi/blog/mediascience-study-brands-memorable-tiktok) (figures via search summary)
- **[Peer-reviewed] HT '24.** Salminen et al. ran logistic regression on one e-commerce brand's TikTok ads (mean length 56.7 s). Most viewers left within the first quarter of the video. Drop-off did not correlate significantly with CPM, CPC, or CTR. — [ACM DOI 10.1145/3648188.3677048](https://doi.org/10.1145/3648188.3677048); [QCRI summary](https://acua.qcri.org/blog/engagement-patterns-in-tiktok-an-analysis-of-short-video-ads/)
- **[Unverified rules of thumb]** These have no methodology behind them; Billo, Shortimize, and OpusClip are among the sites repeating them:
  - "70%+ completion is good."
  - "60%+ avg retention excellent."
  - Thumb-stop of 50–60% is "good".
  - "71% decide within 3 s" (an Influencer Marketing Hub figure).

### Inferences
- The roughly 10% (Dash, brands) and 45% (CHI, all views) finish rates both hold up. They measure different populations: brand videos tend to be longer and are less personally targeted, while the user-side figure includes very short clips. A writer should present them as a range by context, not as one benchmark.
- Length has opposite effects on percentage and absolute measures. Completion % falls roughly linearly with length, while total watch seconds and reach rise in the 60 s+ bucket. Because TikTok's stated monetization factor is "play duration" (watch time *and* finish rate), the useful target for a 60 s+ video is high absolute watch time with no early cliff, not a high completion %.

### Gaps
- No official TikTok benchmarks exist for completion, average watch time, or 3-s retention.
- The full Dash Social, eMarketer, and Emplifi tables are paywalled. Rival IQ, Hootsuite, and Emplifi published no TikTok completion benchmarks that I could find; given the budget I did not search them individually.
- No credible, methodology-disclosed figure exists for *organic* 3-second retention on TikTok. The 3-s numbers in circulation are vendor claims.

---

## Q4. What does peer-reviewed research find about predictors of short-video completion?

### Takeaway
The strongest and most consistent predictor of whether a video is watched to the end is **video duration**. Two separate lines of work agree: the TikTok watching-behavior studies and the recommender-systems literature, which treats duration as a confounder that must be "deconfounded". Beyond duration, content features help moderately. Visual semantics and aesthetics, background audio, and titles and captions predict normalized watch percentage at a Spearman correlation of about 0.70 on Snapchat Spotlight. User demographics add little. Skips cluster very early, often within the first few seconds, and swipe timing is bimodal: right after playback starts or near the end. Creator popularity and on-screen text are associated with virality, though virality is a different outcome from completion.

### Cited Findings
- **[Peer-reviewed] WebSci '26.** Coimbra Vieira, Mousavi, Ayalon, Dash, Gummadi, and Zannettou ran a controlled TikTok playlist experiment and compared it with real-world data. In both, **"simple metadata, especially video duration," was the strongest predictor of watching to the end**. Adding demographics improved prediction only marginally, and the authors argue there is a fundamental limit to predicting this behavior. — [MPIDR / ACM DOI 10.1145/3795513.3810457](https://www.demogr.mpg.de/en/publications_databases_6118/publications_1904/journal_articles/exploring_the_limits_of_predicting_user_watching_behavior_with_short_form_videos_on_tiktok_8988/)
- **[Peer-reviewed] KDD '24, Zhao et al., Huawei Noah's Ark + Renmin.** "the completion of shorter videos occurs more easily than longer ones." Watch time is "truncated" by duration, which biases raw watch time as an interest signal. — [arXiv 2406.07932](https://arxiv.org/html/2406.07932v2)
- **[Peer-reviewed/preprint] Recommender-side duration-bias fixes:**
  - D2Q (Kuaishou, arXiv 2206.06003, 2022) predicts watch-time *quantiles within duration groups*; it was fully launched on the Kuaishou app. — [arXiv 2206.06003](https://arxiv.org/pdf/2206.06003)
  - DVR's "Watch Time Gain" standardizes watch time within duration bins. — [arXiv 2208.05190](https://arxiv.org/pdf/2208.05190)
  - Play Completion Rate (watch ÷ duration) is used as a surrogate interest label. — [arXiv 2308.08120](https://arxiv.org/pdf/2308.08120)
  - ShareChat found that a naive "successful watch" label pushes surfaced content toward very short or very long videos. — [CEUR-WS Vol-3590](https://ceur-ws.org/Vol-3590/short2.pdf)
- **[Preprint, Snap + CUHK, Sept 2024]** "Delving Deep into Engagement Prediction of Short Videos" (SnapUGC: 90K Spotlight videos, 10–60 s, more than 2K views each):
  - **Outcome measures.** The authors define the "engagement continuation rate" as P(watch > 5 s) and a normalized average watch percentage (NAWP). The two correlate at 0.926, and both are bimodal, which the authors attribute to fast swiping past uninteresting videos.
  - **Length.** Raw average watch percentage falls as duration rises.
  - **Feature gains, cumulative Spearman correlation on NAWP:**
    - visual features 0.625
    - plus background sound 0.636
    - plus title and description 0.651
    - plus captions 0.657
    - plus mid-level visual features 0.689
    - plus aesthetics 0.696
  - **Features that did not help.** Transcripts added nothing. Standard video-quality scores (MOS) correlated weakly with watch time (0.07–0.31).
  - — [arXiv 2410.00289](https://arxiv.org/html/2410.00289v1)
- **[Peer-reviewed] AAAI 2025, Lee, Park, and Lee, "Exploiting Fine-Grained Skip Behaviors for Micro-Video Recommendation".** The paper separates fast skips (strong negatives) from delayed skips ("less positive"). A search summary said most skips in the MVA and KuaiRand datasets occur within the first 5 s, but the abstract I fetched did not state that threshold, so treat it as unconfirmed. — [arXiv 2504.03107](https://arxiv.org/abs/2504.03107)
- **[Peer-reviewed, 2022]** Dashlet (a TikTok-like interface; 25 students and 133 MTurk workers) found users are most likely to swipe "soon after the video playback begins or at the tail end." — [arXiv 2204.12954](https://arxiv.org/pdf/2204.12954)
- **[Preprint, 2021 data]** Ling et al., "Slapping Cats, Bopping Heads, and Oreo Shakes". Using 400 labelled TikToks drawn from 28K, the authors compared viral and non-viral videos:
  - Creator popularity was the strongest predictor: creators with 10K+ followers made about 90% of viral videos vs 24% of non-viral ones.
  - On-screen text appeared in 67% of viral vs 30% of non-viral videos.
  - Wide shots were rare in viral videos (about 1% vs 17%).
  - Hashtags were weakly predictive (AUC 0.71).
  - Overall classifier AUC was 0.93.
  - The outcome is likes-based virality, not completion.
  - — [arXiv 2111.02452](https://ar5iv.labs.arxiv.org/html/2111.02452)
- **[Peer-reviewed] CHI 2026, Masood et al.** A content-embedding model predicts whether a user watches more than 10% of a video with about 70% accuracy. — [arXiv 2503.20030](https://arxiv.org/html/2503.20030v2)
- **[Peer-reviewed] HT '24.** Age groups differed in viewing behavior, while men and women behaved similarly; most viewers left in the first quarter of the ad. — [QCRI summary](https://acua.qcri.org/blog/engagement-patterns-in-tiktok-an-analysis-of-short-video-ads/)

### Inferences
- For creators, the research implies that completion % should always be read *conditional on length*. Platforms almost certainly normalize for duration internally, as D2Q, WTG, and PCR show. A long video with a "low" completion % is therefore not necessarily penalized relative to its own duration bucket.
- The bimodal watch distributions and early skips suggest that the first few seconds act as a binary gate (stay or swipe), and the rest of the curve measures sustained interest. That supports treating "≥5 s continuation" and "overall average % watched" as two separate KPIs. The Snap paper does exactly this, and TikTok's Creator Rewards uses >5 s as its qualified-view threshold.

### Gaps
- I found no peer-reviewed study that regresses TikTok completion on specific *first-seconds* features such as face in the first frame, text hook, or motion. The closest is the Snap SnapUGC work, which is not TikTok.
- The psychology and attention literature (e.g., "short-video addiction", attention span) was not searched because of budget and scope.

---

## Q5. What changed in 2024–2026, and how does it shift retention strategy?

### Takeaway
Between 2024 and 2026 TikTok deliberately moved toward longer content and Search. Specifically:
- It tested 60-minute uploads (May 2024).
- It said users spend 50% of their time on videos longer than 1 minute.
- It restricted Creator Rewards payouts to videos of at least 1 minute, paid on "play duration" (watch time plus finish rate) and "search value".
- It counts qualified views only above 5 s (For You), or about 30 s (Search, per secondary sources).
- It launched TikTok Studio and Creator Search Insights.
- It made unoriginal re-uploads ineligible for the For You feed.

In January 2026 the US business moved to a joint venture that is retraining the algorithm on US data, with unknown ranking effects. The strategic result is that monetizing creators optimize for absolute watch seconds and a flat curve after the hook on 60 s+ videos, not maximum completion % on very short clips.

### Cited Findings
- **[Official] Mar 18, 2024.** The Creator Rewards Program rewards "high-quality, original content that is over a minute long". Its formula weighs "originality, play duration, search value and audience engagement", and "Play duration accounts for both watch time and finish rate". TikTok also stated: "the TikTok community now spends 50% of their time on TikTok watching videos longer than one minute." — [TikTok Newsroom](https://newsroom.tiktok.com/introducing-the-new-creator-rewards-program); [Social Media Today](https://www.socialmediatoday.com/news/tiktok-announces-revamped-creator-rewards-program-to-incentivize-longer-u/710639/)
- **[Secondary, consistent across sources]** Creator Rewards rules:
  - Eligibility: age 18+, 10K followers, 100K views in the last 30 days.
  - Videos must be ≥1 min, original, and posted after joining.
  - Earning starts after 1,000 qualified For You views.
  - **Qualified views** are unique For You views **watched >5 s**, excluding paid, fraudulent, artificial, and "Not interested" views.
  - **Search views count if watched ≥30 s**, per secondary sources quoting the Creator Academy.
  - Rates are unpublished; creator-reported RPM is about $0.40–$1.00 per 1K.
  - — [ManyChat](https://manychat.com/blog/tiktok-creator-rewards-program/); [Metricool](https://metricool.com/tiktok-creator-next/); [Influencer Marketing Hub](https://influencermarketinghub.com/tiktok-creator-rewards/)
  - I could not confirm the 5 s and 30 s thresholds on a first-party TikTok page.
- **[Journalism] May 16, 2024.** TikTok confirmed a test of 60-minute uploads with "a limited group of users in select markets". It had also tested horizontal full-screen mode and scrub thumbnails, and added hold-to-fast-forward the year before. — [TechCrunch](https://techcrunch.com/2024/05/16/tiktok-upload-60-minute-videos)
  - Limit history: 1 min (2018), 3 min (2021), 10 min (2022), and a 30-min test in January 2024. — [Yahoo/Tubefilter coverage via search](https://www.tubefilter.com/2024/05/17/tiktok-tests-60-minute-videos/)
  - TikTok also reportedly said long-form creators "grow five times faster". That figure is company-reported and I did not verify it.
- **[Vendor]** By 2025, 60 s+ videos were 12.3% of Buffer's sample but had the highest median reach and watch time. — [Buffer](https://buffer.com/resources/longer-tiktoks-get-more-views-data/)
- **[Official] Mar 13, 2024.** Creator Search Insights launched; search value feeds into Creator Rewards. — [TikTok Newsroom](https://newsroom.tiktok.com/creator-search-insights)
- **[Official] May 24, 2024.** TikTok Studio launched. — [TikTok Newsroom](https://newsroom.tiktok.com/helping-creators-bring-creativity-to-life-with-tiktok-studio?lang=en)
- **[Official]** Community Guidelines (released Apr 17, 2024) make "unoriginal or reproduced content that does not have any new or creative changes" **ineligible for the For You feed**. Repeated violations can restrict a whole account. TikTok Studio's "Content Check Lite" flags eligibility issues before posting. — [TikTok Community Guidelines: Integrity & Authenticity](https://www.tiktok.com/community-guidelines/en/integrity-authenticity/); [Engadget](https://www.engadget.com/social-media/tiktok-content-check-tells-creators-if-their-videos-will-be-blocked-from-for-you-pages-110015168.html)
- **[Journalism] Jan 22, 2026.** The TikTok USDS Joint Venture closed. Oracle, Silver Lake, and MGX hold 15% each, and ByteDance keeps just under 20%. The US entity will "retrain" a licensed copy of the algorithm on US user data under Oracle oversight. — [TechCrunch](https://techcrunch.com/2026/01/23/heres-whats-you-should-know-about-the-us-tiktok-deal); [Fortune](https://fortune.com/2025/12/19/tiktok-agrees-u-s-joint-venture-deal-with-oracle-silver-lake-and-mgx/). Forrester expects ranking shifts, not a rewrite; that is a forecast. — [Forrester](https://www.forrester.com/blogs/tiktok-seals-the-deal-with-new-us-joint-venture)
- **[Vendor, trend]** Dash Social data via eMarketer shows TikTok average retention rising across industries from Q3 2025 to Q3 2026, with eMarketer crediting "practical, experience-driven videos". — [eMarketer](https://www.emarketer.com/content/exclusive-data--tiktok-retention-improves-practical--experience-driven-videos-hold-attention)
- **[Unverified]** Blogs claiming 2025–26 "rewatch weighting increases" or "eight major algorithm shifts" (ttcalculator, OpusClip "2026 predictions") are unsourced. OpusClip itself labels its claims "not confirmed changes from TikTok". — [OpusClip](https://www.opus.pro/blog/tiktoks-new-algorithm-2026)

### Inferences
- The monetization rules create two retention gates:
  1. Getting past 5 s, which is required for a qualified For You view. This raises the stakes of the opening even on long videos.
  2. Sustaining watch through a video of 60 s or more, where "play duration" is paid on watch time *and* finish rate.
- Search changes the shape of retention. Search viewers arrive with intent, so a search-optimized video can afford a slower open as long as it delivers the answer. The 30-s Search qualification threshold (if accurate) rewards that.
- Rewards require original content and the For You feed excludes unoriginal re-uploads. Reposting identical videos to "re-test" them is therefore riskier now than editing a new variant, for example with a new opening.

### Gaps
- I found no official 2025–2026 change to how For You ranking weights watch time.
- Whether the 60-min upload test ever rolled out broadly is unclear; I found no post-2024 confirmation.
- There is no measured data on the effects of the US retraining.
- The current official wording of the qualified-view thresholds (5 s / 30 s) could not be fetched from TikTok directly.

---

## Q6. What does the iteration workflow look like: testing hooks, reposting, analyzing competitors?

### Takeaway
The standard practitioner loop runs in six steps:
1. Post.
2. Wait for the data to stabilize, often given as 24–48 h; this comes from blog sources, not TikTok.
3. Read the retention curve for the hook cliff and mid-video dips, and the like-timing chart for peaks.
4. Compare against your own same-length median, not industry averages.
5. Change *one* variable, usually the opening, and publish a new variant.
6. Repeat until a pattern holds across several posts.

There is essentially no rigorous public evidence on hook A/B tests or repost effects; the evidence is anecdotal. On the paid side, TikTok provides real second-by-second tools: Ads Manager Key Frame Analysis and Creative Center Top Ads. Those are the most rigorous way to study competitors' attention curves.

### Cited Findings
- **[Vendor]** Change one variable per test (hook, edit, sound, or caption) and run each test at least 3 times, because a single result can reflect posting time or a trend rather than the change. — [ttcalculator A/B guide](https://ttcalculator.net/learn/tiktok-ab-testing-content/)
- **[Anecdotal]** One brand marketer reported the same video with different hooks getting about 4.3K vs about 257K views. This is a single, uncontrolled case. — [LinkedIn post (Ailis)](https://ca.linkedin.com/in/ailis)
- **[Vendor]** Look for drop-off points that repeat across several videos instead of reacting to one; review the first seconds first. — summarized from [Shortimize](https://www.shortimize.com/blog/compare-watch-time-tiktok-vs-reels-vs-shorts) and [OpusClip](https://www.opus.pro/blog/tiktok-length-format-retention-data)
- **[Official, constraint on reposting]** Unoriginal reproduced content without "new or creative changes" is ineligible for the For You feed. — [TikTok Community Guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity/). Vendor blogs claim identical reposts lose reach and recommend spacing variants 48–72 h apart; these are not controlled studies. — [TokPortal](https://www.tokportal.com/learn/tiktok-reach-dropped-after-reposting-same-video)
- **[Official, competitor analysis]** Creative Center Top Ads offers a second-by-second, frame-by-frame performance graph for other advertisers' ads. — [TikTok Ads Help: Top Ads](https://ads.tiktok.com/help/article/top-ads). A vendor notes that ads drop out after campaigns end, which limits long-term tracking. — [Segwise](https://segwise.ai/blog/tiktok-top-ads-dashboard-guide.md)
- **[Official, Ads]** Key Frame Analysis in Ads Manager plots chosen metrics per second of your own creative. — [TikTok Ads Help: Video insights](https://ads.tiktok.com/help/article/video-insights?lang=en)
- **[Official]** Use Creator Search Insights "content gap" topics to choose what to test, especially for search-led videos. — [TikTok Newsroom](https://newsroom.tiktok.com/creator-search-insights)
- **[Official]** TikTok Studio's App Store listing describes an "Inspiration feed" of top-performing videos with growth analytics, which gives indirect competitor and trend insight. — [App Store: TikTok Studio](https://apps.apple.com/us/app/6478151677)
- **[Vendor]** Retention charts are only available for your own videos; for competitors you see only public metrics. — [Shortimize](https://www.shortimize.com/blog/compare-watch-time-tiktok-vs-reels-vs-shorts)

### Inferences
- The research supports this measurement plan:
  - Track three separate measures: early retention (≥2–5 s), average % watched *within a length bucket*, and absolute average watch seconds for 60 s+ monetized videos.
  - Use your own rolling median as the baseline, because published benchmarks differ by 3–4× depending on population (Q3).
  - Treat reposts as edited new variants rather than duplicates, given the originality rules.
- The CHI 2026 finding that likes and shares barely shift next recommendations suggests watch-based metrics, not like counts, should be the main iteration KPI, while noting that likes and shares still enter TikTok's scoring formula.

### Gaps
- I found no controlled or published study of TikTok hook A/B testing or repost performance, so all such evidence is anecdotal or vendor-run.
- TikTok has no native organic A/B test feature for creators that I could confirm. YouTube has thumbnail and title testing; I did not search whether TikTok offers anything comparable.
- Hook and editing techniques were deliberately not covered, per scope.

---

### Overall coverage note
- **Fully covered:** official TikTok statements, the leaked document (through secondary reporting), WSJ, Monolith, CHI/WebSci/KDD/AAAI/Snap research, the Dash Social and Buffer benchmarks, Creator Rewards rules, and the 2024–2026 product changes.
- **Not covered or only partially covered, because of budget, paywalls, or blocked fetches:**
  - The original NYT and WSJ articles (blocked) and the full eMarketer tables (paywalled).
  - Rival IQ, Hootsuite, and Emplifi TikTok retention benchmarks: not searched individually.
  - Official TikTok help text on reading retention graphs: not found.
  - The psychology and attention literature on short video: not searched.
  - YouTube Shorts official "viewed vs swiped away" documentation: not fetched.
- **How to read the gaps:** "Not found" above means I searched and found nothing. "Not searched" means the budget or scope did not allow it.
