# Previous TikTok research: watch-through and retention

This file combines two earlier research reports.

1. Part 1: TikTok watch-through retention tactics (hooks, structure, endings, algorithm and metrics)
2. Part 2: Craft techniques for watch-through (language, shots, framing, aesthetics, audio, text, editing)

Original reports remain in `reports/`; supporting notes are in `research_notes/`.

---

# Part 1

## Creators win watch-through in three places

Creators use three groups of techniques to keep TikTok viewers watching to the end. The first is **the opening gate (0–5 s)**: show the payoff or result first, put a person talking to camera on screen, open with motion, add on-screen text, start speaking early, and use a curiosity gap or bold claim. The second is **the sustained middle**: frequent visual change, cutting dead air, captions, open loops, and structured stories with escalating conflict. The third is **the ending**: an abrupt payoff with no outro, plus seamless loops that push average watch time past 100% of runtime. Almost every precise lift figure comes from vendors, but the stakes themselves are official. TikTok says it predicts whether a user will "finish, skip" or "spend a certain amount of time viewing" a video and combines those predictions into each video's score. Since 2024 it has also paid creators on "play duration", meaning watch time plus finish rate. The best-evidenced lever is not a technique at all. **Video duration is the strongest predictor of whether a TikTok is watched to the end**, so completion percentage only means something when compared within a length band. The evidence comes in four tiers. TikTok's own research is real but mostly about ads and from 2020–2023. Vendor datasets are large but observational. Peer-reviewed work rarely tests a specific creator technique. Creator folklore supplies most of the numbers people repeat. This report keeps those tiers separate throughout.

**How to read the evidence labels.** *Official* means TikTok, ByteDance, Meta, or Google first-party material, including research TikTok commissioned (Kantar, Lumen, Neuro-Insight, MediaScience, VidMob). *Academic* means peer-reviewed papers or preprints. *Vendor* means analytics or marketing firms; some disclose their sample size, many don't. *Creator* means a single creator's account of their own results. *Folklore* means an unsourced rule of thumb.

### Watch time and finishing are named ranking targets, and most views end early

