# Language and Scripting Choices Associated with Higher Watch-Through on TikTok and Short-Form Video

Researcher notes, compiled 2026-12-06. Budget used: 40 web searches and about 66 tool calls in total, under the 50/90 cap. I stopped because new searches were returning mostly vendor blogs and repeats, not because I hit the cap. This file avoids repeating the hook material already in `../tiktok_watch_through_retention_tactics/hooks_openings.md` and covers language across the whole video.

**Evidence labels used throughout**
- **[A-ACAD]** Peer-reviewed or preprint academic work.
- **[A-PLAT]** TikTok, YouTube or Snap official or platform-commissioned research (mostly about ads).
- **[B-VEND]** Vendor datasets (Vista Social, Emplifi, OpusClip, vidIQ, Pew counts as a neutral survey/data organization).
- **[C-CREATOR]** Creator-educator prescriptions (folklore unless tested).
- **[ADJ]** Adjacent media: headlines, podcasts, lectures, TED, livestreams. Transferability to TikTok is my inference, not a finding.
- **Metric tags.** Each finding says what was measured:
  - **WATCH** means completion, % watched, retention, continued reading/listening, or watch percentage.
  - **ENG** means likes, comments, shares or engagement rate.
  - **VIEWS** means view counts.
  - **SALES/PI** means sales or purchase intent.

**The structural problem behind all of this.** Public TikTok data (scraping, the Research API) exposes views, likes, comments and shares, but not per-video completion or retention. So almost every academic TikTok/Douyin language study measures ENG, not WATCH. The few true WATCH datasets are:
- user data donations — [Zannettou et al., CHI '24](https://arxiv.org/html/2301.04945v2);
- Snapchat's SnapUGC watch-percentage dataset — [Li et al., arXiv 2024](https://arxiv.org/html/2410.00289v1);
- vendor retention panels on Facebook Reels — [Emplifi](https://emplifi.io/resources/facebook-reels-data/);
- adjacent-media reading or listening logs — [Berger et al. 2023](https://www.ama.org/2023/03/21/the-challenge-of-keeping-an-audience-engaged-how-language-shapes-attention/); [Reddy et al. 2021](https://ar5iv.labs.arxiv.org/html/2106.06605).

This is why the WATCH evidence for language features is thin.

---

## Q1. Which specific language features have empirical support linking them to completion or watch time (not just likes)?

### Takeaway
Very few language features have been tested directly against short-video completion. The best WATCH-grade evidence is adjacent:
- **Easier-to-process language holds attention.** Strong in 600K reading sessions; consistent with headline A/B tests and with Hoyos's 5th-grade rule.
- **Arousing emotion (anxiety, excitement, hope) holds attention; sadness and certainty lose it.**
- **Faster speech and first/second-person pronouns predict continued listening** (podcasts). Swearing and "um/uh" predict drop-off.
- **Clarity and structure beat raw readability scores** (TED).

On TikTok-native data, the WATCH-tagged signals are mostly about *having* speech (a narrator explaining) rather than about specific words. Most word-level TikTok findings (emotion, negativity, curiosity, urgency, AI voice) are ENG or VIEWS, not completion.

### Cited Findings

**A. Short-video data that measures watch or retention directly**
- **Speech present at all [B-VEND, WATCH, Facebook Reels].** Brand Reels where speech starts within 3 seconds:
  - retention +11.7% at 3s, +24.7% at 10s, +6.6% at 30s;
  - replays −10.6% and reach −3.3%;
  - 61.8% of brand Reels have no speech.
  - Text overlays on speech-driven Reels: −6% 10s retention and −4.5% 30s retention. On music Reels, overlays help (+9.8% at 30s).
  - Published Mar 19 2026, no sample size, correlational — [Emplifi](https://emplifi.io/resources/facebook-reels-data/)
- **Pacing [B-VEND, WATCH].** Slow overall pacing: +7.8% 30s retention. Slow start: +7.7% 30s retention, but −4.3% engagement. Emplifi says "pacing had minimal impact overall." This cuts against the "always faster" folklore, at least for 30-second retention on Reels — [Emplifi](https://emplifi.io/resources/facebook-reels-data/)
- **Transcripts did not help predict watch percentage [A-ACAD, WATCH, Snapchat].**
  - About 90K Snapchat Spotlight videos (10–60s). Outcome: normalized average watch percentage.
  - Adding title/description text: +0.015 SRCC. Adding video captions: up to +0.032.
  - Adding **speech transcripts gave no improvement**. The authors attribute this to only about 30% of videos having usable transcripts.
  - The model also shows a 0.926 correlation between "continuing past 5s" and average watch percentage, so holding the opening is most of the game — [Li et al., arXiv Sept 2024 / ECCV challenge](https://arxiv.org/html/2410.00289v1)
- **Baseline [A-ACAD, WATCH].** Across 9.2M TikTok views from 347 data donors (2020–22): median attention is 82% of video length, and 45% of views are watched to the end — [Zannettou et al., CHI '24](https://arxiv.org/html/2301.04945v2) (in the earlier hooks file).
- **Talking-head ads [A-PLAT, WATCH-proxy].** Direct-to-camera talking head: +14% two-second view-through rate across 1,678 TikTok ads — [VidMob x TikTok](https://vidmob.com/resource/tiktok-hook-analysis) (in the earlier hooks file).
- **Audio mix in ads [A-PLAT/B-VEND, WATCH-proxy].**
  - Music-only audio: **+51% 6-second view rate** vs voiceover+music or voiceover-only ads. This conflicts with the organic-brand Vista and Emplifi data below. TikTok/VidMob partner data, no sample size — [VidMob insights via TikTok for Business search result](https://www.tiktok.com/business/es/blog/vidmobs-data-driven-insights-to-supercharge-ad-creative-on-tiktok) (I could not render the article body; figure from search snippet).
  - TikTok's 2022 creative-element audit: voiceover in 39% of ads, text-to-speech in about 20%, music in 63%. Voiceovers "show stronger recall than other non-music methods" — [TikTok Creative Center, "Power of Creative Elements", Nov 2022](https://ads.tiktok.com/business/creativecenter/quicktok/online/Power_Creative_Elements/pc/en) (page returned HTTP 500 when fetched; content per search snippet).

**B. TikTok/Douyin word-level and tone findings (mostly ENG/VIEWS, not WATCH)**
- **Voice and narration [B-VEND, ENG, TikTok].** About 1.2M organic brand posts, Aug–Oct 2026, each compared with the same brand's other posts:

  | Audio type | Engagement vs no voice |
  |---|---|
  | Any voice | +14% |
  | Voiceover | +5% |
  | Voiceover + music | +4% |
  | Dialogue | −3% |
  | Music-only | −10% |

  - Presenter speaking to the viewer: +9%. On-screen captions: +9%.
  - Question hooks: −2% to −9% across networks. Bold, direct statements: +2% to +6%. "Saying the point outright works better everywhere."
  - Vista's interpretation: **a narrator explaining on-screen content beats people talking to each other.**
  - The report does not analyze spoken or on-screen wording — [Vista Social report](https://vistasocial.com/research/social-media-content-performance/)
- **Negativity [A-ACAD, ENG + VIEWS, TikTok].** In the 2025 German election, TikTok videos with positive sentiment received 10.5% fewer views, 10.9% fewer likes and 15.2% fewer shares. This is political content — [arXiv 2509.10336](https://arxiv.org/pdf/2509.10336)
- **Positive valence [A-ACAD, ENG, Douyin].** The opposite holds in hotel videos: more positive emotional expression raised engagement — [Li et al., *Int. J. Hospitality Mgmt* 2025](https://research.hanken.fi/en/publications/the-power-of-sound-the-impact-of-auditory-features-in-hotel-short/)
  - **Conflict:** valence effects depend on genre. Politics and news reward negativity; brand and lifestyle reward warmth. Consistent with that, Vista found "warm and inviting" videos +20% on TikTok engagement, though they make up only 1–2% of videos — [Vista](https://vistasocial.com/research/social-media-content-performance/)
- **Emotional arousal is inverted-U [A-ACAD, ENG, Douyin].** Across 12,842 product-recommendation videos from 170 influencers, moderate vocal and emotional arousal maximized interaction, while excessive intensity caused "overload and irritation" — [MDPI JTAER 2025, 20(2):69](https://mdpi.com/0718-1876/20/2/69) (abstract via search; full text returned 403).
- **Emotional intensity [A-ACAD, ENG, TikTok].** In 7,110 climate videos (2024), emotional intensity and tonal coherence of speech predicted higher engagement — [NLP4PI 2025](https://preview.aclanthology.org/landing_page/2025.nlp4pi-1.11.pdf) (per search summary).
- **Hook wording [A-ACAD preprint, ENG, TikTok].** 46,605 opening lines (text or speech):
  - curiosity gaps and urgency cues beat direct address and "how-to" phrasing in most categories;
  - emotional hooks are rare (3.2%) but draw more comments and shares;
  - optimal hook length ranges from about 9 words (news) to about 90 (entertainment);
  - "Meta/community humor" and "fast & CTA-heavy" archetypes were the strongest predictors;
  - conclusion: no "magic phrase"; category norms dominate.
  - [Mishra, OSF preprint Aug 2025](https://sciety.org/articles/activity/10.31235/osf.io/rj2mz_v1)
- **Second-person "you" [A-PLAT, purchase intent/recall, TikTok].** Saying "you" in the first 5 seconds: +128% purchase intent, per the earlier hooks file — [TikTok x CreatorIQ via Marketing Brew, Dec 2023](https://www.marketingbrew.com/stories/2023/12/18/pay-attention-to-me-report-shares-brand-tips-for-catching-users-interest-on-tiktok). This is not a watch-time metric.
- **Subtitles on Douyin [A-ACAD, ENG].** Across 6,606 brand videos, subtitles *reduced* comments and shares; vocal background music raised likes, comments and shares — [Dong et al., *Int. J. Advertising* 2026](https://researchportal.tuni.fi/fi/publications/what-leads-to-consumer-engagement-towards-short-form-videos-on-do/)
  - **Conflict:** Vista found captions +9% engagement on TikTok. Neither study measured watch time.
- **Bilingual and native-language voiceover [A-PLAT, brand metrics].** TikTok x NRG 2023, US Hispanic audiences:
  - Spanish voiceovers had "the greatest impact" on brand perception, connection and consideration vs English-only ads;
  - Spanish-dominant viewers were 57% more likely to say they'd watch more ads from the brand;
  - mixed-language ads resonated most with bilinguals.
  - Platform-sponsored and not a completion metric — [TikTok for Business](https://www.tiktok.com/business/en/blog/bilingual-ads-spanish-hispanic-audience)
- **Speech prevalence among top creators [neutral data org, descriptive].** 40% of posts from the most-followed US TikTok creators contain speech, vs 20% for the least-followed. Their videos also average 39s vs 21s. Speech was detected automatically and transcribed with Whisper — [Pew Research, Feb 2025](https://www.pewresearch.org/short-reads/2025/02/18/what-we-know-about-tiktok-content-creators/)

**C. Adjacent media with genuine WATCH-type outcomes [ADJ]**
- **Processing ease, emotion and certainty [ADJ, WATCH: continued reading].** Berger, Moe & Schweidel, *Journal of Marketing* 2023: more than 600,000 reading sessions across 35,000 articles, plus controlled experiments.
  - Easier-to-process language increases continued reading.
  - Anxious, exciting and hopeful language increases it; sad language decreases it.
  - Language evoking **certainty raises likes and shares but hurts sustained attention**.
  - Their simulation suggests algorithms that optimize attention would promote angry or anxious content.
  - Effect sizes are not in the press summary — [AMA summary](https://www.ama.org/2023/03/21/the-challenge-of-keeping-an-audience-engaged-how-language-shapes-attention/)
  - Implication for scripting: open loops and uncertainty ("here's what nobody tells you…") should hold viewers better than confident summaries. That is my inference.
- **Podcast transcripts and continued listening [ADJ, WATCH-like].** Outcome: the share of first-time listeners who stream at least 5 minutes of an episode, on Spotify podcast data — [Reddy et al., arXiv 2106.06605, 2021 (older)](https://ar5iv.labs.arxiv.org/html/2106.06605).
  - Higher engagement with: faster **speech rate** (positive in all popularity quartiles); first- and second-person pronouns ("you", "we", "my", "our"), while third-person pronouns predict *low* engagement; higher vocabulary diversity; more positive emotion, trust and anticipation; less anger and disgust; and less non-speech in the first 10 minutes.
  - Lower engagement with: swearing (negative in all quartiles); "um" and "okay" (low); interjections. By contrast, the conversational markers "you know", "kind of" and "literally" predicted *high* engagement.
  - Ads inside transcripts are negative in the top three quartiles.
  - Surprising result: a *higher* reading grade level predicted engagement in podcasts. This conflicts with the short-form "5th-grade" rule; likely a long-form, opt-in listener effect (my inference).
  - High-engagement shows used *less* distinctive language.
  - Classifier accuracy: 71.5% with linguistic features, 80.5% with BERT.
- **Clarity over readability [ADJ, VIEWS/likes, TED on YouTube].** Across 1,239 TED transcripts, LLM-rated clarity and structure predicted views and likes (β ≈ .31–.34; r = .32 with views). Flesch Reading Ease was much weaker (r = .19 with views) and only weakly related to clarity (r = −.12). Correlational, preprint — [Segal et al., arXiv Apr 2026](https://arxiv.org/html/2604.04583v1)
  - Lesson: "simple words" is necessary but not sufficient. Logical flow and explanation quality matter more.
- **Simple headlines [ADJ, clicks, A/B field experiments].** Shulman, Markowitz & Rogers, *Science Advances* 2024 — [OSU news](https://news.osu.edu/simple-headlines-attract-more-online-news-readers/)
  - Data: 7,371 Washington Post A/B tests (19K+ headlines) and 22,664 Upworthy tests.
  - Winners used common words, less analytic or formal writing, fewer words per sentence and fewer syllables per word.
  - A survey experiment chose simplified rewrites 69.4% of the time.
  - Journalists did not show this preference, so writers' instincts are a poor guide.
- **Negative words [ADJ, clicks].** Each extra negative word raised headline CTR by about 2.3%; each positive word lowered it by about 1% (22,743 Upworthy RCTs) — [Robertson et al., *Nature Human Behaviour* 2023](https://www.nature.com/articles/s41562-023-01538-4)
- **Second-person pronouns [ADJ, liking/purchases].** Songs with more "you" were liked and purchased more (Billboard data plus experiments) — [Packard & Berger, *Psychological Science* 2020 (older)](https://journals.sagepub.com/doi/10.1177/0956797620902380)
- **Concrete language [ADJ, satisfaction/purchases].** Customer-service agents using more concrete words raised satisfaction and later purchase volume — [Packard & Berger, *JCR* 2021 (older), via Wharton](https://knowledge.wharton.upenn.edu/article/how-language-boosts-customer-satisfaction/)
- **Jargon [ADJ, interest/fluency experiments].**
  - Jargon lowers processing fluency and persuasion, even when terms are defined — [Bullock et al., *Public Understanding of Science* 2019 (older)](https://pubmed.ncbi.nlm.nih.gov/31354058/)
  - Follow-up: jargon reduced reported interest in science — [OSU 2020](https://news.osu.edu/the-use-of-jargon-kills-peoples-interest-in-science-politics/)
- **YouTube title frames [ADJ, VIEWS, 4M+ 2026 uploads].** All figures are views relative to the average video:

  | Title frame | Views vs average |
  |---|---|
  | "Caught on camera" | >4× |
  | Transformation ("turning X into Y") | >3× |
  | "Nobody knows" | >2.5× |
  | Warnings ("do not / stop / never") | nearly 2× |
  | Specific superlative | >1.5× |
  | Bounded numeric journey ("X days") | nearly 1.5× |
  | Plain how-to | 1.07× |
  | Titles ending in a question | 0.82× |
  | "I was wrong" confession | <0.5× |

  Observational, no controls — [vidIQ, July 2026](https://vidiq.com/research/youtube-title-formulas-study/)
- **Lecture videos [ADJ, WATCH].**
  - Across about 6.9M edX sessions, shorter, informal, personal talking-head videos held viewers longer — [Guo, Kim & Rubin, L@S 2014 (older)](https://pg.ucsd.edu/publications/edX-MOOC-video-production-and-engagement_LAS-2014.txt)
  - A secondary handout says faster speakers (up to about 254 wpm) held viewers about 2× longer than slow speakers (below about 166 wpm). I could not verify these numbers in the paper — [Delta State handout](https://www.deltastate.edu/fordctl/wp-content/uploads/sites/71/2019/09/Viewer-Retention-in-Videos.pdf)
  - In a later lecture model on watch-time engagement, speaker speed and silence-period rate ranked among the top video features; word count and duration dominated. "Easiness" (Flesch–Kincaid) and pronoun rate had small influence — [Bulathwela et al., arXiv 2006.00592, 2020 (older)](https://arxiv.org/pdf/2006.00592)

### Inferences
- The language features with the most convergent support for *holding* attention, consistent across lectures, headlines, articles, podcasts and TED, are:
  1. easy to process (common words, short sentences, no jargon);
  2. clear structure and logic;
  3. conversational, using first or second person;
  4. arousing but not sad;
  5. fast, dense delivery with no dead air or "um";
  6. uncertainty or open questions held over time rather than certainty up front.

  None of these has been isolated against TikTok completion rate in a published study.
- **Grabbing vs holding.** Berger et al. and Vista both show that what drives likes or shares (certainty, negativity, emotional hooks) can differ from what holds attention. Creators optimizing completion should not assume ENG-validated language transfers.
- **Ads and organic data disagree on voiceover.** TikTok-ad data (music-only +51% 6s view rate) disagrees with organic-brand data (voice +14% engagement; speech +24.7% 10s retention on Reels). A plausible reconciliation (my inference): voiceover helps when it carries information the viewer wants; generic ad-read voiceover hurts.
- **Text plus speech can cost retention.** On speech-driven video, heavy on-screen text may compete with the speaker (Emplifi −6% 10s retention). Captions that mirror speech are probably different from additional text, but no study separates them.

### Gaps
- **Searched, not found.**
  - Any academic or vendor study that correlates TikTok *transcript* features (pronouns, readability, sentence length, tense, power words, numbers) with completion rate or average % watched. Douyin and Kuaishou searches in English and Chinese (完播率, 口播, 语速) found only practitioner posts, e.g. [woshipm](https://www.woshipm.com/operate/6200947.html).
  - A study of present vs past tense or first-person narration in video, at any length. Only general descriptions of the "historical present" exist — [Wikipedia](https://www.wikipedia.org/wiki/Historic_present)
  - Retention data on "power words" or numbers in spoken scripts. Numbers evidence is limited to the vidIQ title frames.
  - Controlled data on CTA wording and completion. Vista finds an end CTA at +4% and no CTA at −3%, but on *engagement*, and a CTA throughout or at the start doesn't help — [Vista](https://vistasocial.com/research/social-media-content-performance/). Nothing found on "follow for part 2" and completion.
  - Humor and completion. Only survey data: 55% say humorous videos stop their scrolling (483 consumers) — [Clutch](https://clutch.co/resources/what-makes-viewers-watch)
- **Not fully read.**
  - Berger et al. 2023 full text (effect sizes).
  - The MDPI Douyin arousal paper (HTTP 403).
  - The Emerald TikTok speech-rate paper (paywalled).
  - The Essex PhD thesis on TikTok comedy (Bai, 2026), which uses transcript sentiment but has likes, comments and shares as outcomes — [Essex](https://repository.essex.ac.uk/43953/1/phd_thesis_bai_20261005.pdf)
- **Not searched (budget prioritization).** Power-word lists; Brendan Kane or Hormozi language specifics; Japanese and Korean short-video studies.

---

## Q2. What speech rate and delivery characteristics correlate with retention?

### Takeaway
Across studies, faster speech is associated with better outcomes:
- podcasts: continued listening;
- TikTok product ads: shares;
- Douyin livestreams: sales;
- MOOCs: watch time.

The best-controlled short-video studies, however, find **inverted-U effects**: moderate speech rate, pitch, loudness and arousal beat the extremes (Douyin hotels; Douyin product videos). No study gives a TikTok words-per-minute optimum.

On voice type, human voice beats AI/text-to-speech on engagement and purchase intent, with the penalty concentrated in the "rising action" of a video. Text-to-speech nonetheless remains common (about 20% of TikTok ads in 2022).

"Influencer speak" (uptalk, extra word stress, fast pace, no dead air) is *claimed* by linguists and creators to boost retention. The only empirical check found was tiny and inconclusive.

### Cited Findings

**Speech rate**
- **[A-ACAD, ENG, TikTok]** Speech rate had a significant positive effect on **shares** but not on likes or comments. Sample: 2,511 product-promotion videos from 60 sellers, Jan 2020–Nov 2021. The average spectral centroid (a "brighter/harsher" audio timbre) negatively affected likes and comments. The number of shots was inverted-U. Paywalled; no words-per-minute values in the abstract — [Xiao, Li & Mou, *Internet Research* 2024](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)
- **[A-ACAD, ENG, Douyin]** Speech rate, pitch, loudness and emotional arousal each have an **inverted-U** relationship with engagement; moderate levels are best. Positive valence was linear and positive. Sample: 6,152 hotel videos from 485 hotels, with deep-learning audio mining — [Li, Wang, Lin, Jiang & Yang, *Int. J. Hospitality Management* 131, 2025](https://research.hanken.fi/en/publications/the-power-of-sound-the-impact-of-auditory-features-in-hotel-short/)
- **[A-ACAD, SALES, Douyin livestream]** Higher pitch and faster speech rate are associated with better sales; higher vocal intensity (loudness) with worse sales. Emotional cues matter more for experience products, informational cues (speech rate) for search products — [Luo et al., *JRCS* 84, 2025](https://ideas.repec.org/a/eee/joreco/v84y2025ics0969698925000396.html)
- **[A-ACAD, ENG, Taobao livestream]** Speech rate was positively related to customer engagement behaviors across 434 livestream videos — [search summary of Emerald INTR-11-2021-0861, 2023](https://emerald.com/insight/content/doi/10.1108/INTR-11-2021-0861/full/html)
- **[ADJ, WATCH-like]** Podcast speech rate was positive for 5-minute stream-through in all quartiles — [Reddy et al. 2021](https://ar5iv.labs.arxiv.org/html/2106.06605)
- **[ADJ, WATCH]** MOOC speaking rate was positive for watch time; the threshold figures (about 254 vs 166 wpm) are from a secondary source — [Guo et al. 2014 via Delta State](https://www.deltastate.edu/fordctl/wp-content/uploads/sites/71/2019/09/Viewer-Retention-in-Videos.pdf)
- **[ADJ, comprehension guidance]** Caption-readability guidance puts about 140 wpm as optimal and 180–200 wpm as the upper range for reading subtitles, so very fast speech plus burned-in captions may exceed reading speed. This is from a secondary blog citing W3C-type guidance, not an engagement study — [revid.ai](https://www.revid.ai/blog/how-to-write-a-short-script)

**Pitch, loudness and voice quality**
- **[A-ACAD, ENG, Bilibili]** Pitch and intensity show **U-shaped** relationships with engagement; jitter and shimmer (voice roughness) show inverted-U. Emotional arousal mediates both. Being on camera strengthens the intensity and shimmer effects. Sample: 40,742 daily observations over 1,188 videos, plus online experiments — [Li et al., *Decision Support Systems* 2026, via XJTLU](https://www.xjtlu.edu.cn/en/news/2026/05/research-achievement_chenwei-li)
  - **Conflict:** this U shape for pitch and loudness is the opposite of the hotel study's inverted U. The platforms and genres differ (Bilibili UGC vs Douyin hotel marketing).
- **[ADJ, ENG = podcast likes/comments]** Modeling how emotion shifts over an episode (the interplay of affective words and prosody, i.e. "emotional volatility"), and accounting for speaker gender, explained engagement better than static features — [Sharma & Verbeke, *Frontiers in Communication* 2024](https://www.frontiersin.org/journals/communication/articles/10.3389/fcomm.2024.1431264/pdf). Supports varying delivery rather than holding a constant energy level (my inference).

**"Influencer speak": uptalk, vocal fry, stress, no dead air**
- **[C-CREATOR / linguist commentary, no data]** Adam Aleksic (Etymology Nerd) — [NPR, Jan 2024](https://www.npr.org/2024/01/31/1228067629/exploring-how-content-creators-speak-on-tiktok-it-s-known-as-influencer-speak); [NPR, Jul 2025](https://www.npr.org/2025/07/20/nx-s1-5261011/adam-aleksic-discusses-algospeak-and-how-social-media-is-changing-how-we-talk) (quotes via search summaries; NPR fetch timed out):
  - Rising tones "make it sound like something's always coming next so you keep listening."
  - He talks "very quickly, intentionally, because maybe somebody will have to go back and re-watch my video, which is good for my retention rate."
  - He stresses more words than necessary ("macroprosody") to hold attention.
  - Dead air "is, like, so bad for the algorithm."
- **Dialect coach Joel Goldes:** uptalk works as a placeholder implying "something important is about to be said", which may help hold viewers "till the end of a clip" — [HuffPost UK](https://huffingtonpost.co.uk/entry/influencer-accent-voice_l_67d84e65e4b0dade360cea38) (via search summary).
- **Creator anecdotes:** creator Savannah Vinson says a high-pitched, high-energy voice helped her viewership — [NPR](https://www.npr.org/2024/01/31/1228067629/exploring-how-content-creators-speak-on-tiktok-it-s-known-as-influencer-speak)
- **[A-ACAD-lite, VIEWS/likes] The only empirical test found.** A UCLA student project on 3 influencers (Erika Titus, Katie Fang, Alix Earle), 6 videos each.
  - Popular videos had rising intonation *less* often: about once per 18 seconds vs once per 9 seconds in average videos.
  - The authors call the overall results on uptalk and fillers "inconclusive."
  - [UCLA Languaged Life](https://languagedlife.ucla.edu/sociolinguistics/the-tiktok-influencer-voice-do-sociolinguistic-features-influence-the-success-of-tiktok-videos)
- **Vocal fry perception (older, small).** Listeners rated women using vocal fry as less attractive and intelligent; this is reported in coverage, and the underlying study is older and small — [NPR coverage via search](https://www.npr.org/transcripts/1228067629). No retention data.

**Fillers, pauses and dead air**
- **[ADJ]** "um" and "okay" predict low podcast engagement; "you know", "kind of" and "literally" predict high engagement. So natural conversational markers are fine, but hesitation fillers are not — [Reddy et al.](https://ar5iv.labs.arxiv.org/html/2106.06605)
- **[ADJ, WATCH]** Silence-period rate ranked high in a lecture watch-time model — [Bulathwela et al.](https://arxiv.org/pdf/2006.00592)
- **[B-VEND, no data]** Filler- and silence-removal vendors (OpusClip, Quso) claim retention gains ("2× viewer retention"), but none publishes methodology — [Quso](https://quso.ai/social-media-terms/filler-words); [OpusClip](https://www.opus.pro/blog/best-filler-word-removers)
- Descript warns that removing all fillers can kill comedic timing, and that natural speech needs short, medium and long pauses — [Descript](https://www.descript.com/blog/article/how-to-remove-filler-words-but-know-which-to-keep)

**Human vs AI / text-to-speech voice**
- **[A-ACAD, ENG, TikTok]** AI voice lowered viewer engagement. Creators who adopted it posted about 24% more videos per week (63% more weekly minutes) with more negative sentiment. AI voice raised textual and visual novelty but lowered audio novelty. Sample: 554,252 videos from 4,691 creators. Engagement effects varied: AI voice helped less-experienced creators and hurt established ones — [Zhang, Zhou & Lee (UBC), CIST 2023; UBC News May 2024](https://news.ubc.ca/2024/05/tiktok-users-more-productive-and-negative-when-they-use-ai-voice/); [Lee lab blog](https://blogs.ubc.ca/genemoolee/2022/07/06/how-does-ai-generated-voice-affect-online-content-creation-evidence-from-text-to-speech-adoption-in-tiktok/)
- **[A-ACAD, ENG, short video]** AI-generated voice had a negative effect on digital consumer engagement, "especially pronounced at the rising action stage" of short videos. Sample: 21,541 videos from 3,647 creators — [Luo, Zheng, Yin & Teo, ICIS 2023](https://aisel.aisnet.org/icis2023/user_behav/user_behav/24)
  - Scripting implication (my inference): human delivery matters most in the build-up and tension section, not only the hook.
- **[A-ACAD, PI, experiments]** Human voice-over reduces cognitive load more than AI voice-over, which raises purchase intention. Subtitles moderate the effect: the human advantage is larger without subtitles. Four studies — [Wang, Zhang & Jiang, *JRCS* 81, 2024](https://ideas.repec.org/a/eee/joreco/v81y2024ics0969698924003011.html)
- **[B-VEND survey]** 77% of consumers trust human voices most, and 58% would trust a brand less for using AI voices in ads — [Adobe Express 2026](https://www.adobe.com/express/learn/blog/ai-audio-consumer-trust)

**Voiceover vs on-camera vs no speech**
- **[B-VEND, ENG, TikTok]** Rankings: any voice +14%; voiceover +5%; presenter to camera +9%; dialogue between people −3%; music-only −10% — [Vista](https://vistasocial.com/research/social-media-content-performance/)
- **[B-VEND, descriptive]** 77.8% of top OpusClip clips use a third-person storyline perspective, which allows voiceover over B-roll. 59.4% of clips use "conversational delivery… as if addressing one person". These are prevalence counts, not retention — [OpusClip, 2026](https://www.opus.pro/blog/anatomy-of-a-viral-tiktok-2026)
- **[A-PLAT, ad 6s view rate]** Music-only beat voiceover by 51%; see Q1 for the conflict.

### Inferences
- **Practical delivery target** (my synthesis, not a tested prescription):
  - speak faster than conversational pace but not at the extremes;
  - vary pitch and energy across the video instead of holding one "hype" level;
  - remove hesitation fillers and silences;
  - keep conversational markers;
  - use a human voice, especially in the build-up before the payoff;
  - when speaking fast, mirror the speech in captions, since the human-voice advantage shrinks with subtitles and captions aid comprehension.
- The inverted-U results warn against copying the exaggerated "influencer voice" too far. Excess intensity reads as irritation or overload in the Douyin data.

### Gaps
- **Searched, not found.**
  - Any TikTok-, Douyin- or Shorts-specific words-per-minute optimum tied to completion or average % watched.
  - Any study of accents (regional or non-native) and short-video retention. TikTok's bilingual work measures brand metrics only.
  - Any authenticity-vs-scripted delivery study on retention. Guo et al.'s "informal beats polished" finding is the closest, and it is about MOOCs.
- **Not fully read.** The full text of the Emerald TikTok speech-rate paper and the Douyin arousal paper.

---

## Q3. What do top creator-educators prescribe about scripting, and is any of it tested?

### Takeaway
The prescriptions converge:
- low reading level (5th grade or below), with no jargon;
- conversational writing, "like a text to one friend";
- beats chained with "but/therefore", not "and then", to keep loops open;
- varied sentence length;
- a 2-line foreshadow after the hook;
- write the last line first, ending abruptly or with a loop back to the opening;
- cut every non-essential word or second.

None of these is tested in a controlled study. Hoyos's reading-level rule rests on her own scrape of Shorts transcripts plus self-reported retention gains. The rules are *consistent with* the adjacent academic evidence: processing ease (Berger; Shulman), uncertainty and open loops holding attention (Berger), conversational pronouns (Reddy), and clarity and structure (TED).

### Cited Findings

**Jenny Hoyos (YouTube Shorts, about 10M average views)** — [Creator Science Ep. 167, Oct 2023](https://creatorscience.com/podcast/jenny-hoyos/)
- **Reading level.**
  - "5th grade and under is, like, about the range you wanna be at."
  - She arrived at this by scraping titles and transcripts of popular Shorts. MrBeast's scripts read at about a "1st grade level."
  - She uses the free tool readabilityformulas.com.
  - Caveat she gives herself: single words skew the score ("by simply using the word business").
- **Jargon handling.** She defines terms every time ("I just explain the definition of profit every time I talk about it") and aims to be "as concise as possible."
- **Transitions.** She replaces generic transitions with story-advancing lines. For example, "let's get started" became "so I cooked illegally", which she says "just flows better". The goal is "a pacing break without the pacing actually breaking."
- **Structure.**
  - Hook plus 2 lines of foreshadowing, "usually 3 seconds or less". Example: a beach trip hook, followed by a promise of a $100 surprise at the end.
  - Her order of work: idea → hook → **last line** → foreshadow → rough script or bullets.
  - She films, then rewrites the voiceover in the edit.
  - Endings are abrupt: "And then blank."
  - Rewatches matter.
- **Outcomes (self-reported).**
  - About 85% viewed-vs-swiped rate and about 95% average retention, with 34-second average length.
  - 90%+ retention is "the bare minimum."
  - Trimming one second raised retention from 83% to 88%.
  - These are anecdotal, n=her channel, not controlled tests.

**Kallaway (about 1M followers; third-party transcripts)** — [SozAI transcript, "become a master storyteller"](https://sozai.app/transcript/become-master-storyteller/)
- **"Dance" between context and conflict.** "Conflicts create open loops in the brain, and then context helps close those loops."
- **But/therefore chaining** (borrowed from South Park's Trey Parker and Matt Stone): "this happens and therefore this happens, but this happens, therefore this happens". Never "and then."
  - Worked example: a Stanley Cup video with "four 'but then' conflict loops in the first 30 seconds."
- **Sentence rhythm.** Mix short, medium and long sentences (Gary Provost's "Don't just write words. Write music."). Write each sentence on its own line and look for a "jagged edge" as a visual check of variety. "The rhythm of the syllables when I talk is soothing to listen to."
- **Conversational register.** Write "as if you're talking to one close friend": tape a friend's photo by the lens, and draft "like you're typing a text."
- **Ending first.** Write the last line first; "the last line is actually a setup for the first lines" in looping short-form.
- **Hook line.** "As punchy and as indicative of the plot as possible." Avoid opaque lines.
- **The earlier hooks file** covers his context lean-in / "But get this…" interjection / contrarian snapback (the "curiosity loop"), plus 3–5 words of on-screen text — [SozAI](https://sozai.app/transcript/create-irresistible-hooks-blow-content/)
- **Tested?** Not formally. He uses his own videos as illustrations (e.g. the Vegas Sphere video, about 8M views).

**MrBeast production guide (leaked, Sept 2024; long-form YouTube, adjacent)**
- The first minute is "the most important minute"; losing 21M of 60M initial clickers in minute one counts as good.
- Content in minutes 3–6 should be "most exciting… [and] also very simple". Wording secondhand.
- Authenticity: reportedly confirmed by two former producers, though another outlet calls it unconfirmed.
- [Tubefilter](https://www.tubefilter.com/2024/09/17/mrbeast-internal-production-guide-leaked-key-points/); [Simon Willison](https://simonwillison.net/2024/Sep/15/how-to-succeed-in-mrbeast-production/)
- Hoyos's claim that MrBeast Shorts read at a 1st-grade level fits the guide's "very simple" emphasis.

**Other practitioner prescriptions (folklore, untested)**
- "Every word is doing work, or it should not be there"; "every word, every visual, every second must have a purpose" — [wildandfreetools](https://wildandfreetools.com/blog/youtube-shorts-script-mistakes-that-destroy-retention/); [Subscribr](https://subscribr.ai/p/scripting-youtube-shorts-engagement)
- Script the first 30–60 seconds word for word and bullet-point the rest. The same source says word-for-word polish doesn't by itself drive views — [YouTube How-To Substack](https://youtubehowto.substack.com/p/how-much-should-you-script-your-videos)
- "Hook-Loop-Payoff" is attributed to Paddy Galloway by a prompt-sales page; I could not verify it from Galloway's own words — [superfreshai](https://superfreshai.pages.dev/prompts/27-chatgpt-prompts-for-youtube-creators-to-write-high-retention-video-scripts/)
- TikTok creators (Newsroom, Oct 2025): "no rambling", tease a highlight first — in the earlier hooks file, [TikTok Newsroom](https://newsroom.tiktok.com/scroll-stopping-tips-from-top-tiktok-creators?lang=en-GB)

**Where prescriptions meet evidence**

| Prescription | Closest evidence | Strength |
|---|---|---|
| 5th-grade reading level, simple words, no jargon | Processing ease raises continued reading (Berger 2023); simple headlines win A/B tests (Shulman 2024); jargon lowers fluency and interest (Bullock 2019) | Adjacent, strong; not tested on TikTok WATCH. Podcasts show the *opposite* for grade level (Reddy 2021), and TED shows clarity matters more than Flesch (Segal 2026) |
| "But/therefore", open loops, foreshadowing | Uncertainty holds attention while certainty boosts shares but loses attention (Berger 2023); curiosity and urgency hooks beat instructional ones on ENG (Mishra 2025); suspense hooks +16% watch time in TikTok ads (Lumen 2021, in hooks file) | Adjacent, moderate; no sentence-level test |
| Talk to one friend / use "you" | 1st/2nd-person pronouns predict podcast stream-through and 3rd-person predicts drop (Reddy 2021); "you" in first 5s +128% PI (TikTok/CreatorIQ); presenter to camera +9% ENG (Vista) | Moderate, mixed metrics |
| Say the point outright, no preamble | Bold statements beat questions on ENG (Vista); "story-setup" openers weakest on views (OpusClip); question titles 0.82× views (vidIQ) | Vendor, moderate |
| Fast pace, no dead air | Speech rate positive (podcasts, MOOCs, TikTok shares, livestream sales); inverted-U in Douyin hotels; slow pacing +7.8% 30s retention on Reels (Emplifi) | Mixed; avoid extremes |
| End CTA vs none | End CTA +4%, none −3% ENG; CTA at start or throughout no help (Vista) | Vendor, ENG only |
| Human voice over TTS | AI voice lowers engagement (UBC; ICIS 2023); human VO raises PI (JRCS 2024) | Academic, moderate; not completion |

### Inferences
- The creator canon is internally consistent and directionally supported by adjacent research. The highest-confidence transferable rules are:
  1. simplify vocabulary and syntax;
  2. sustain uncertainty with "but" turns until a late payoff;
  3. address one person conversationally;
  4. say the point outright instead of asking a question;
  5. use a human voice and cut hesitation fillers.
- The weakest is the specific "5th grade" number. Hoyos herself notes the metric is noisy, and TED and podcast data show readability scores are a poor proxy for clarity.
- "Write the last line first" and "end abruptly" target rewatch and loop behavior. Emplifi's seamless-loop data on micro-videos (≤7s: replays +18.7%, reach +23.6%) supports looping, but not specific ending phrasing.

### Gaps
- **Searched, not found.**
  - Any A/B test of the same short video with a different script (e.g. "and then" vs "but/therefore", or 5th- vs 10th-grade wording) reporting retention.
  - Paddy Galloway's own scripting advice at the word level. Only his Shorts viewed-rate benchmarks were found, in the hooks file.
  - Brendan Kane language-level guidance beyond *Hook Point* (2020).
- **Not searched.** Kallaway's paid course material; Hormozi's own published scripting text; Colin and Samir interviews on script language.
- **Unresolved conflicts to flag to the report writer.**
  - Voiceover in ads: TikTok ads say music-only wins (+51% 6s view rate), while organic brand and Reels data say voice wins.
  - Subtitles: they cut Douyin comments and shares, but add +9% TikTok engagement (Vista) and lower speech-driven Reels retention (Emplifi).
  - Valence: political TikTok rewards negativity; hotel and brand content rewards positivity and warmth.
  - Pitch and loudness: U-shaped (Bilibili) vs inverted-U (Douyin hotels).