Retention tactics matter because TikTok says outright that it predicts them. Its transparency page says the system estimates the probability that a user will "Spend a certain amount of time viewing a video" and "Finish, skip, or favorite a video", then combines these into an overall score ([TikTok Transparency Center](https://www.tiktok.com/transparency/en/recommendation-system/)). TikTok's 2020 explainer says finishing "a longer video from beginning to end" gets "greater weight" than weak signals ([TikTok Newsroom](https://newsroom.tiktok.com/en-us/how-tiktok-recommends-videos-for-you)). In 2021 the NYT reported on a leaked internal document, which TikTok confirmed was authentic. It showed a scoring formula that includes **estimated playtime**, serving the goals of user "retention" and "time spent" ([Gizmodo](https://gizmodo.com/leaked-tiktok-doc-reveals-its-obvious-secret-to-an-addi-1848166901)). The WSJ ran 100 bot accounts and concluded that how long a user lingers on or rewatches a video is the one signal TikTok needs to learn their interests ([Tubefilter](https://tubefilter.com/2021/07/21/tiktok-recommendation-algorithm-wall-street-journal-guillaume-chaslot/)). A 2026 CHI data-donation study found that **likes and shares barely moved users' next recommendations** ([Masood et al.](https://arxiv.org/html/2503.20030v2)). TikTok has never published weights. Any blog that ranks "completion > watch time > shares" with point values is inventing it.

Baseline viewing behavior shows what hooks are up against. In donated data covering 9.2M views, **45% of views reached the end, 24% were abandoned before 20% of the video, and 40% before the halfway point** ([Zannettou et al., CHI '24](https://arxiv.org/html/2301.04945v2)). Swipes cluster just after playback starts and near the end ([Dashlet](https://arxiv.org/pdf/2204.12954)). Brand content does much worse. Dash Social's sample of 970 brands found that **only about 10% of viewers finish a brand TikTok and the average viewer consumes about 30% of it** ([Dash Social 2025](https://pages.dashsocial.com/hubfs/social-media-benchmark/2025/H2/tiktok.pdf)). The pattern looks like a two-stage filter: first a stay-or-swipe decision in the first seconds, then a slower decline that measures sustained interest. The technique groups below map onto those two stages.

### The opening gate: show the payoff, a face, and motion

The best-supported opening techniques are **show the result first**, **a person speaking to camera**, and **motion in the first frame**. Each is backed by several independent sources, although most of those sources measure ads or Reels rather than organic TikToks.

TikTok's most-quoted figure comes from ads. Over 63% of its highest-CTR auction ads delivered the key message or product in the first 3 seconds ([TikTok For Business, 2020](https://ads.tiktok.com/business/th/blog/9-creative-tips-to-drive-auction-ad-performance)). That is a feature of top-CTR ads, not a rule for organic posts, and it is often misquoted as one. TikTok's Creative Codes deck calls the first six seconds "the hook" and says they capture **about 90% of ad-recall impact** ([Creative Codes](https://ads.tiktok.com/business/library/Creative_Codes_ENG.pdf)). The widely repeated "3-second rule" for organic content is therefore an extrapolation from ad research, not an official finding. Monetization rules give the early seconds an organic stake too. Secondary sources report that a qualified Creator Rewards view must last **more than 5 seconds**; this could not be confirmed on a first-party page ([ManyChat](https://manychat.com/blog/tiktok-creator-rewards-program/)).

A human presence early has the strongest data behind it. VidMob's analysis of 1,678 TikTok ads (7.3B impressions) found that direct-to-camera talking heads lifted two-second view-through rate (VTR) by **14%**, and that everyday people were **1.7× more likely to hook** viewers (the baseline is not stated; the context implies celebrity talent). Celebrities cut six-second VTR by 13%, and an on-screen logo cut it by 14% ([VidMob x TikTok](https://vidmob.com/resource/tiktok-hook-analysis)). Emplifi's Facebook Reels data breaks the opening into separate layers, shown below. The pattern is consistent, but this is a different platform with no published sample size ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)).

| Element in first 3 s (Facebook Reels) | 3-s retention | 10-s retention | Note |
|---|---|---|---|
| Speech starts | +11.7% | +24.7% | +6.6% at 30 s; largest effect |
| Text overlay | +5.1% | +7.6% | −6% at 10 s when combined with speech |
| Person on screen | +3.6% | +10.1% | −2.4% at 30 s, −7.4% reach |

The table shows that a face and voice win the gate, though a person on screen slightly lowers 30-second retention. Opening elements decide who stays, not whether they finish. Separately, Vista Social analyzed about 1.2M brand posts and found **human voice went with 14% higher TikTok engagement than each brand's own speechless videos, while music-only videos did 10–15% worse** (associations, which the source does not present as causal) ([Vista Social via MarTech Edge](https://martechedge.com/news/vista-social-study-finds-question-led-video-hooks-reduce-engagement-across-seven-social-networks)).

Visual reveals and motion are supported by creator-relative vendor data, which compares each video with the same account's usual performance. In Virlo's 21,633 storytime videos, first frames with motion had the **highest breakout rate (38.1%) but appeared in only 1.9% of videos**. Product-reveal first frames broke out at 37.9%. Text-on-screen first frames were the most common opening but performed only about average (26%) ([Virlo storytime](https://virlo.ai/tiktok-formats/storytime)). In OpusClip's 34,635 clips, product or outcome showcases were the top hook category at about 2× the views of the weakest type ([OpusClip](https://www.opus.pro/blog/anatomy-of-a-viral-tiktok-2026)). One pattern recurs across these datasets: **the most common opening is not the best-performing one**, which suggests that standing out within the feed is part of what works.

#### Verbal hook formulas have the weakest and most contradictory evidence

Curiosity gaps have the best support among verbal hooks. A preprint analyzing 46,605 TikTok hooks with machine learning found that curiosity and urgency phrasing beat direct-address and instructional phrasing in most categories, though its abstract reports no effect sizes ([Mishra, OSF](https://sciety.org/articles/activity/10.31235/osf.io/rj2mz_v1)). ShortsIntel's sample of 480 videos, skewed toward videos that were already performing well, found curiosity gaps beat the niche median in 7 of 10 runs, and problem hooks had median views of **1.97× the niche median** across 61 videos ([ShortsIntel](https://www.shortsintel.com/guides/viral-hooks)). Bold statements **beat question-led hooks on all seven networks** in Vista Social's study of 1.2M posts ([MarTech Edge](https://martechedge.com/news/vista-social-study-finds-question-led-video-hooks-reduce-engagement-across-seven-social-networks)). That finding cuts against widespread advice to "open with a question". Story-setup openers ("Let me tell you about the time…") show the same kind of contradiction. OpusClip says the lowest-performing hooks "tend to be" story-setup openers ([OpusClip](https://www.opus.pro/blog/anatomy-of-a-viral-tiktok-2026)), but they are the most common storytime hook in Virlo's data and perform in the middle of the pack there ([Virlo](https://virlo.ai/tiktok-formats/storytime)). Saying "you" in the first 5 seconds reportedly lifted purchase intent by 128% in a TikTok x CreatorIQ ad report ([Marketing Brew](https://www.marketingbrew.com/stories/2023/12/18/pay-attention-to-me-report-shares-brand-tips-for-catching-users-interest-on-tiktok)). The defensible conclusion is that **having some explicit, specific hook beats having none**, and which formula wins depends on niche and format. The OSF preprint itself concludes that success rests on an interplay of tone, rhetorical craft, and category norms, not on any single "magic phrase".

#### Layering only helps when every channel carries the same idea

Educators describe the strongest hooks as visual, spoken line, on-screen text, and sound all pointing at one idea, so the viewer understands it within about a second, with or without audio. Kallaway's process starts with the visual, then writes 2–4 spoken lines, then adds 3–5 words of on-screen text ([SozAI transcript](https://sozai.app/transcript/create-hooks-better-than-99-percent-people/)). Jenny Hoyos, a YouTube Shorts creator, says a hook must make sense "without even listening to it" ([Creator Science](https://creatorscience.com/podcast/jenny-hoyos/)). This is creator guidance, not tested findings. The only empirical hint is Emplifi's −6% 10-second retention when text and speech appear together, which is consistent with competing layers hurting rather than helping. No study tests layering as a combined effect on TikTok. The sound-on versus sound-off question also cuts in an unexpected direction. TikTok reports that 93% of users spend time on the platform with sound on ([TikTok Creative Center](https://ads.tiktok.com/business/creativecenter/quicktok/online/Power_Creative_Elements/pc/en)), so on-screen text there likely works more as an aid to pacing and comprehension than as a fallback for muted viewers.

### The middle: stimulation, open loops, and escalating structure

After the gate, creators rely on **frequent visual change, cutting dead air, captions, open loops, and narrative structure**. The principles have official and academic backing; the specific numbers almost all come from folklore.

TikTok's "Stimulation" code says that after the hook, "the best way to keep users engaged is to use editing techniques and additions". It claims that "fast scene changes draw users in early" and that "text pop-ups sustain high engagement", citing Neuro-Insight research TikTok commissioned. It also reports that suspense early in a story produced **+16% watch time** and that surprise produced **1.7× VTR**, citing a 2021 Lumen study of ads ([TikTok Creative Codes](https://ads.tiktok.com/business/library/TikTok_CreativeCodes_May2023.pdf)). TikTok's 2025 ad guidance adds transitions, stickers, and graphics "to retain engagement and view time", and recommends 5–10 words of text per second ([TikTok Ads Help](https://ads.tiktok.com/help/article/creative-best-practices?lang=en)). The ubiquitous rule of a "pattern interrupt every 3–5 seconds" has no rigorous source. OpusClip's claim of 58% retention with 4-second interrupts versus 41% for static talking heads is stated with no sample, method, or published dataset; the article's only stated basis for its figures is the author's own "500 videos", cited for a different claim ([OpusClip](https://www.opus.pro/blog/tiktok-length-format-retention-data)). The "every 4 seconds" figure attributed to MrBeast is advice from YouTube long-form applied to shorts ([Livecounts](https://livecounts.io/blog/youtube/how-mrbeast-uses-pattern-interrupts-every-4-seconds)).

Peer-reviewed work complicates the idea that faster is always better. A *Journal of Marketing Research* paper (one field dataset plus six experiments) found that **slow motion increases short-video virality** by making footage easier to process. The effect is strongest for pleasant content with subtle movement; fast motion helps only when viewers want excitement ([Stuppy, Landwehr & McGraw, JMR 2024](https://research.tilburguniversity.edu/en/publications/the-art-of-slowness-slow-motion-enhances-consumer-evaluations-by-/)). A *Communications Psychology* study found that rapid fragmented clips hold sensory attention but **impair deep encoding and next-day memory**, which matters for educational creators ([PsyPost](https://www.psypost.org/the-illusion-of-learning-from-short-videos/)). Hoyos's practice fits this. She describes "a rollercoaster of fast and medium-paced scenes", not a uniformly fast tempo ([vidIQ](https://vidiq.com/blog/post/how-jenny-hoyos-gets-10m-views-per-youtube-short)). Practice appears to be moving from "faster is better" toward "vary the tempo to suit the genre".

Open loops carry the strongest mid-video evidence outside TikTok's own research. Hoyos links the middle of a video with "but/so" conflict beats, so that each complication gives the viewer a new reason to stay ([vidIQ](https://vidiq.com/blog/post/how-jenny-hoyos-gets-10m-views-per-youtube-short)). Billion Dollar Boy's agency analysis of 5,000 creator-led assets found that content that "builds anticipation before a satisfying payoff" earned **+318% organic view rate on TikTok** and +83% engagement rate ([Billion Dollar Boy](https://www.billiondollarboy.com/news/brands-need-to-rethink-the-final-three-seconds-of-social-content)). Its sample size is disclosed but its method is not. Five experiments in *Frontiers in Psychology* found that **incomplete videos generated more interest than complete ones** through information-gap curiosity ([Frontiers 2024](https://frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2024.1374649/text)). That study used game-advertising videos and measured willingness to play, not TikTok retention. HubSpot ran an informal test on a new account: cliffhanger openers were **82% more likely to win a follow**, but completion was not measured ([HubSpot](https://blog.hubspot.com/marketing/psychology-hacks-for-making-engaging-videos)). Listicle and countdown completion claims of "65–75%" have no data behind them ([FluxNote](https://fluxnote.io/guides/youtube-shorts-listicle-format-2026)).

Captions and on-screen text have the oldest evidence base. In a hand-labelled sample of TikToks, **67% of viral videos had text guiding viewers, against 30% of non-viral ones**. Follower count was the strongest predictor, and the outcome measured was virality, not completion ([Ling et al.](https://par.nsf.gov/servlets/purl/10399977)). Facebook's 2016 internal tests found captions raised video-ad view time by **12%** ([Business Insider](https://www.businessinsider.in/Facebook-wants-advertisers-to-get-a-lot-better-at-silent-video/articleshow/50936233.cms)). TikTok's Creative Center reports that 71% of ads use text overlays ([TikTok Creative Center](https://ads.tiktok.com/business/creativecenter/quicktok/online/Power_Creative_Elements/pc/en)). Split-screen "sludge" content (a story over Subway Surfers gameplay) is real and widespread ([NBC News](https://www.nbcnews.com/tech/sludge-content-tiktok-escapism-rcna77037)). The claims of 55–72% higher watch time are attributed to tools that sell the format; the cited GhostShorts page sells a split-screen maker but, when rechecked, gave no watch-time figure or source ([GhostShorts](https://ghostshorts.com/blog/how-to-make-split-screen-videos-for-tiktok-2026)). A pre-registered preprint (two studies, N = 75 and 100) found no strong evidence that split-screen affected memory, and interest was, if anything, higher for non-split-screen videos in one study ([PsyArXiv via Sciety](https://sciety.org/articles/activity/10.31234/osf.io/wumxc_v1)).

Where to put the reveal is the most direct disagreement in the notes. Virlo's before/after advice ("Flash the after in the first second", which its data does not directly test), TikTok's official "Results first & work backwards" framework, and the hook evidence all favor **showing the outcome first** ([Virlo before-and-after](https://virlo.ai/tiktok-formats/before-and-after); [TikTok](https://ads.tiktok.com/business/en-US/blog/get-creative-6-storytelling-frameworks)). Billion Dollar Boy and Hoyos favor **saving the best for last**. One way to reconcile them, which nobody has tested, is to show the result early and hold back the best detail or moment for the end.

### The ending: cut the outro, pay off the promise, engineer the loop

Ending techniques aim either to finish on a payoff or to roll seamlessly into a rewatch. Both draw on how TikTok counts watch time.

Creators cut outros and end abruptly. Hoyos reports that **trimming one second off a video's end raised its retention from 83% to 88%** ([Creator Science](https://creatorscience.com/podcast/jenny-hoyos/)). This is a single creator's YouTube Shorts anecdote. Hoyos and Billion Dollar Boy both cite the peak-end rule from psychology as the reason to end on an emotional high. Billion Dollar Boy links a positive peak in the final 3 seconds to +34% brand awareness ([Billion Dollar Boy](https://www.billiondollarboy.com/news/brands-need-to-rethink-the-final-three-seconds-of-social-content)). TikTok's own ad guidance still says to end with a call to action ([TikTok Ads Help](https://ads.tiktok.com/help/article/creative-best-practices?lang=en)), which conflicts with the creator norm of no outro. Advice on how long to hold the final frame also conflicts: hold it 1–2 seconds, hold the result one full second, or trim hard.

Loops have the clearest mechanism. TikTok's ad metrics define average watch time as **"including any time spent replaying"** the video ([TikTok Ads Help](https://ads.tiktok.com/help/article/video-play?lang=en)). A short video that loops seamlessly can therefore show average watch time longer than its runtime. Two of Hootsuite's three 7-second test videos averaged **8.8 s and 8.2 s** of watch time; the third averaged 6.3 s ([Hootsuite](https://blog.hootsuite.com/experiment-7-second-tiktok-challenge)). Hoyos says that on her own channel a Short under 30 seconds needs over 100% retention to take off ([Creator Science](https://podcast.creatorscience.com/jenny-hoyos/)). The craft is tutorial consensus: match the first and last frames on a locked-off camera, write the closing line so it runs into the opening sentence, hide the cut behind a movement, and loop the audio cleanly ([CapCut](https://www.capcut.com/create/seamless-loop-videos-continuity-techniques); [Later](https://later.com/social-media-glossary/loop/)). Loop-rate figures in circulation ("up to 40% higher watch time", "28.3% loop rate") have no sources. Loops pay off most on clips of 20 seconds or less. YouTube now counts every start or replay as a Shorts view, but keeps monetization and Partner Program eligibility on a separate "engaged views" metric ([TechCrunch](https://techcrunch.com/2025/03/26/youtube-is-changing-how-youtube-shorts-views-are-counted)). That move suggests platforms see raw loop-inflated watch time as a weaker quality signal, though this is an inference.

### Length outweighs any single technique, and bait carries policy risk

Video duration is the strongest evidenced variable. A controlled TikTok playlist experiment, checked against real-world data, found that **"simple video metadata, particularly video duration," were the strongest predictors of watching to the end**. Demographics added little, and the authors say the results suggest fundamental limits to how well watching can be predicted ([Coimbra Vieira et al., WebSci '26](https://www.demogr.mpg.de/en/publications_databases_6118/publications_1904/journal_articles/exploring_the_limits_of_predicting_user_watching_behavior_with_short_form_videos_on_tiktok_8988/)). The two measures move in opposite directions, though. Fanpage Karma's 32,000 TikToks show completion falling roughly linearly with length ([Fanpage Karma](https://www.fanpagekarma.com/insights/optimal-tiktok-video-length/)). Buffer's 1.1M videos show TikToks of one to ten minutes earning a **median 11.3 s of watch time and 432 reach, against 3.1 s and 194 for 5–10 s clips** ([Buffer](https://buffer.com/resources/longer-tiktoks-get-more-views-data/)). Neither study controls for creator size. TikTok has also tilted the incentives. Creator Rewards pays only on videos over a minute, weighted by "play duration", and TikTok says users spend 50% of their time on such videos ([TikTok Newsroom](https://newsroom.tiktok.com/introducing-the-new-creator-rewards-program)). Recommender research from Kuaishou, a rival short-video app, describes a deployed system that corrects watch-time prediction for video duration ([arXiv 2206.06003](https://arxiv.org/pdf/2206.06003)). If TikTok does something similar, which it has not said, a long video's lower completion percentage is probably not penalized against its peers. Choosing a length means choosing which metric to optimize: very short clips for completion and loops, 60 seconds or more for absolute watch time and payouts.

Some tactics backfire or are penalized. TikTok makes content that "tries to manipulate people into… inflating likes or follows", and unoriginal reposts, **ineligible for the For You feed**; deceptive account behavior can get a whole account restricted, including from the feed ([TikTok Community Guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity/)). The leaked document reportedly penalized videos that explicitly ask for likes ([The Batch](https://www.deeplearning.ai/the-batch/what-makes-tiktok-tick)). Deliberate mistakes ("rage bait") worked for barista creator Ryan Gawlik, who reported that overall engagement rose **fivefold** after he began posting provocative content, and that videos with a planted error or a "fiery take" got **3–5× the reach and comments** of straightforward ones. Other creators called the practice a "race to the bottom" ([Insider via Yahoo](https://ca.news.yahoo.com/tiktok-creators-farm-rage-clicks-100000114.html)). No TikTok text names "watch till the end" as bait. Its risk is to viewer trust, and that risk is asserted by practitioners without data. Split-screen formats built on reposted clips are the most exposed to the unoriginal-content rule.

### Evidence strength by technique

| Technique | Strongest evidence | Tier | Confidence |
|---|---|---|---|
| Shorter duration lifts completion % | WebSci '26, CHI '24, KDD '24, Fanpage Karma, Buffer | Academic + vendor | High |
| Key message or result in the first 3–6 s | TikTok ad research, VidMob, Virlo, OpusClip | Official (ads) + vendor | Moderate–high |
| Person or face, speaking early | VidMob (1,678 ads), Emplifi (Reels), Vista Social | Official/vendor; partly not TikTok | Moderate |
| Motion or reveal in the first frame | Virlo, TikTok Creative Codes | Vendor + official (ads) | Moderate |
| On-screen text and captions | Ling et al., Facebook 2016, TikTok 71% stat | Academic (virality) + official, older | Moderate |
| Curiosity gap and open loops | OSF preprint, Frontiers 2024, Billion Dollar Boy, TikTok suspense +16% | Academic (indirect) + official + agency | Moderate |
| Bold claim over question hook | Vista Social 1.2M posts | Vendor | Low–moderate |
| Loops that push watch time past 100% | TikTok metric definition, Hootsuite n=3, Hoyos | Official definition + creator | Mechanism confirmed; size unknown |
| Abrupt ending, no outro | Hoyos anecdote, peak-end rationale | Creator | Low |
| Pattern interrupt every 3–5 s | OpusClip, EdicionVideoPro | Folklore | Low; JMR slow-motion evidence complicates it |
| Split-screen, progress bars, beat-synced cuts, countdowns | Vendor claims only | Folklore | Unsupported |
| Deliberate mistakes | Single creator via Insider | Creator | Works short-term; reputational risk |

### Gaps the notes record

The researchers recorded several **confirmed absences**, meaning they searched and found nothing. No controlled or organic A/B study isolates any single hook type on TikTok. No controlled test on TikTok isolates jump cuts, silence removal, zoom frequency, sound effects, progress bars, beat-synced cuts, or countdown placement. There is no statistic on how often loops occur or on average rewatch counts, and no seamless-versus-non-seamless test. There is no reliable data on whether duets, stitches, or comment-reply videos retain better than original posts. No study measures trust or follower loss after unfulfilled "wait for it" promises. No official TikTok page explains how to interpret the retention graph. There are no official completion or 3-second benchmarks and no TikTok numeric ranking weights. No published breakdowns of the openings of specific mega-creators (MrBeast, Keith Lee, Alix Earle) were found. No trending-sound versus original-audio study was found. No peer-reviewed study regresses TikTok completion on features of the first seconds; the nearest is Snap's Spotlight dataset.

Several sources were **found but not read**. Results of the Dost et al. (2026) jump-cut paper and the Lankots (2026) Tartu thesis on editing pace could not be retrieved (404 and timeout). The original NYT and WSJ articles were blocked, and the full eMarketer and Dash tables are paywalled. The Mainz rage-bait comment analysis had no findings available. The researchers also could not confirm on a first-party page the 5-second and 30-second qualified-view thresholds for Creator Rewards.

Other topics were **not searched because of budget or scope**. These include the psychology and attention literature on short video, Later, Sprout Social, Rival IQ, Hootsuite, and Emplifi retention studies (Dash Hudson was searched once without results), and Creator Academy storytelling pages for creators rather than advertisers. They also include problem–agitation–solution as a tested TikTok format, TikTok's enforcement statistics on engagement bait, Douyin creator literature, and how the January 2026 US joint venture's retraining of the algorithm changed watch-time weighting. A lack of evidence in these areas reflects unsearched ground, not a finding that nothing exists.

Much of the "TikTok" evidence comes from other platforms: Hoyos and Galloway on YouTube Shorts, Emplifi on Facebook Reels, Billion Dollar Boy on Instagram and TikTok combined. Most of TikTok's own figures are ad research from 2020–2023.

### Conclusion

Most of what is called retention technique turns out to be a single principle applied at different points in a video: **close the gap between what the viewer is promised and what they receive, fast and visibly**. Showing the result first, putting a face and voice on screen, chains of "but" complications, and abrupt payoff endings all apply it. The ideas that hold up best (curiosity gaps, suspense, the peak-end rule, fluency) come from psychology and TikTok's ad research. The precise percentages attached to them mostly come from vendors with something to sell. Creators should treat the techniques as hypotheses to test against their own retention curves. Those curves are visible only for a creator's own videos.

The second point is that TikTok's incentives have changed which retention metric matters. With payouts tied to play duration on videos over a minute, and duration dominating completion %, a long video that keeps a flat retention curve after the hook can be worth more than a 7-second loop that completes at 90%. Each tactic should be judged against videos in the same length band and the same monetization goal. Any blanket "70% completion" target ignores both.


---

# Part 2

## Clear speech and restraint beat maximal stimulation

The craft techniques with the best watch-through evidence are about **what the viewer hears and sees in the first seconds and whether the middle stays clear**, not about cinematography. Seven things have retention-grade support. Shoot **full-screen vertical 9:16** (+23% 10-second and +38.5% 30-second retention on Facebook Reels). Get **human speech going within 3 seconds** for talking content (+24.7% 10-second retention vs music-only). Put **a real person with an expressive face** in the opening, and keep logos and celebrities out of it. Shoot **native, creator-style footage that is technically clean** (at least 720p, no black bars). Keep **visual change moderate rather than maximal**. Use **on-screen text mainly when there is no speech to carry the content**. And cut fast in the opening, then **let the middle breathe** (slower pacing: +7.8% 30-second retention). Almost every one of those numbers is vendor or platform data, mostly from ads or Facebook Reels, and correlational. No published study regresses TikTok completion rate on word choice, shot size, camera angle, lighting, caption style, sound effects or transition type, because public TikTok data does not expose per-video completion. Academic TikTok and Douyin studies are large and rigorous but measure likes, shares, views or sales. Their most consistent finding is the **inverted U**: moderate speech rate, loudness, vocal arousal, shot count and visual complexity beat both extremes. Many "conflicts" in the folklore (fast vs slow cutting, music vs voice, captions help vs hurt, close-ups vs wide shots) disappear once you separate **what was measured** (2–6-second hook rate, 30-second retention, engagement, conversion) and **the format** (music-led aesthetic vs talking-head explainer). This report gives practical ranges and do/don't rules per craft dimension, each tagged with the strength of its evidence.

### Read every number by its source tier and its metric

This report builds on an earlier report and its notes (`reports/tiktok_watch_through_retention_tactics.md`), which covered hooks, mid-video structure, endings, loops, the algorithm and duration. Its key carry-over point is that **video duration is the strongest single predictor of finishing**, so any craft effect is second-order and should be judged within a length band. This report covers the craft layer underneath: language, delivery, shots, framing, camera, aesthetics, audio, text and editing.

Two labels go on every finding. The **source tier** says who produced it. The **outcome** says what was measured. A lift in clicks is not evidence about completion, and a lab comprehension result is not evidence about swiping.

| Source tier | What it means here | Typical weakness |
|---|---|---|
| **Academic** | Peer-reviewed papers, preprints, conference papers | On TikTok/Douyin almost always measures engagement, not completion |
| **Platform** | TikTok, Meta, Snap, Google material, incl. commissioned work (VidMob, Kantar, Lumen, MAGNA, Neuro-Insight) | Ad-focused, often 2020–2023, footnotes sometimes not visible |
| **Vendor** | Analytics or tool firms (Emplifi, Vista Social, OpusClip, Virlo, vidIQ) | Observational, methods often undisclosed, some sell the technique |
| **Creator / folklore** | Creator self-reports and unsourced rules | Untested; survivorship |
| **Adjacent** | Podcasts, articles, headlines, MOOCs, TED, broadcast | Transfer to TikTok is inference |

| Outcome tag | Includes |
|---|---|
| **Completion/retention** | Watch %, completion, 3/10/30-s retention, normalized watch percentage |
| **Hook rate** | 2-s or 6-s view-through rate (VTR), "continue past 5 s" |
| **Engagement/virality** | Likes, comments, shares, views |
| **Conversion** | CTR, purchase intent, sales |
| **Lab** | Comprehension, recall, eye-tracking, pleasure, perceived credibility |

The structural reason the evidence is thin: scrapers and TikTok's Research API expose views, likes, comments and shares, but not per-video completion. The only large, true watch-percentage datasets in the notes are user data donations — **82% median attention, 45% of views watched to the end, across 9.2M TikTok views** ([Zannettou et al., CHI '24](https://arxiv.org/html/2301.04945v2)) — and Snapchat's SnapUGC (about 90K Spotlight videos) ([Li et al., arXiv 2024](https://arxiv.org/html/2410.00289v1)). In SnapUGC, "continuing past 5 seconds" correlates **0.926** with average watch percentage. Holding the opening is most of the game, which is why hook-rate evidence matters even when it is not full completion. The best retention panel on specific craft features is Emplifi's 2026 dataset: **10,110 brand Reels from 704 Facebook Pages**, with no significance tests ([Emplifi](https://emplifi.io/resources/facebook-reels-data/); [Social Media Today](https://www.socialmediatoday.com/news/human-speech-and-presence-help-drive-reels-engagement/)). It is Facebook, not TikTok.

### Language and delivery: say it simply, to one person, with a human voice

#### Scripting: processing ease and open loops have the deepest (adjacent) support

No study isolates script wording against TikTok completion. The searches covered pronouns, readability, sentence length, tense, power words, numbers and Douyin "完播率/口播" practitioner terms, and found nothing. The best substitute is **adjacent media where attention itself was measured**, and it converges on a few rules.

**Berger, Moe and Schweidel** (*Journal of Marketing* 2023) analyzed **600,000+ reading sessions** and ran experiments. Easier-to-process language increased continued reading. Anxious, exciting and hopeful language held readers; sad language lost them. **More certain language can raise likes and shares, but emotions that make people feel certain hurt sustained attention** ([AMA summary](https://www.ama.org/2023/03/21/the-challenge-of-keeping-an-audience-engaged-how-language-shapes-attention/)). That last result separates "grab" language from "hold" language. A confident summary up front may earn shares and still lose watch time; holding uncertainty open keeps people watching.

Simplicity also wins A/B tests. Across **7,371 Washington Post and 22,664 Upworthy headline tests**, winners used common words, shorter sentences and fewer syllables, and journalists' own instincts did not prefer them ([Shulman et al., *Science Advances* 2024, via OSU](https://news.osu.edu/simple-headlines-attract-more-online-news-readers/)). Jargon lowers processing fluency even when defined ([Bullock et al. 2019](https://pubmed.ncbi.nlm.nih.gov/31354058/)) and reduces interest ([OSU 2020](https://news.osu.edu/the-use-of-jargon-kills-peoples-interest-in-science-politics/)).

Reading-level scores are not the target, though. Across 1,239 TED talks, LLM-rated **clarity and structure** correlated with views (r = .32 and .23), and in the 911-talk subset that also had Flesch Reading Ease scores, clarity beat readability (r = .32 vs .19) ([Segal et al., arXiv 2026](https://arxiv.org/html/2604.04583v1)). Spotify podcast data even found a *higher* grade level predicted 5-minute stream-through ([Reddy et al. 2021](https://ar5iv.labs.arxiv.org/html/2106.06605)), probably an opt-in, long-form listener effect. The same podcast data supports conversational scripting: **first- and second-person pronouns predicted continued listening, third-person predicted drop-off**, and swearing and "um/okay" were negative. Conversational markers ("you know", "kind of", "literally") were positive ([Reddy et al.](https://ar5iv.labs.arxiv.org/html/2106.06605)).

The creator canon matches this adjacent evidence but is itself untested. **Jenny Hoyos** targets a "5th grade and under" reading level, based on her own scrape of popular Shorts transcripts. She writes the hook, then the **last line**, then a two-line foreshadow, and her videos end abruptly (the host's observation). She self-reports about 95% average retention at about 34 seconds, and says trimming one second raised retention from 83% to 88% ([Creator Science Ep. 167](https://creatorscience.com/podcast/jenny-hoyos/)). She also notes that single words skew the readability score. **Kallaway** chains beats with "but/therefore" instead of "and then" so that conflicts keep loops open. He varies sentence length ("write music") and writes "as if you're talking to one close friend" ([SozAI transcript](https://sozai.app/transcript/become-master-storyteller/)).

On social-native data, vendor engagement figures favour **saying the point outright**. Bold statements gained +2% to +6% engagement and question hooks lost 2–9% across 1.2M organic brand posts on seven networks including TikTok; no TikTok-only figure is given ([Vista Social](https://vistasocial.com/research/social-media-content-performance/)). YouTube titles ending in a question drew 0.82× average views ([vidIQ](https://vidiq.com/research/youtube-title-formulas-study/)). These are engagement and view metrics. A preprint on 46,605 TikTok opening lines found **no magic phrase**: category norms dominated, and optimal hook length ranged from about 9 words (news) to about 90 (entertainment) ([Mishra, OSF 2025](https://sciety.org/articles/activity/10.31235/osf.io/rj2mz_v1)).

Emotional valence depends on genre. Positive sentiment cost German election TikToks about 10% of views ([arXiv 2509.10336](https://arxiv.org/pdf/2509.10336)), while positive vocal valence raised engagement on Douyin hotel videos ([Li et al. 2025](https://research.hanken.fi/en/publications/the-power-of-sound-the-impact-of-auditory-features-in-hotel-short/)).

#### Delivery: moderate-fast, varied, human, no dead air

Speech rate shows up positive across many adjacent outcomes: TikTok product-video **shares** ([Xiao, Li & Mou, *Internet Research*](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)), Douyin livestream **sales** ([Luo et al. 2025](https://ideas.repec.org/a/eee/joreco/v84y2025ics0969698925000396.html)) and podcast stream-through. The best-controlled short-video study complicates this. Across **6,152 Douyin hotel videos**, speech rate, pitch, loudness and arousal each showed an **inverted U** with engagement ([Li et al., *IJHM* 2025](https://research.hanken.fi/en/publications/the-power-of-sound-the-impact-of-auditory-features-in-hotel-short/)). A second study, of 12,842 Douyin product videos, found excessive vocal arousal caused "overload and irritation" ([MDPI JTAER 2025](https://mdpi.com/0718-1876/20/2/69)).

A Bilibili study found the *opposite* U shape for pitch and loudness ([Li et al., *DSS* 2026, via XJTLU](https://www.xjtlu.edu.cn/en/news/2026/05/research-achievement_chenwei-li)). Pitch and volume are therefore unresolved. The more stable lesson, from 188 TEDx Shorts talks, is that how emotion varies across a piece explains engagement better than its average level ([Sharma & Verbeke 2024](https://www.frontiersin.org/journals/communication/articles/10.3389/fcomm.2024.1431264/pdf)).

"Influencer speak" is mostly folklore. Uptalk to imply "something's coming", fast talk to force rewatches, and stressing extra words are all claimed by Adam Aleksic and coaches ([NPR 2024](https://www.npr.org/2024/01/31/1228067629/exploring-how-content-creators-speak-on-tiktok-it-s-known-as-influencer-speak)). The only empirical check found is a three-creator student project. Its results were mixed: popular videos used rising intonation *less* often for two creators and more often for the third, and its authors called the data inconclusive ([UCLA Languaged Life](https://languagedlife.ucla.edu/sociolinguistics/the-tiktok-influencer-voice-do-sociolinguistic-features-influence-the-success-of-tiktok-videos)).

Human voice is better supported than AI voice. Across **554,252 TikToks**, adopting AI voice lowered engagement, especially for established creators ([UBC News 2024](https://news.ubc.ca/2024/05/tiktok-users-more-productive-and-negative-when-they-use-ai-voice/)). Across 21,541 short videos, the AI-voice penalty was **concentrated in the "rising action"** stage ([Luo et al., ICIS 2023](https://aisel.aisnet.org/icis2023/user_behav/user_behav/24)). In experiments, human voiceover lowered cognitive load and raised purchase intent, and the advantage was larger *without* subtitles ([Wang et al., *JRCS* 2024](https://ideas.repec.org/a/eee/joreco/v81y2024ics0969698924003011.html)). None of these measured completion.

On fillers, vendors claim that removing "ums" and dead air "directly improves retention", with no numbers or methodology ([Quso](https://quso.ai/social-media-terms/filler-words)). Descript cautions that stripping every pause kills comedic timing ([Descript](https://www.descript.com/blog/article/how-to-remove-filler-words-but-know-which-to-keep)).

| Recommendation | Evidence tier | Outcome measured | Strength |
|---|---|---|---|
| **Do** use common words, short sentences, define or drop jargon | Adjacent academic (articles, headlines) | Continued reading; clicks | Strong in adjacent media; untested on TikTok completion |
| **Do** optimize for clarity and logical structure, not a Flesch score; treat "5th grade" as a rough guide | Adjacent academic (TED, podcasts) + creator | Views; listening | Moderate; the "5th grade" number itself is weak |
| **Do** hold uncertainty open with "but/therefore" turns until a late payoff; avoid front-loaded certainty | Adjacent academic + creator | Continued reading (certainty: more shares, less attention) | Moderate, inferential |
| **Do** address one person ("you/we/I"); avoid third-person narration as the default | Adjacent academic (podcasts) + platform ("you" in first 5 s: +128% purchase intent, [Marketing Brew](https://www.marketingbrew.com/stories/2023/12/18/pay-attention-to-me-report-shares-brand-tips-for-catching-users-interest-on-tiktok)) | Listening; purchase intent | Moderate, mixed metrics |
| **Do** state the point outright; **don't** open with a question | Vendor | Engagement; views | Moderate (vendor, consistent) |
| **Do** speak brisker than conversation but not at the extreme; vary energy rather than holding "hype" | Academic (Douyin, TikTok) + adjacent | Engagement, shares, sales; listening | Moderate; no TikTok words-per-minute optimum exists |
| **Do** use a human voice, especially through the build-up | Academic | Engagement, purchase intent | Moderate; not completion |
| **Do** cut "um/uh" and dead air; keep natural conversational markers and comedic pauses | Adjacent academic + vendor claims | Listening; lecture watch time | Moderate–weak |
| **Don't** expect valence rules to transfer across genres | Academic | Views, engagement | Moderate (genre-dependent) |

### Shots, framing and aesthetics: what is in frame beats how it is shot

#### Format and framing: full-screen vertical is the one strong visual rule

**Vertical 9:16 is the largest and most consistent visual effect**. Emplifi found +9.1%, +23% and +38.5% retention at 3, 10 and 30 seconds vs square or horizontal, plus +20.9% reach ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)). TikTok's 2021 auction analysis found **+91% conversion** for 9:16 vs black-barred video, and **+312% conversion** for 720p or higher ([TikTok Business blog](https://ads.tiktok.com/business/en-US/blog/creative-that-drives-conversions)). Vertical also predicted TikTok comments and shares academically ([Xiao et al.](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)).

Keep key content inside the UI safe zone. TikTok publishes template files rather than a single specification ([TikTok Ads Help](https://ads.tiktok.com/help/article/creative-best-practices)). A secondhand reading of its in-feed diagram for 1080×1920 is roughly **160 px top, 440 px bottom, 80 px sides** ([AdNabu](https://blog.adnabu.com/tiktok/tiktok-ad-specs/)). No study ties safe-zone compliance to retention; this is hygiene.

#### People, faces and gaze: they win the hook but not necessarily the middle

The strongest people-on-screen evidence is hook-rate data from **VidMob × TikTok's 2023 analysis of 1,678 ads (7.3B impressions)** ([VidMob](https://vidmob.com/resource/tiktok-hook-analysis)):

- A direct-to-camera talking head lifted 2-second VTR by 14%.
- Everyday people were 1.7× more likely to hook, while celebrities cost 13% of 6-second VTR.
- A product shot alone gained 17% and creator–product interaction 5%.
- An on-screen logo cost 14%.
- **Outdoor settings cost 26% of 6-second view time**. VidMob recommends intimate, personal indoor spaces.

In 2020 data, exaggerated opening expressions (such as surprise) beat neutral ones by **1.7× on 6-second view rate** ([VidMob 2020](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)).

That face advantage fades or reverses deeper into the funnel. Emplifi's "person on screen in the first 3 seconds" gained 3.6% at 3 seconds and 10.1% at 10 seconds, but **lost 2.4% at 30 seconds** and 7.4% reach ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)). VidMob 2020 found that a face filling **under 20% of the frame** produced +31% CTR, and that eye contact for **less than half** the video produced 1.7× CTR ([VidMob 2020](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)). Its cross-platform gaze study linked direct gaze to −6.67% view rate ([GlobeNewswire](https://www.globenewswire.com/news-release/2021/12/14/2352024/0/en/VidMob-Research-Reveals-That-Creative-Choices-Like-A-Model-s-Eye-Gaze-Have-Measurable-Impact-on-Ad-Performance.html)).

On Douyin, presenter-dominant "social" framing raised engagement but **lowered sales** ([Pan, Xia & Hou, JTAER 2026](https://mdpi-res.com/d_attachment/jtaer/jtaer-21-00200/article_deploy/jtaer-21-00200.pdf)). Across about 20,000 Douyin ads, sales rose when the product sat on the regions viewers engaged with, such as faces and novel activity (+1% placement score gave +2.58% revenue) ([Yang, Zhang & Zhang](https://marketing.wharton.upenn.edu/wp-content/uploads/2023/02/02.16.2023-Yang-Jeremy-PAPER.pdf)). The practical reading: **lead with the face, then hand attention to the substance**.

#### Shot size, angle and camera movement: little completion evidence, conflicting virality evidence

Shot size results conflict on virality. Wide shots were about 1% of viral vs 17% of non-viral TikToks in a 400-video 2021 sample ([Ling et al.](https://ar5iv.labs.arxiv.org/html/2111.02452)). Yet in **162,965 social-anxiety TikToks**, wide shots and "professional" looks were *positive* for views ([arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)).

First-person POV raised immersion and evaluations across four studies ([Peng et al., EMAC 2025](https://proceedings.emac-online.org/pdfs/A2025-126236.pdf)), but was less common among viral TikToks in 2021 ([Ling et al.](https://ar5iv.labs.arxiv.org/html/2111.02452)). Selfie framing alone was modestly negative for views, but **strongly positive when paired with self-disclosure** ([arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)).

Camera movement has only small lab results:

- A centred subject produced longer fixations and fewer saccades than one moving around the frame (n = 40) ([RealEye summary of Baig et al.](https://realeye.io/blog/post/the-gravity-of-the-center-what-grabs-attention-in-vertical-videos/)).
- Zoom-in persuaded better for activity content and zoom-out for site content ([Su et al., *Tourism Management* 2025](https://ro.ecu.edu.au/ecuworks2022-2026/7450)).

No study isolates handheld vs stabilized footage, front vs rear camera, rule of thirds, push-ins or lighting setups.

#### Aesthetics: technically clean, natively styled, and no special effects

SnapUGC is the only large study linking visual features to watch percentage. The biggest visual gain came from a **video-captioning model's mid-layer features** (SRCC 0.657 → 0.689), which this report reads as "what is happening" in the frame; the generated captions themselves added little (0.651 → 0.657). Human-aesthetic scores added a little (→ 0.696). **Predicted technical quality correlated only 0.07–0.31 with watch time**, and visual-emotion features slightly *hurt* prediction ([Li et al.](https://arxiv.org/html/2410.00289v1)).

Platform research favours native-looking video:

- Ads made for TikTok saw **27% longer viewing among new-to-brand viewers** ([MAGNA](https://magnaglobal.com/entertaining-and-authentic-tiktok-ads-perform-best-with-consumers/)).
- Lo-fi ads reportedly had 33% stronger consideration, though this was not re-verified on fetch ([TikTok Creative Center](https://ads.tiktok.com/business/creativecenter/insight)).

MAGNA says only that high production quality "is not a necessity" for native ads and "doesn't necessarily equal authenticity"; it does not say polish hurts. In the 162K-video study, "real" looks (SHAP ≈ +0.5) *and* professional production were positive, while **special effects (≈ −1.3)**, homemade, AI-generated and split-screen looks were negative ([arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)).

Colour studies agree on **brightness positive**. Saturation was negative on Bilibili ([Hong et al.](https://profile.cpce-polyu.edu.hk/en/publications/how-videos-color-hue-style-affects-influencers-with-different-fol-2/)) and excessive contrast negative on Instagram travel ([UNM / Son et al.](https://business.unm.edu/news/highlights/2025/04/unm-researchers-decode-the-science-of-scroll-stopping-travel-videos.html)). All of these measure engagement.

| Recommendation | Evidence tier | Outcome measured | Strength |
|---|---|---|---|
| **Do** shoot full-bleed 9:16; **never** letterbox | Vendor + platform + academic | 3/10/30-s retention; conversion; shares | **Strong** (multi-source, multi-metric) |
| **Do** shoot at ≥720p and keep text and faces inside the safe zone | Platform | Conversion; hygiene | Moderate (2021 ad data) |
| **Do** open on a real, everyday person with an expressive face, talking to camera | Platform/vendor (VidMob × TikTok) | 2-s and 6-s VTR | Moderate–strong for the hook |
| **Don't** open on a logo or celebrity | Platform/vendor | 6-s VTR | Moderate (single large dataset) |
| **Do** move from face to substance (product, process, demo) after the hook; **don't** let a large face and constant eye contact dominate the whole video | Vendor + academic (Douyin) | 30-s retention; CTR; sales | Moderate, inferred across metrics |
| **Do** prefer believable indoor, personal settings for ads | Platform/vendor | 6-s view time | Weak (single source) |
| **Do** look native but technically clean; **don't** use heavy special effects, AI-generated looks or TV-style repurposing | Academic (views) + platform (watch time, consideration) | Views; time watched | Moderate |
| **Do** keep footage bright, with moderate saturation and contrast | Academic | Engagement | Weak–moderate (not completion) |
| Shot size, POV, angle, handheld, lighting rig, rule of thirds | Conflicting academic, or none | Virality; lab | **No completion evidence**; choose by content |

### Audio: speech-first for explainers, music-first for loops, mix for clarity

The best retention-grade audio evidence is Emplifi's comparison of speech starting within 3 seconds vs music-only. Speech-first gained **+11.7%, +24.7% and +6.6% retention at 3, 10 and 30 seconds** and +8.8% on the sound-on 3-second view ratio. Music-only videos earned about **12% more replays**, and speech-first reach was 3.3% lower. 61.8% of brand Reels had no speech at all ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)). Vista's TikTok engagement data agrees directionally: any voice gave +14% and music-only −10%. **A narrator explaining on-screen content beats people talking to each other** (dialogue −3%) ([Vista Social](https://vistasocial.com/research/social-media-content-performance/)). Posts from the most popular creators US adults follow are twice as likely to contain speech as posts from the least popular (40% vs 20%) ([Pew Research 2025](https://www.pewresearch.org/short-reads/2025/02/18/what-we-know-about-tiktok-content-creators/)).

The main contradiction comes from VidMob's 2020 analysis of 1,400+ TikTok ads, which is older and covers ads only:

- **Music-only audio gave +51% 6-second view rate** vs voiceover with music or voiceover alone.
- **Brand-unique tracks gave +52%** vs licensed tracks.
- Music plus narration doubled conversion rate.
- Voiceover at 4+ words per second raised conversion 19% over 2–3 words per second.

([VidMob 2020](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)). These are different metrics, eras and formats. Music wins hook rate and replays in ads and aesthetic loops. Speech wins mid-video retention when the voice carries information the viewer wants.

TikTok's own sound research is mostly surveys and neuro-lab work. Its only watch-time claim is directional: "Sound on TikTok makes users less likely to skip, watch longer on average and feel more positive", with no numbers given (Hotspex 2021) ([TikTok Evolution of Sound Vol. 2](https://ads.tiktok.com/business/en-US/amp-blog/evolution-of-sound-volume-2)). Its "faster paced music" claim concerns **neuro memorability, not watch time** ([TikTok Creative Codes 2023](https://ads.tiktok.com/business/library/TikTok_CreativeCodes_May2023.pdf)). Older Google TrueView analysis linked happy, uplifting or mysterious music in the first 5 seconds with higher view-through, and calm music with more skipping ([Think with Google](https://thinkwithgoogle.com/consumer-insights/creating-youtube-ads-that-break-through-in-a-skippable-world)).

Several other audio findings have useful mechanisms but no completion data:

- **Beat-synced cuts** raised perceptual pleasure even when viewers did not consciously notice the sync ([Lin, Yeh & Shams 2022](https://escholarship.org/uc/item/1rq255xj)).
- Matching **vocal arousal to visual variation** raised engagement on Douyin ([MDPI JTAER](https://mdpi.com/0718-1876/20/2/69)).
- A **bright, harsh spectral centroid** lowered TikTok likes and comments ([Xiao et al.](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)).
- Poor audio quality makes identical research and speakers seem less credible and less likeable ([Newman & Schwarz 2018](https://researchportalplus.anu.edu.au/en/publications/good-sound-good-research-how-audio-quality-influences-perceptions/)). Yet only about 5% of viewers say they quit over quality ([ATD/TechSmith](https://www.td.org/insights/why-people-stop-watching-your-videos-and-how-to-stop-it)). Bad audio therefore costs trust more than it costs immediate swipes.
- Broadcast guidance puts background music **about 3–4 dB under speech**, with no lyrics or heavy percussion beneath dialogue. Non-native listeners need about 3 dB more clarity ([Salford](https://salford-repository.worktribe.com/OutputFile/1488623); [IOA](https://www.ioa.org.uk/system/files/proceedings/peter_mapp_intelligibility_of_tv_and_cinema_sound.pdf)).

"Brain rot" audio — 76% using music above 120 BPM and 64% using sudden volume jumps — correlates with **more views and shares but shallower comments**. Most of these videos are under 15 seconds, which mechanically inflates completion ([Tunca et al., *JBA* 2026](https://real.mtak.hu/243451/1/2006-article-p650.pdf)).

| Recommendation | Evidence tier | Outcome measured | Strength |
|---|---|---|---|
| **Do** start clear human speech within 3 s for explainers, tutorials, reviews and stories | Vendor (Reels) + vendor (TikTok engagement) | 3/10/30-s retention; engagement | Moderate (large, correlational, not TikTok completion) |
| **Do** use narration over visuals; **don't** default to two people chatting | Vendor | Engagement | Moderate–weak |
| **Do** use music-led audio for short aesthetic, dance or loop formats where replays matter | Vendor + platform/vendor (2020 ads) | Replays; 6-s VTR | Moderate |
| **Do** prefer distinctive or brand-unique audio over generic licensed tracks in ads | Platform/vendor (2020) | 6-s VTR | Weak–moderate (older) |
| **Do** duck music about 3–4 dB under voice; avoid lyrics under speech | Adjacent (broadcast) | Intelligibility | Moderate for intelligibility; no retention data |
| **Do** record clean, warm audio; **don't** use harsh, bright, clipped sound | Academic (credibility, likes) | Lab credibility; engagement | Moderate for trust; weak for swiping |
| **Do** cut to the beat in music-led edits | Academic lab | Pleasure | Mechanism only |
| **Don't** chase high-BPM, volume-spike "brain rot" audio for completion | Academic | Views (not completion) | Moderate that it lifts views; no completion evidence |
| Trending vs original sound, SFX "whooshes", silence, ASMR | Vendor blogs / folklore | Reach claims without datasets | **No completion evidence** |

### On-screen text: captions for access, overlays when there is no voice

Evidence that caption presence helps watch time is modest and old:

- An unpublished Facebook study is widely cited as **+12% view time** ([3Play Media](https://www.3playmedia.com/blog/captions-increase-viewership-for-facebook-video-ads/)).
- An Instapage A/B test found **+5%** ([Instapage](https://instapage.com/blog/closed-captioning-mute-videos)).
- 80% of people say they are more likely to finish captioned video ([Verizon/Publicis via 3Play](https://www.3playmedia.com/blog/verizon-media-and-publicis-media-find-viewers-want-captions/)).

The oft-quoted "85% watch with sound off" traces to 2016 publisher reports about Facebook video (via Digiday), not to TikTok. It conflicts with platform sound-on figures: a reported **93% for TikTok** ("93% of TikTok users spend time on the platform with sound on", seen only in a search excerpt of [TikTok's Creative Center](https://ads.tiktok.com/business/creativecenter/quicktok/online/Power_Creative_Elements/pc/en) page, which would not load; the [TikTok/Kantar](https://ads.tiktok.com/business/en-US/blog/kantar-report-how-brands-are-making-noise-and-driving-impact-with-sound-on-tiktok) post originally cited no longer shows its text and is otherwise known for a different figure, 88% calling sound essential), and over 75% of Instagram Reels views ([Meta](https://developers.facebook.com/blog/post/2024/11/07/unlock-the-power-of-reel-ads/)). Captions therefore matter more for comprehension, accessibility and non-native viewers than as a fix for sound-off viewing.

The most useful retention finding is **format-dependent**. Emplifi found text overlays raised retention on music-based Reels (**+4%, +6.6% and +9.8%** at 3, 10 and 30 seconds). On **speech-driven Reels they cut retention by 6% at 10 seconds and 4.5% at 30 seconds** ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)). Emplifi's own body text and summary table differ slightly. When the voice already carries the content, extra text competes with it; when there is only music, text *is* the content. The engagement studies split on captions:

- +9% TikTok engagement ([Vista](https://vistasocial.com/research/social-media-content-performance/)).
- On-screen text helps virality ([Ling et al.](https://arxiv.org/abs/2111.02452v1)).
- Subtitles *reduced* comments and shares on 6,606 Douyin brand videos ([Dong et al. 2026](https://researchportal.tuni.fi/fi/publications/what-leads-to-consumer-engagement-towards-short-form-videos-on-do/)).

The popular **"5–10 words per second" text rule** originates in VidMob's 2020 ad analysis: text at that speed gave **2.1× 6-second view rate** ([VidMob 2020](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)). TikTok's 2025 playbook restates it as an awareness lift, a metric mismatch ([Issuu](https://issuu.com/tiktokforbusinesseu/docs/tiktok_branding_playbook)). It is a hook-phase ad metric. Five to ten words per second is roughly 25–50+ characters per second, while subtitle eye-tracking shows **comprehension falls at 28 cps**, especially for non-native viewers ([Cambridge](https://cambridge.org/core/services/aop-cambridge-core/content/view/A7DB0CBF5910353143738CF9C1721317/S0142716421000503a.pdf/div-class-title-why-subtitle-speed-matters-evidence-from-word-skipping-and-rereading-div.pdf); [UEA](https://ueaeprints.uea.ac.uk/id/eprint/100082/1/6_Szarkowska_et_al.pdf)). Fast text can work as a short opening flash. It should not set the pace of captions for a whole explainer.

**Word-by-word animated ("Hormozi") captions have no controlled evidence for completion**. Animated captions are ubiquitous in tool output: 78.6% of viral-tier clips in OpusClip's 13.5M-clip sample use caption animation (the page does not say word-by-word). That is prevalence data from a tool whose captions are animated by default ([OpusClip](https://www.opus.pro/blog/anatomy-of-a-viral-tiktok-2026)). OpusClip's "23–40% watch time" claims and dev.to's "18–23%" figures have no methodology.

Independent research points elsewhere:

- **CHI '24** analysed 300 captioned TikToks and interviewed caption users. Users wanted captions "static, right there, simple, clean", in **black and white** (used by 87%), and in a fixed position. They disliked captions that move around the screen (34% do) or vanish too fast, and TikTok's bottom and right UI often covered captions ([McDonnell et al.](https://par.nsf.gov/servlets/purl/10558887)).
- Deaf and hard-of-hearing viewers preferred 6- and 12-word lines over single-word lines ([Clemson chunking study](https://andrewd.ces.clemson.edu/research/vislab/docs/perspectives.pdf)).
- Animated captions can add meaning, but some Deaf and hard-of-hearing viewers find them slow to process and overwhelming ([Kairos/Zdenek](https://kairos.technorhetoric.net/23.1/topoi/zdenek/introduction.html)).

| Recommendation | Evidence tier | Outcome measured | Strength |
|---|---|---|---|
| **Do** add burned-in captions that mirror speech | Platform (unpublished) + vendor A/B + survey + academic comprehension | View time (+5–12%); comprehension | Moderate, older |
| **Do** use text overlays as the main content channel in music-only or silent videos | Vendor | 3/10/30-s retention | Moderate |
| **Don't** pile extra text on top of a speech-driven video beyond the captions | Vendor | 10/30-s retention (−6%, −4.5%) | Moderate–weak (single source) |
| **Do** keep captions in one fixed, UI-safe spot, high-contrast white/black, 1–2 lines | Academic (CHI '24, chunking) | Preference; accessibility | Moderate for accessibility; no completion data |
| **Do** use fast opening text (5–10 words/s) only as a brief hook flash | Platform/vendor (2020 ads) | 6-s VTR | Weak–moderate; conflicts with comprehension research if sustained |
| **Don't** assume word-by-word animated captions raise completion; if used, keep them stable and not too fast | Folklore/vendor vs academic | None (completion) | **Untested**; accessibility evidence leans against single-word flashes |
| Font, outline, highlight colour, emoji in captions | Platform guidance only | None | **No evidence** |

### Editing: a fast first beat, a calmer middle, and moderate cut density overall

TikTok claims that **one cut per second in openings boosts watch time "up to 1.5×"**, with the footnote not visible ([TikTok Branding Playbook](https://issuu.com/tiktokforbusinesseu/docs/tiktok_branding_playbook)). Its Creative Codes say "fast scene changes draw users in early", citing neuro measures ([Creative Codes 2023](https://ads.tiktok.com/business/library/TikTok_CreativeCodes_May2023.pdf)). Its 2021 auction analysis found multiple scenes gave +38% e-commerce conversion over one continuous shot ([TikTok blog](https://ads.tiktok.com/business/en-US/blog/creative-that-drives-conversions)).

Against this, Emplifi found **slower overall pacing gave +7.8% 30-second retention** and a slower start +7.7%, at the cost of 4.3% engagement. Opening-pace effects on 3-second retention were "minimal" ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)).

Academic studies on cutting converge on an **inverted U**:

- **Shot count and pixel complexity** showed an inverted U with TikTok engagement ([Xiao et al.](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)).
- **Message sensation value**, driven by face duration, shots per second and brightness, showed an inverted U across Reels, 10,000 science TikToks and 4,492 kids' videos. In one example, the moderate version had about 12 shots per 60 seconds and the high version about 24 ([arXiv 2604.19995](https://arxiv.org/html/2604.19995)).
- **Frequent switching between framing types** reduced Douyin engagement and sales ([JTAER 2026](https://mdpi-res.com/d_attachment/jtaer/jtaer-21-00200/article_deploy/jtaer-21-00200.pdf)).
- **Rapid scene changes** hurt Instagram travel engagement ([UNM](https://business.unm.edu/news/highlights/2025/04/unm-researchers-decode-the-science-of-scroll-stopping-travel-videos.html)).

The one controlled cut experiment (Dost & Huang 2026, N = 242, a 20-second talking head) measured a field median of **0.33 cuts per second, roughly one every 3 seconds** (low 0.19, high 0.52). Second-hand summaries say seamless cuts helped only above a minimum frequency, with weakening benefit at high frequency. The full text returned 404, so this is unverified ([Marketing Trends Congress](https://archives.marketing-trends-congress.com/2026/pages/PDF/paper_professor_DOST_HUANG.pdf)). TikTok's one cut per second is therefore about 3× the field median, which makes sense only as an opening tactic.

Eye-tracking adds a mechanism (n = 16). On one 92-second educational TikTok without dynamic cuts, viewers kept returning to the **text area, which included the progress bar**. The author assumes they were checking how long was left; the bar was not measured separately. Fast, sensitive content produced fragmented, reactive gaze ([Novanská Škripcová 2026](https://communicationtoday.sk/wp-content/uploads/05_Novanska-Skripcova_CT-1-2026.pdf)). Slow motion raises liking and virality through processing fluency, particularly for pleasant, intricate motion ([Stuppy et al., JMR 2024](https://research.tilburguniversity.edu/en/publications/the-art-of-slowness-slow-motion-enhances-consumer-evaluations-by-/)).

"Brain rot" editing averages **4.7 transitions per 10 seconds vs 1.8**, and its higher views come with shallower engagement ([Tunca et al.](https://real.mtak.hu/243451/1/2006-article-p650.pdf)). Lab work finds fragmented clips impair learning ([PsyPost on *Communications Psychology*](https://www.psypost.org/the-illusion-of-learning-from-short-videos/)).

For B-roll, the only retention test is one long-form YouTube video. About 40% relevant B-roll gave about 84% completion, vs 66% for talking head only and 74% at 70% B-roll ([OpusClip](https://www.opus.pro/blog/does-b-roll-increase-watch-time)). That is a single creator with no statistics, but it fits the inverted U.

| Recommendation | Evidence tier | Outcome measured | Strength |
|---|---|---|---|
| **Do** cut briskly in the first seconds (up to ~1 cut/s) to win the hook | Platform | Watch time claim (unsourced); neuro | Weak–moderate |
| **Do** settle to roughly one meaningful visual change every 3–6 s in the body of talking or informational content; vary rhythm | Academic (inverted U, engagement) + conference experiment (second-hand) + vendor (30-s retention) | Engagement; 30-s retention | Moderate for "moderate beats maximal"; the specific range is extrapolated |
| **Don't** cut "as fast as possible" or keep switching framing type | Academic | Engagement; sales; memory | Moderate |
| **Do** remove pauses and errors with seamless jump cuts | Conference experiment (unverified) + adjacent | Engagement; lecture watch time | Weak–moderate |
| **Do** add relevant B-roll or visual change to avoid long static talking-head stretches, without burying the speaker | Single-creator test + lab mechanism | Completion (long-form); gaze | Weak |
| **Do** consider slow motion for pleasant, intricate motion | Academic | Liking; virality | Moderate (not completion) |
| **Don't** confuse "brain rot" view counts with completion | Academic | Views | Moderate |
| Zoom punch-ins, whip pans, meme inserts, motion graphics, transition types | Folklore / tourism lab | Persuasion; none | **No completion evidence** |

### Most conflicts dissolve by metric, funnel stage and format

The same rule of thumb tends to win on one metric and lose on another. The table sorts the main disputes by the outcome each side measured.

| Dispute | Side A (what it measured) | Side B (what it measured) | Reconciliation |
|---|---|---|---|
| Music-only vs speech | Music-only +51% 6-s VTR, TikTok ads 2020 ([VidMob](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)); music-only more replays | Speech +24.7% 10-s retention, Reels 2026 ([Emplifi](https://emplifi.io/resources/facebook-reels-data/)); voice +14% engagement ([Vista](https://vistasocial.com/research/social-media-content-performance/)) | Music for hook and replays in short loops and ads; speech for mid-video retention when it carries information |
| Fast vs slow pacing | 1 cut/s in openings, up to 1.5× watch time (TikTok, opening) | Slow pacing +7.8% 30-s retention; inverted U on engagement | Fast opening, moderate middle; different stages of the same video |
| Faces and eye contact | Talking head +14% 2-s VTR; expressive face 1.7× 6-s view rate | Face <20% of frame +31% CTR; person early −2.4% 30-s retention; presenter framing lowers sales | Face wins the hook; product and substance win retention and conversion |
| Text overlays | Help music Reels (+9.8% 30-s); help virality | Hurt speech Reels (−6% 10-s); Douyin subtitles cut shares | Text helps when it is the only content channel; competes with a voice |
| Animated vs static captions | Vendor assertions, no data | Caption users prefer static 1–2-line captions | Untested for completion; static is the safe default |
| Lo-fi vs polished | Native ads watched 27% longer; lo-fi +33% consideration | Professional look positive for views; low production lowers credibility | Separate axes: native *style*, clean *technique*; ad-like cues are the real negative |
| Wide vs close shots | Wide shots rare in viral TikToks (2021, likes) | Wide shots positive for views (2026, one topic) | Unresolved; genre-dependent; no completion data |
| Certainty and emotion | Certainty and negativity raise shares and clicks | Certainty lowers sustained attention; sadness loses readers | "Grab" and "hold" language differ; optimize for the metric you need |

The general pattern: **the hook stage (0–6 seconds) rewards salience** — faces, expressions, motion, fast cuts, music, punchy text. **The sustain stage (10–30+ seconds) rewards clarity and restraint** — a voice explaining, moderate pacing, fewer competing channels, substance on screen. **Engagement and virality metrics often reward the extremes** (negativity, high stimulation, brain-rot editing) that do not obviously translate into completion. Platform also matters: VidMob's 2020 figures predate many TikTok UI and algorithm changes, and Emplifi's are Facebook data.

### What the notes could not establish

The notes separate gaps that were **searched for and not found** from those **not searched or not accessible**. Only the first kind is evidence of absence, and even then only within the sources the researchers could reach.

**Searched, not found.** None of the following turned up:

- Any study correlating TikTok or Douyin **transcript features** with completion: pronouns, readability, sentence length, tense, power words or numbers. English and Chinese-language practitioner searches were included.
- A **TikTok words-per-minute optimum** tied to completion.
- Studies of accents, or of scripted vs authentic delivery, and retention.
- A same-video **script A/B test** (for example "and then" vs "but/therefore", or reading level).
- Any study regressing TikTok completion on shot size, camera angle, handheld vs tripod, front vs rear camera, lighting type, rule of thirds, push-ins or whip pans.
- An experiment isolating camera shake.
- Controlled completion tests of trending vs original sound, music BPM, SFX, deliberate silence, ASMR or microphone quality.
- Any TikTok-published effect size for sound on watch time.
- A platform test of beat-synced editing.
- Any controlled test of **animated word-by-word vs static captions** on completion, or eye-tracking of TikTok-style word-by-word captions.
- Evidence on font, outline, highlight colour or emoji and retention.
- Controlled completion evidence on zoom punch-ins, B-roll overlays, meme inserts, motion graphics, transition types or silence removal.
- A study manipulating cut rate against TikTok completion.
- Any CTA-wording and completion data. Only Vista's engagement data exists: an end CTA +4% vs none −3% ([Vista](https://vistasocial.com/research/social-media-content-performance/)).

**Not obtained (located but inaccessible or partial).** The researchers found these sources but could not read the parts that matter:

- Dost & Huang 2026 full text (404).
- Berger et al. 2023 effect sizes.
- The MDPI Douyin arousal paper (403).
- The Xiao et al. turning points (paywalled).
- Baig et al. eye-tracking numbers.
- Peng et al. POV effect sizes.
- "The Sound of Reels" (JHTR 2026) results.
- TechSmith's audio-quality test figures.
- The Utrecht vertical-subtitle thesis.
- The TikTok Creative Elements page (HTTP 500).
- The Creative Codes and Lumen footnotes behind the lo-fi and TikTok-First figures.
- The TikTok Branding Playbook's 1.5× footnote.
- The primary Facebook "+12% captions" study.

**Not searched (budget).** These sources were never looked at, so nothing can be said about them either way:

- CNKI Chinese-language databases for Douyin 完播率 studies.
- ISMIR proceedings.
- MicroLens and KuaiRec visual analyses.
- Dash Social, Socialinsider and fuller Vista/Virlo visual benchmarks.
- YouTube Shorts official creative, sound and caption guidance.
- TikTok Sound Lab studies after 2021.
- Kapwing, Submagic or Captions-app internal A/B data.
- Primary scripting material from Hormozi, Brendan Kane, Paddy Galloway and Kallaway's paid courses.
- Japanese and Korean short-video studies.
- Whip-pan and transition-specific data.

Researchers stopped at about 40–46 of a roughly 50-search budget per stream. The language stream stopped because results were becoming repetitive; the audio/text/editing stream stopped near its cap. The coverage above is therefore extensive but not exhaustive.

### Conclusion

The evidence reframes "craft" for completion. The levers that move watch-through are mostly **channel-management decisions**: which channel carries the content (voice, text or music), how many channels compete at once, and how stimulation changes between the hook and the body. Lenses, lights and caption animations matter far less. The repeated inverted U across speech rate, vocal arousal, shot count and visual complexity is the most transferable finding. It implies that the creator instinct to escalate everything — louder, faster, more cuts, more text — is optimizing for the grab and quietly taxing the hold. The SnapUGC result (content-understanding features add more to watch-percentage prediction than quality or aesthetic scores, in Snapchat data) points the same way: clean execution is a floor, and substance on screen is the ceiling.

Because almost no craft feature has been tested against TikTok completion directly, a creator's own analytics are the best available evidence. The highest-value tests are speech-first vs music-led openings, text overlay on vs off for talking videos, fast-open/moderate-middle pacing vs uniform fast cutting, and static vs word-by-word captions. Each should be compared **within a duration band**, reading 3-second, 10-second and 30-second retention separately rather than total views. A first-party or academic study of word-level scripting or caption style against completion would fill the largest gap these notes record.
