# Visual choices (shots, framing, camera, composition, aesthetics) and watch-through in TikTok and short-form vertical video

**How to read these notes.**

*Evidence tags*
- **[ACAD]** peer-reviewed or preprint academic work.
- **[PLATFORM]** TikTok, Snap or MAGNA research, commissioned or published by the platform or its agency.
- **[VENDOR]** a creative-analytics or tool company (VidMob, Emplifi, Virlo, OpusClip).
- **[FOLKLORE]** creator or blog advice with no dataset.

*Outcome tags*
- **(WATCH)** completion, watch %, view-through rate (VTR) or retention.
- **(VIRAL)** likes, shares, comments or views.
- **(CONV)** CTR, conversion or sales.
- **(PERCEPT)** survey or lab perception.

Much of the "visual" evidence measures VIRAL or CONV outcomes, not WATCH. Only WATCH results directly answer the user's question; the others are proxies.

**Duplication note.** The earlier pass (`../tiktok_watch_through_retention_tactics/`) already covers several findings. They are referenced briefly here, not re-derived:
- Snap/CUHK SnapUGC r≈0.70
- VidMob 2023 talking-to-camera +14% 2s VTR
- Virlo motion-first-frame
- Stuppy 2024 slow motion
- Ling et al. wide shots
- Split-screen preprint
- Emplifi Reels person-on-screen

Budget used: about 32 web searches and about 60 tool calls (limit: about 50 searches and about 90 calls).

---

## Q0. Technique catalog: which specific visual choices are associated with higher watch-through, and how strong is the evidence?

### Takeaway
Very few visual techniques have direct watch-through (WATCH) evidence on TikTok specifically. The best WATCH-grade signals are listed below. Most other items (shot size, colour, lighting, camera movement, green screen, ring light, rule of thirds) rest on likes or virality proxies, small lab studies, or folklore.

Best WATCH-grade signals:
- Vertical full-screen 9:16 framing (strong, multi-source).
- A real or everyday person, especially talking to camera, early in the video. Positive for 2–10 s retention, but mixed beyond 30 s.
- Expressive (not neutral) faces in the opening (VidMob, 6s VTR, 2020).
- Avoiding logos and celebrities early.
- Moderate rather than maximal visual change: inverted-U findings for shot count and complexity.
- Generic aesthetic and semantic visual quality as a learned feature (SnapUGC). Classic "technical quality" scores are only weakly related to watch time.

### Cited Findings

**Format and framing for 9:16**
- **Vertical vs square or horizontal (WATCH, Facebook Reels) [VENDOR].**
  - Retention: +9.1% at 3 s, +23% at 10 s, +38.5% at 30 s.
  - Reach: +20.9%.
  - This is the largest and most consistent visual effect in Emplifi's brand-Reels data.
  - Caveats: sample size and method not disclosed; correlational; Facebook, not TikTok.
  - — [Emplifi Facebook Reels data](https://emplifi.io/resources/facebook-reels-data/)
- **9:16 vs black-barred video (CONV) [PLATFORM].** Videos shot in 9:16 saw a "91% lift in conversion" vs videos framed by black bars.
  - Method: an ML model scored "thousands of ads" on TikTok's auction platform. Posted 21 Dec 2021, so older.
  - — [TikTok Business blog, "Triple-digit conversion lift"](https://ads.tiktok.com/business/en-US/blog/creative-that-drives-conversions)
- **Reformatting repurposed TV ads to vertical (PERCEPT) [PLATFORM].** Raised purchase intent +8%, "relevant" +7% and "creative" +3%.
  - Sample: MAGNA Media Trials, 4,447 US/UK TikTok users, 2022.
  - — [MAGNA press release, Aug 2022](https://magnaglobal.com/entertaining-and-authentic-tiktok-ads-perform-best-with-consumers/)
- **Vertical format on TikTok product-promotion videos (VIRAL) [ACAD].** Vertical had a positive effect on comments and shares.
  - Sample: 2,511 videos from 60 sellers, posted Jan 2020 – Nov 2021.
  - — [Xiao, Li & Mou, *Internet Research* 36(1), 2026 (online Dec 2024)](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)
- **UI safe zones [PLATFORM / VENDOR].** TikTok's help centre lists the baseline as "orienting vertically at 9:16, shooting at least 720P resolution, and keeping your content visible within the UI safe zone."
  - TikTok publishes safe-zone template files rather than one fixed pixel spec, because the zone varies with caption length and ad format — [TikTok Ads Help: creative best practices](https://ads.tiktok.com/help/article/creative-best-practices); [AdNabu summary](https://blog.adnabu.com/tiktok/tiktok-ad-specs/)
  - Secondhand reading of TikTok's In-Feed diagram for a 1080×1920 canvas: 160 px top, 440 px bottom, 80 px side margins — [AdNabu](https://blog.adnabu.com/tiktok/tiktok-ad-specs/)
  - A tool vendor's percentages: 10% top, 6% left, 14% right (engagement buttons), 28% bottom (caption and progress bar) — [AdManage.ai](https://admanage.ai/tiktok-safe-zone)
  - No study links safe-zone compliance to watch-through; this is design hygiene.

**Centered vs moving or off-centre subject**
- **Eye-tracking, vertical video (attention) [ACAD, small].** A subject kept in the centre produced longer fixations and fewer saccades than one moving between top, bottom, left and right. The authors read this as more focused, lower-load viewing.
  - Design: Baig et al. 2025; 40 participants aged 18–35; within-subject; webcam eye-tracking on their own phones; two 20 s vertical clips.
  - No numeric values in the summary, and no watch-time outcome.
  - — [RealEye summary](https://realeye.io/blog/post/the-gravity-of-the-center-what-grabs-attention-in-vertical-videos/); [original paper](https://submissions.regionaltribune.com/index.php/trt/article/download/138/271)
- **Rule of thirds vs centred:** I found no study on short-form vertical video (see Gaps).

**Shot size and face size**
- **Wide or long shots (VIRAL) [ACAD].** Rare among viral TikToks: about 1% of viral vs about 17% of non-viral videos.
  - Close-up and medium shots did not clearly separate viral from non-viral. The paper's own close-up percentages are internally inconsistent (64% vs 54% in one place, 35% vs 29% in another).
  - "Scale" was the #2 feature in the logistic model, behind creator popularity.
  - Data: 400 labelled videos from March–April 2021, so older; outcome is likes.
  - — [Ling et al., arXiv 2111.02452](https://ar5iv.labs.arxiv.org/html/2111.02452)
- **Wide shots counter-signal (VIEWS) [ACAD].**
  - Finding: in 162,965 US TikToks about social anxiety (2020–2024), "wide shots" and "professional" production had *positive* SHAP contributions to log views (mean ≈0.3–0.4).
  - Method: frames labelled zero-shot by GPT-4o-mini; label validity for "Wide" was 95%.
  - Scope: single topic; views, not watch-through.
  - — [arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)
- **Face filling <20% of the frame vs >20% (CONV) [VENDOR+PLATFORM].** The smaller face gave +31% CTR.
  - Data: VidMob, 1,400+ TikTok ads, 5.4B impressions, 34 North American brands, Jan–Sep 2020; older.
  - This is a click metric, not view-through. The same study advised "limiting the close-ups" for consideration KPIs.
  - — [VidMob blog, Nov 2020](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads); [Social Media Today](https://www.socialmediatoday.com/news/new-study-outlines-key-considerations-for-tiktok-promotions-and-ad-campaign/589041/)
- **Close-up of a person on Snap (WATCH-ish) [VENDOR+PLATFORM].** +120% video view rate in a VidMob × Snap report on 11,000 retail ads. Snap, not TikTok; reported secondhand in search results; primary not fetched.

**Face presence, person on screen, eye contact, expression**
- **Person or face early (WATCH, Facebook Reels) [VENDOR].**
  - Condition: a person on screen for at least 1 s within the first 3 s.
  - Retention: +3.6% at 3 s, +10.1% at 10 s, **−2.4% at 30 s**.
  - Reach: −7.4%.
  - — [Emplifi](https://emplifi.io/resources/facebook-reels-data/)
- **Direct-to-camera talking head (WATCH) [VENDOR+PLATFORM].** +14% 2s VTR and "up to 50%" more hooking power.
- **Everyday people vs celebrities (WATCH) [VENDOR+PLATFORM].** Everyday people were 1.7× more likely to hook. Celebrity talent gave −13% 6s VTR.
- **Product shot alone (WATCH) [VENDOR+PLATFORM].** +17% 6s VTR.
- **Creator interacting with the product (WATCH) [VENDOR+PLATFORM].** +5% 6s VTR.
- **On-screen logo (WATCH) [VENDOR+PLATFORM].** −14% 6s VTR.
- **Shot outdoors (WATCH) [VENDOR+PLATFORM].** −26% 6-second view time vs average.
  - This is a notable "setting" signal. VidMob recommends personal, brand-relevant indoor spaces such as a creator's bathroom.
- Source for the VidMob items above: 1,678 TikTok ads, 7.3B impressions, Jan–Oct 2023 — [VidMob × TikTok Hook Analysis](https://vidmob.com/resource/tiktok-hook-analysis)
- **Expression (WATCH) [VENDOR+PLATFORM, 2020].**
  - Opening with exaggerated expressions such as surprise gave **1.7× higher 6-second view rate** than neutral expressions.
  - Talent showing 4+ emotions gave 3.3× conversion rate vs 3 or fewer.
  - — [VidMob 2020 TikTok insights](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)
- **Eye contact (CONV) [VENDOR+PLATFORM, 2020].** Talent looking into the lens for *less* than half the video gave 1.7× CTR vs looking for more than half. No VTR figure — [VidMob 2020](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)
- **Eye contact across platforms [VENDOR].** VidMob's cross-platform gaze study (Facebook, Instagram, Snap, Google; 2018–2020 ads) linked direct gaze to a small CTR gain (+1.47%) but a **−6.67% view rate**. Effects varied by vertical and year.
  - The sample is described inconsistently (1.1M ads vs 4,522 assets).
  - — [GlobeNewswire, Dec 2021](https://www.globenewswire.com/news-release/2021/12/14/2352024/0/en/VidMob-Research-Reveals-That-Creative-Choices-Like-A-Model-s-Eye-Gaze-Have-Measurable-Impact-on-Ad-Performance.html); [YouGov summary](https://yougov.com/articles/40018-models-direct-gaze-can-impact-ad-engagement-and-pe)
- **Averted vs direct gaze (CONV) [ACAD].** In a JCR field test, averted gaze drove more clicks and purchases. Direct gaze worked better for informational appeals.
  - — [To & Patrick summary, Univ. of Houston Bauer](https://bauer.uh.edu/news/2021/the-influence-of-eye-gaze/)
- **Facial expression and views (VIEWS) [ACAD].** In the 162,965-video TikTok corpus, happy and neutral facial affect contributed positively, more consistently than text or speech sentiment.
  - "Selfie" framing alone was modestly negative. It was strongly positive when combined with self-disclosure (β≈0.7).
  - Content that looked "real" had the largest positive SHAP (≈0.5). Special effects were the largest negative (≈−1.3).
  - — [arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)
- **Human presence and expressions (SHARES → SALES) [ACAD].** On about 20,000 Douyin influencer video ads, pixel-level engagement rose with human presence, sad or happy facial expressions, and stimulating or novel activities.
  - Placing the product spatiotemporally on those engaging regions ("pe-score") predicted sales: +1% pe-score gave +2.58% sales revenue.
  - Raw engagement alone did not predict sales.
  - — [Yang, Zhang & Zhang, "Engagement that Sells", 2022 working paper](https://marketing.wharton.upenn.edu/wp-content/uploads/2023/02/02.16.2023-Yang-Jeremy-PAPER.pdf)
- **Head-pose richness and body movement (VIRAL) [ACAD].** On 1,857 Douyin videos, face distance variation, head-pose richness, body movement and expressions raised like rate. Seen via search summary only; Atlantis Press 2024 — [Atlantis Press](https://atlantis-press.com/article/126005097.pdf)
- **Too much smiling (VIRAL) [ACAD].** On 4,000+ Instagram travel-influencer videos, too much smiling reduced likes and comments, while anger or sadness expressiveness raised them — [UNM news on Son et al.](https://business.unm.edu/news/highlights/2025/04/unm-researchers-decode-the-science-of-scroll-stopping-travel-videos.html)
- **Surprise and fear (VIRAL) [ACAD, MA thesis].** On 5,645 TikToks from top creators, these expressions related positively to shares and comments. Early-segment cues mattered more for shares — [UChicago, Zhang 2026](https://knowledge.uchicago.edu/records/rs03s-c0f50)
- **Visual emotion did not help WATCH prediction [ACAD].** In SnapUGC, adding a visual-emotion model (WSCNet) *lowered* the normalized average watch percentage (NAWP) correlation from 0.696 to 0.690. The authors read this as limited correlation between visual sentiment and watch engagement — [arXiv 2410.00289](https://arxiv.org/html/2410.00289v1)

**Camera angle / POV / selfie vs rear camera**
- **First-person POV (VIRAL + PERCEPT) [ACAD].** Across four studies (YouTube Shorts field data, lab, mediation, Facebook ad experiments), first-person perspective raised immersion, engagement and video evaluations vs second- and third-person.
  - Peng et al., EMAC 2025; abstract only, no effect sizes.
  - — [EMAC 2025 proceedings](https://proceedings.emac-online.org/pdfs/A2025-126236.pdf)
- **First-person POV counter-signal (VIRAL) [ACAD].**
  - First-person POV: about 21% of viral vs 28% of non-viral TikToks.
  - Second-person (subject facing camera): about 70% of viral vs 60% of non-viral.
  - Data from 2021 — [Ling et al.](https://ar5iv.labs.arxiv.org/html/2111.02452)
- **Overhead / top-down "hands and process" shots:** I found no dataset (see Gaps).
- **Selfie / front camera:** the only data point is the arXiv 2601.15278 SHAP result above (modest negative alone; positive with self-disclosure).

**Camera movement: zoom, push-in, handheld**
- **Zoom direction (PERCEPT) [ACAD].** In short tourism videos, zoom-in was more persuasive for activity-centric content and zoom-out for site-centric content, via different mental imagery.
  - Su, Yang, Huang & He, *Tourism Management* 114, 2025; five studies.
  - No watch-time outcome.
  - — [ECU repository](https://ro.ecu.edu.au/ecuworks2022-2026/7450)
- **Subject moving around the frame [ACAD, small].** Increased saccades and cognitive load vs a centred subject (Baig et al., above).
- **Handheld vs stabilized:** no experiment isolates camera shake. In Ling et al., a shaky camera and low quality appear only as an anecdote in a non-viral case study — [Ling et al.](https://ar5iv.labs.arxiv.org/html/2111.02452)
- **Motion in the first frame (VIRAL) [VENDOR].** Covered in the earlier pass (Virlo storytime: 38.1% breakout). Virlo's green-screen dataset shows motion/action first frames at only 23.5% vs a 25.1% format average, so the effect is format-dependent — [Virlo green screen](https://virlo.ai/tiktok-formats/green-screen)

**Cut frequency / number of shots / visual change**
- **Number of shots (VIRAL) [ACAD].** Inverted-U relationship with TikTok likes, comments and shares. Pixel-level image complexity also showed an inverted U. Turning points not visible (paywalled) — [Xiao, Li & Mou 2026](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)
- **Message Sensation Value, MSV (VIRAL + PERCEPT) [ACAD, preprint 2026].**
  - Data: 1,200 Instagram Reels; validated on 10,000 science TikToks and 4,492 kids' short videos.
  - Feature importance: face duration, shots per second and brightness together were about 52% of importance for predicted MSV.
  - Behavioural engagement (views + likes + comments) followed an **inverted U** in MSV, peaking at a moderate level.
  - Example: about 12 shots in a 60 s video (one cut per ~5 s) vs about 24 in high-MSV versions.
  - The inverted U replicated in both validation sets.
  - — [arXiv 2604.19995](https://arxiv.org/html/2604.19995)
- **Framing transitions (SHARES, SALES) [ACAD].**
  - Data: 3,426 Douyin book-sales videos; 249,043 frames classified by CNN into product-dominant ("functional"), context ("contextual") or presenter-dominant ("social") framing.
  - Functional framing: positively associated with shares and sales.
  - Social framing: positively associated with engagement, negatively with sales.
  - **Frequent transitions between framing types** raised visual complexity and reduced both engagement and sales.
  - — [Pan, Xia & Hou, *JTAER* 21(7), 2026](https://mdpi-res.com/d_attachment/jtaer/jtaer-21-00200/article_deploy/jtaer-21-00200.pdf)
- **Rapid scene changes (VIRAL) [ACAD].** Hurt likes and comments on 4,000+ Instagram travel videos — [UNM / Son et al.](https://business.unm.edu/news/highlights/2025/04/unm-researchers-decode-the-science-of-scroll-stopping-travel-videos.html)
- **Visual variation (VIRAL) [ACAD].** On 12,842 Douyin product videos it had a positive *linear* effect. Search summary only; MDPI JTAER 20(2), 2025; full text blocked (403) — [MDPI JTAER 20(2)](https://mdpi.com/0718-1876/20/2/69)
- **Multiple scenes (CONV) [PLATFORM, 2021].**
  - E-commerce: +38% conversion vs "one person selling a product in a continuous shot".
  - Gaming: 5+ scenes gave +171% conversion; not validated in Australia.
  - — [TikTok "Triple-digit conversion lift"](https://ads.tiktok.com/business/en-US/blog/creative-that-drives-conversions)
- **Scene changes as hooks [PLATFORM].** TikTok Creative Codes (May 2023): "Fast scene changes draw users in early." See the earlier pass, `mid_and_end_retention.md`.
- **Slow overall pacing (WATCH, Facebook Reels) [VENDOR].** +7.8% 30-second retention and +1.2% reach. A slow-paced start gave +7.7% 30 s retention — [Emplifi](https://emplifi.io/resources/facebook-reels-data/)

**Visual / aesthetic quality, resolution, sharpness**
- **SnapUGC (WATCH) [ACAD].** On 90k Snapchat Spotlight videos, the strongest *visual* gain to NAWP prediction came from mid-layer features of a video-captioning model (Spearman correlation, SRCC, 0.657 → 0.689). This is a semantic, content-level representation.
  - Human-aesthetic features (DOVER) added a little (0.689 → 0.696).
  - Predicted technical quality (MOS, from UVQ/DOVER) correlated only 0.07–0.31 with average watch time, rising with duration bucket (0.07–0.08 at about 20 s; about 0.29–0.31 at 40–50 s).
  - — [arXiv 2410.00289](https://arxiv.org/html/2410.00289v1)
- **Resolution (CONV) [PLATFORM, 2021].** 720p or higher gave a "312% lift in conversion" vs lower resolution. TikTok ML analysis; no CIs — [TikTok blog](https://ads.tiktok.com/business/en-US/blog/creative-that-drives-conversions)
- **Streaming quality (PERCEPT) [ACAD].** Low-resolution viewers recalled content equally well but were less engaged, had weaker emotional reactions, and were less likely to engage with future content.
  - Sanchez et al., *Displays*, Feb 2026; 5-min news-style video; not short-form.
  - — [EurekAlert](https://www.eurekalert.org/news-releases/1118446)
- **Clarity (VIRAL) [ACAD].** Positive effect on 7,407 Bilibili videos — [Hong et al., ICMarkTech 2024 / Springer 2025](https://profile.cpce-polyu.edu.hk/en/publications/how-videos-color-hue-style-affects-influencers-with-different-fol-2/)

**Lo-fi / native vs polished**
- **Lo-fi consideration (PERCEPT) [PLATFORM].** "Ads that are lo-fi or unpolished see 33% stronger consideration (vs. ads that are polished)." TikTok Marketing Science US SMB Creative Effectiveness study by Lumen; dated 2021 on the Creative Center but 2022 in a TikTok blog.
  - — reported via search of [TikTok Creative Center insights](https://ads.tiktok.com/business/creativecenter/insight)
  - When I fetched the page (Dec 2026) it no longer showed the stat, so treat it as reported but not re-verified.
- **Native-made vs repurposed (WATCH) [PLATFORM].** "Ads created for TikTok saw 27% higher completion rate (vs. repurposed ads) for prospective customers" — reported via search of the Creative Center; not re-verified on fetch.
  - MAGNA 2022, which is the likely origin: new-to-brand viewers watched native ads 27% longer than average.
  - MAGNA: "high production quality doesn't necessarily equal authenticity". Inauthentic native ads were 19% less effective on purchase intent. Repurposed ads high in creative quality gained memorability (+37%).
  - — [MAGNA](https://magnaglobal.com/entertaining-and-authentic-tiktok-ads-perform-best-with-consumers/)
- **"Real" look and professional production (VIEWS) [ACAD].** In arXiv 2601.15278 both had positive SHAP, while a "homemade" look and special effects were negative. Authenticity cues and polish are separable.
- **Polish and expertise (PERCEPT) [ACAD].** Sleek, elaborate edits raised perceived influencer expertise but did not change trustworthiness for sponsored videos.
  - Johnson et al., *J. Media Psychology*, 2021.
  - — [UF summary](https://www.jou.ufl.edu/insights/three-research-articles-examine-effects-of-social-media-influencer-authenticity/)
- **Production value and credibility (PERCEPT) [ACAD, small].** Low production value lowered message and source credibility (Penn State, n=82, science videos) — [Penn State Media Effects Lab](https://www.bellisario.psu.edu/medialab/research-article/does-video-production-value-influence-the-credibility-of-science-informatio)

**Colour, brightness, saturation, lighting**
- **Bilibili (VIRAL) [ACAD].** On 7,407 videos:
  - Brightness positive.
  - Saturation negative.
  - Clarity positive.
  - Warm hue positive for micro-influencers, negative for macro-influencers.
  - — [Hong et al. 2025](https://profile.cpce-polyu.edu.hk/en/publications/how-videos-color-hue-style-affects-influencers-with-different-fol-2/)
- **Instagram travel (VIRAL) [ACAD].** Brightness positive; excessive contrast negative — [UNM / Son et al.](https://business.unm.edu/news/highlights/2025/04/unm-researchers-decode-the-science-of-scroll-stopping-travel-videos.html)
- **Brightness in MSV [ACAD].** One of the top three features in the MSV model — [arXiv 2604.19995](https://arxiv.org/html/2604.19995)
- **Douyin trending (descriptive) [ACAD].** Government-affiliated videos that dominate trending use "high levels of brightness and entropy and very short duration," designed to maximize attention. Descriptive; March–June 2020 data — [Lu & Pan, Stanford](https://par.nsf.gov/servlets/purl/10379525)
- **TikTok colour field test (VIEWS) [ACAD, n=6 videos].** On six new profiles, a black-and-white video got the best reach. Red and blue (most "preferred") underperformed.
  - Pirger et al., *Marketing & Menedzsment* 58(4), 2024. Anecdotal scale.
  - — [PTE journal](https://journals.lib.pte.hu/index.php/mm/article/view/7760)
- **Ring light / lighting setups:** no study isolates lighting. Vendor blogs (e.g. Loom) assert that poor lighting hurts engagement without data [FOLKLORE] — [Loom](https://loom.com/blog/lighting-for-video)

**Formats: green screen, split screen, slow motion, "satisfying"**
- **Green screen (VIEWS) [VENDOR].** 25.1% of measured videos broke out (≥2× the account's median views) vs a 24.4% all-format baseline.
  - Breakout by first frame: talking-to-camera 25.5%; text 25.2%; "shocking image" 30.4% (only 78 videos); product reveal 15.6%.
  - Sample: 4,777 measured from 12,943 labelled, Oct–Nov 2026.
  - Virlo says backgrounds too small to read on a phone are the most common reason these stall (not quantified). No retention data.
  - — [Virlo](https://virlo.ai/tiktok-formats/green-screen)
- **Split screen / multi-screen.** Covered in the earlier pass: a preprint found no comprehension cost. New here:
  - Eye-tracking (n=16) shows multi-screen produces a "segmented", rhythmic switching mode "without signs of attention breakdown" — [Novanská Škripcová, *Communication Today* 17(1), 2026](https://communicationtoday.sk/wp-content/uploads/05_Novanska-Skripcova_CT-1-2026.pdf)
  - In the 162k-TikTok study, split-screen was a modest negative for views — [arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)
- **Slow motion (VIRAL) [ACAD].** Stuppy, Landwehr & McGraw, JMR 2024 (covered in the earlier pass): slow motion raises virality and liking via processing fluency, especially for pleasant content with complex or subtle motion — [Tilburg record](https://research.tilburguniversity.edu/en/publications/the-art-of-slowness-slow-motion-enhances-consumer-evaluations-by-/)
- **"Oddly satisfying":** there are no direct studies (earlier pass; [Live Science](https://www.livescience.com/62091-oddlysatisfying-videos-satisfying.html)).

### Inferences
- The most defensible "visual" levers for TikTok watch-through are mostly *what* is in frame rather than *how* it is shot:
  - a real, relatable person, and a product shown alone or in interaction;
  - an expressive face early;
  - no logo or celebrity in the opener;
  - full-bleed vertical framing.

  Cinematographic choices (lens, angle, lighting style) have little WATCH evidence.
- Three independent academic datasets, on TikTok, Instagram Reels and Douyin, converge on non-monotonic effects of visual change:
  - inverted-U for shot count and pixel complexity;
  - inverted-U for sensation value, peaking near one cut per ~5 s in the MSV example;
  - negative effects of frequent framing-type transitions.

  This argues against "cut as fast as possible" and in favour of a moderate, purposeful cadence.
- Face size and close-ups may trade off by funnel stage. Big expressive faces and talking-to-camera help early VTR. Smaller face framing, less direct gaze and less close-up dominance were linked to higher CTR in 2020 data. That is an inference across separate metrics, not a single test.
- The gap between technical quality and engagement in SnapUGC (MOS r≈0.07–0.31), plus TikTok's lo-fi findings, suggests that resolution and sharpness are a floor (≥720p, no black bars), not a ceiling.

### Gaps
- **Searched, not found:** any study regressing TikTok *completion or watch %* on shot size, camera angle, handheld vs tripod, front vs rear camera, lighting type (ring vs natural), rule-of-thirds composition, push-ins or whip pans.
- **Searched, not found:** an experiment isolating camera shake → authenticity → watch time.
- **Searched, not found:** a Douyin or Kuaishou study using 完播率 (completion rate) as the outcome for visual features. Chinese-language databases (CNKI) were **not searched**.
- **Not obtained:**
  - Full-text turning points for the Xiao et al. inverted-U (paywalled).
  - Numeric results for Baig et al. 2025.
  - The Peng et al. EMAC effect sizes (abstract-only PDF).
  - The MDPI 12,842-Douyin-video paper (403).
- **Not searched (budget):** MicroLens dataset analyses; Dash Social, Vista Social and Socialinsider visual benchmarks; whip-pan / transition-specific data; TikTok Creative Center "Top Ads" frame-level insights by shot type.

---

## Q1. What do computer-vision / multimodal studies find about which visual features predict watch percentage or completion?

### Takeaway
Only one large CV study (SnapUGC, Snapchat Spotlight) uses watch-percentage outcomes and reports feature contributions. It finds that learned semantic/visual representations predict watch % fairly well (SRCC about 0.63 visual-only, about 0.70 with everything). Hand-crafted "quality" and "emotion" features add little or nothing.

TikTok and Douyin CV studies almost all use views, likes, shares or sales. Their recurring visual correlates are:
- human presence and expressive faces;
- brightness;
- moderate (not maximal) shot count and complexity;
- avoidance of wide shots;
- "real" over "special effects" looks.

### Cited Findings
- **SnapUGC (Li et al., Snap + CUHK, preprint Sept 2024)** [ACAD] (WATCH) — [arXiv 2410.00289](https://arxiv.org/html/2410.00289v1)
  - Data: 90k Spotlight videos, 10–60 s, more than 2,000 views each.
  - Outcomes:
    - Engagement continuation rate (ECR): the probability of watching beyond 5 s.
    - Normalized average watch percentage (NAWP).
    - The two correlate at 0.926.
  - The video-quality-assessment (VQA) baseline (per-frame semantic, per-frame distortion and per-clip action features) gave SRCC 0.625 for NAWP and 0.605 for ECR.
  - Cumulative additions to NAWP SRCC:
    - background sound → 0.636;
    - title and description → 0.651;
    - auto-captions → 0.657;
    - captioning-model mid-layer visual features → 0.689 (largest visual gain);
    - DOVER aesthetics → 0.696;
    - visual emotion → 0.690 (dropped; not adopted).
  - Transcripts added nothing (only about 30% of videos had usable speech).
  - MOS quality vs average watch time: SRCC 0.07–0.31.
- **VQualA 2025 EVQA-SnapUGC challenge (ICCV 2025 workshop)** [ACAD] (WATCH, ECR)
  - The winning team ensembled VideoLLaMA2 (with audio) and Qwen2.5-VL (frames + text only).
  - The audio-capable model "consistently outperforms" the visual-only one, so non-visual signals matter substantially.
  - — [arXiv 2508.02516](https://arxiv.org/html/2508.02516v1); [challenge report, ICCVW 2025](https://openaccess.thecvf.com/content/ICCV2025W/VQualA/html/Li_VQualA_2025_Challenge_on_Engagement_Prediction_for_Short_Videos_Methods_ICCVW_2025_paper.html)
- **TikTok social-anxiety corpus (arXiv 2601.15278, 2026)** [ACAD] (VIEWS)
  - Data: 162,965 videos, 5 frames each. Frames labelled zero-shot for format (selfie, professional, homemade, meme), shot type (close-up, wide, POV), special effects, number of people and environment.
  - SHAP results:
    - "real" ≈ +0.5;
    - professional, wide shot and text overlay ≈ +0.3–0.4;
    - special effects ≈ −1.3;
    - split-screen, homemade, AI-generated and selfie each modestly negative.
  - Happy and neutral faces were positive.
  - — [arXiv 2601.15278](https://arxiv.org/html/2601.15278v1)
- **Ling et al. (2021 data)** [ACAD] (VIRAL): wide shots about 1% viral vs about 17% non-viral; second-person POV 70% vs 60%; first-person 21% vs 28%. Classifier AUC 0.93 overall, 0.81 from content features alone — [arXiv 2111.02452](https://ar5iv.labs.arxiv.org/html/2111.02452)
- **Xiao, Li & Mou (2,511 TikTok product videos, 2020–21)** [ACAD] (VIRAL): inverted-U for number of shots and for pixel-level image complexity; vertical positive — [Internet Research 2026](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)
- **MSV model (arXiv 2604.19995, 2026)** [ACAD] (VIRAL)
  - 20 features: brightness, saturation, warmth, visual complexity, shots per second, shot duration, face size, face count, face duration, seven emotions, loudness, tempo, sound brightness.
  - Top importance: face duration, shots per second and brightness (about 52% together).
  - Inverted-U to behavioural engagement, replicated on TikTok science (n=10,000) and kids' short video (n=4,492).
  - — [arXiv 2604.19995](https://arxiv.org/html/2604.19995)
- **Douyin influencer ads (Yang, Zhang & Zhang 2022)** [ACAD] (SHARES → SALES): a 3D-CNN engagement saliency map shows engagement concentrates on humans, sad or happy faces and novel activities — [Wharton-hosted PDF](https://marketing.wharton.upenn.edu/wp-content/uploads/2023/02/02.16.2023-Yang-Jeremy-PAPER.pdf)
- **Douyin framing (Pan, Xia & Hou 2026)** [ACAD] (SHARES, SALES): frequent switching between functional, contextual and social framing reduces both outcomes — [JTAER](https://mdpi-res.com/d_attachment/jtaer/jtaer-21-00200/article_deploy/jtaer-21-00200.pdf)
- **Popularity-challenge entry (Liu et al., arXiv 2501.01422)** [ACAD] (VIEWS): video-only embeddings performed worse than tabular metadata (followers, duration, posting time). Play-count error (MAPE): 86.5% video-only vs 63.5% tabular-only — [arXiv 2501.01422](https://arxiv.org/html/2501.01422v1)
- **Duration dominates completion** (earlier pass): WebSci '26 and KDD '24 find video duration the strongest predictor of watching to the end — see `../tiktok_watch_through_retention_tactics/algorithm_metrics_evidence.md`.

### Inferences
- Since SnapUGC's best visual gain came from a *captioning* model's features, "what is happening and is it interesting" likely matters more for watch % than "how well it is shot." Low-level aesthetics matter but contribute a small increment.
- Where creator popularity and duration are in the model, they tend to dominate visual features (Ling; Liu). Any visual-feature effect is second-order and should be judged within duration buckets.

### Gaps
- No public TikTok or Douyin CV paper reports per-feature effects on *completion*. Platform-internal data (Kuaishou KuaiRand, Douyin) is used for recommender modelling but not for interpretable visual analysis, as far as I found.
- MicroLens and KuaiRec visual-feature analyses: **not searched** (budget).

---

## Q2. What does TikTok's own creative research (and the creative-analytics vendors) say about framing, faces, lo-fi vs polished, and production quality?

### Takeaway
TikTok and its partners consistently favour:
- native, vertical, full-screen, ≥720p video;
- real or everyday people (not celebrities), ideally talking to camera, with expressive faces;
- creator-made, lo-fi or "TikTok-first" looks over repurposed TV spots;
- multiple scenes.

TikTok also says polish is not the enemy: authenticity, not low budget, is the guardrail. Most figures are CONV or PERCEPT. The WATCH-grade figures are:
- +14% 2s VTR (talking head);
- −13% 6s VTR (celebrity);
- +17% / +5% 6s VTR (product shot / interaction);
- −14% 6s VTR (logo);
- −26% 6 s view time (outdoors);
- 1.7× 6 s view rate (exaggerated expression, 2020);
- 27% higher completion for native ads (as reported).

### Cited Findings
- **VidMob × TikTok Hook Analysis, 2023** [VENDOR+PLATFORM]. All items listed in Q0. 1,678 ads; 7.3B impressions — [VidMob](https://vidmob.com/resource/tiktok-hook-analysis)
- **VidMob × TikTok, 2020** [VENDOR+PLATFORM, older]:
  - Exaggerated opening expression: 1.7× 6 s view rate.
  - Face <20% of frame: +31% CTR.
  - Eye contact under half the duration: 1.7× CTR.
  - 4+ emotions: 3.3× conversion rate.
  - Text at 5–10 words/s: 2.1× 6 s view rate.
  - — [VidMob blog](https://vidblog.vidmob.com/blog/12-creative-insights-for-better-performing-tiktok-ads)
- **TikTok auction ML analysis, Dec 2021** [PLATFORM, older]:
  - ≥720p: +312% conversion.
  - 9:16: +91%.
  - Multiple scenes (e-commerce): +38% vs one continuous shot.
  - 5+ scenes (gaming): +171%.
  - Region-specific non-validation is disclosed for some items.
  - — [TikTok blog](https://ads.tiktok.com/business/en-US/blog/creative-that-drives-conversions)
- **TikTok creative best practices (help centre)** [PLATFORM]: 9:16, ≥720p, keep content in the UI safe zone, use sound — [TikTok Ads Help](https://ads.tiktok.com/help/article/creative-best-practices)
- **Lo-fi** [PLATFORM]: 33% stronger consideration for lo-fi or unpolished vs polished ads (Lumen for TikTok Marketing Science, 2021/2022) — via [TikTok Creative Center insights](https://ads.tiktok.com/business/creativecenter/insight) (not visible on my fetch); date discrepancy noted in [TikTok blog](https://ads.tiktok.com/business/en-US/blog/tiktok-center-of-the-internets-attention)
- **Native vs repurposed** [PLATFORM]: 27% higher completion for made-for-TikTok ads among prospects (Creative Center, as reported). MAGNA 2022: native ads watched 27% longer by new-to-brand viewers — [MAGNA](https://magnaglobal.com/entertaining-and-authentic-tiktok-ads-perform-best-with-consumers/)
- **"TikTok First" ads** [PLATFORM]: TikTok material reports about 3.3× clicks or shares for TikTok-First vs non-TikTok-First ads. It also reports a 2× increase in recall, intent and favourability from moving TV-style assets to TikTok-First (Marketcast 2022). Search-result summaries; primary decks were not text-extractable — [TikTok Creative Codes PDF](https://ads.tiktok.com/business/library/Creative_Codes_ENG.pdf)
- **TikTok attention blog** [PLATFORM]: "showing real people, using trends, and building a story" lead to longer view times. No figure given — [TikTok blog](https://ads.tiktok.com/business/en-US/blog/tiktok-center-of-the-internets-attention)
- **Creative Center Top Ads annotations (2026)** [PLATFORM, qualitative]: e.g. "immersive close-ups carry the viewer through the product promise" (Top 10% CTR ad) — [Creative Center](https://ads.tiktok.com/business/creativecenter/insight)
- **Emplifi (Facebook Reels)** [VENDOR] (WATCH):
  - Vertical: +9.1% / +23% / +38.5% retention at 3 / 10 / 30 s.
  - Person in first 3 s: +3.6% / +10.1% / −2.4%; reach −7.4%.
  - Slow pacing: +7.8% at 30 s.
  - Undisclosed sample.
  - — [Emplifi](https://emplifi.io/resources/facebook-reels-data/)
- **Sonar Seed (2026-Q1)** [VENDOR, unverified]: "face presence more than doubles view count." Seen only in a secondary PDF; no sample size or method — [Cloudinary-hosted PDF](https://res.cloudinary.com/dskdspfhg/image/upload/v1777544247/TikTok_Virality_Factors_2026___Hook_Aesthetic_Niche_Analysis_icdpgq.pdf)

### Inferences
- Platform research frames "lo-fi" as *creator-native grammar* (person, phone framing, vertical, native effects), not as low technical quality. TikTok simultaneously insists on ≥720p and no black bars. The practical synthesis: native-looking but technically clean.
- The VidMob "outdoors −26%" and "personal space" advice suggests that a believable, intimate setting (bathroom, kitchen, desk) beats generic scenic backdrops for early retention in ads. This is a single-source finding.

### Gaps
- The Creative Codes and Lumen PDFs could not be text-extracted, so the exact wording and footnotes of the lo-fi and TikTok-First stats could not be re-verified.
- No TikTok-published WATCH metric on lighting, camera angle, shot size, ring light or green screen was found.

---

## Q3. Is there evidence on shot length / cut rate and attention (film ASL, eye-tracking on vertical video)?

### Takeaway
Film studies show a century-long decline in average shot length, framed as filmmakers increasing control of attention. Short-form studies, however, mostly find *inverted-U* or negative effects of very high cut or transition rates on engagement. Eye-tracking on TikTok shows fast-paced content produces a "fragmented, reactive" gaze mode. No study links cut rate directly to TikTok completion.

### Cited Findings
- **Film ASL** [ACAD, older]: across 160 English-language films (1935–2010), shot lengths shortened. Shorter shots carry proportionately more motion. The authors attribute the trend to filmmakers exercising more control over viewers' attention — [Cutting et al., PMC3485803](https://pmc.ncbi.nlm.nih.gov/articles/PMC3485803)
  - A popular secondhand figure is about 12 s ASL in 1930 vs about 2.5 s today; approximate.
  - A larger analysis (9,400 + 1,550 films, 1912–2013) finds a log-linear decline — [PMC5849648](https://pmc.ncbi.nlm.nih.gov/articles/PMC5849648)
- **Eye-tracking on TikTok** [ACAD, n=16]: Novanská Škripcová, *Communication Today* 17(1), 2026. Lab study; 10 videos in four categories; gaze, facial expressions and electrodermal activity (EDA) recorded. — [PDF](https://communicationtoday.sk/wp-content/uploads/05_Novanska-Skripcova_CT-1-2026.pdf)
  - Lifestyle and entertainment: a "stable" mode anchored on the central image, with interface elements visited only sporadically.
  - Educational: stable image↔text switching, with text attracting early fixation. Viewers also checked the timeline (progress bar) when there were no dynamic cuts.
  - Fast-paced, sensitive content: "fragmented, reactive" mode with shorter fixations, more AOI shifts and repeated EDA peaks.
  - Multi-screen: "segmented", rhythmic switching without attention breakdown.
- **Centred subject** [ACAD, n=40]: longer fixations and fewer saccades than a moving subject (Baig et al. 2025) — [RealEye](https://realeye.io/blog/post/the-gravity-of-the-center-what-grabs-attention-in-vertical-videos/)
- **Cut and complexity curves in short video** [ACAD]:
  - Inverted-U for number of shots (TikTok) — [Xiao et al.](https://www.emerald.com/intr/article/doi/10.1108/INTR-07-2023-0521/1255369/Exploring-user-engagement-behavior-with-short-form)
  - Inverted-U for MSV, where shots per second is a top driver — [arXiv 2604.19995](https://arxiv.org/html/2604.19995)
  - Framing-transition frequency negative (Douyin) — [JTAER 2026](https://mdpi-res.com/d_attachment/jtaer/jtaer-21-00200/article_deploy/jtaer-21-00200.pdf)
  - Rapid scene changes negative (Instagram travel) — [UNM](https://business.unm.edu/news/highlights/2025/04/unm-researchers-decode-the-science-of-scroll-stopping-travel-videos.html)
- **Jump-cut / transition-frequency experiment** (Dost & Huang, Marketing Trends Congress 2026): hypothesises a saturating benefit of overlapping jump cuts on continued watching. Results not retrievable (PDF 404) — [MTC listing](https://archives.marketing-trends-congress.com/2026/pages/PDF/paper_professor_DOST_HUANG.pdf)
- **Comprehension cost of fragmentation** (earlier pass): *Communications Psychology*, via PsyPost — fragmented clips hold attention but impair encoding.
- **B-roll vs talking head (WATCH)** [FOLKLORE / single-creator test]: on an 8-min YouTube video, about 40% relevant B-roll gave about 84% completion vs 66% for talking head only and 74% for about 70% B-roll. This is long-form, a single channel, and no stats were reported — [OpusClip, Nov 2025](https://www.opus.pro/blog/does-b-roll-increase-watch-time)

### Inferences
- The film ASL trend shows cut rate is a tool for steering attention, not evidence that faster is better for completion. Short-form data points to an optimum, plausibly around one meaningful visual change every 3–6 s for talking or informational content. That range is extrapolated from the MSV example (12 shots per 60 s) and the vendor heuristics in the earlier pass. Genre matters: entertainment tolerates faster cutting than education.
- The finding that viewers glance at the progress bar when nothing changes on screen suggests static stretches invite "how long is left?" evaluation. This is a mechanism for drop-off, but an inference from one n=16 study.

### Gaps
- **Searched, not found:** a study manipulating cut rate and measuring TikTok completion.
- The Tartu thesis (Lankots 2026) on editing pace and attention timed out twice; findings unknown.
- Whip pans, match cuts and transition types: **not searched** specifically (budget). The only data is TikTok's qualitative Creative Codes guidance (see earlier pass).

---

## Q4. Where do sources conflict?

### Takeaway
There are five main conflicts:
- lo-fi vs polished;
- close-ups vs wider framing;
- direct vs averted gaze;
- first-person POV;
- fast vs slow pacing.

Most conflicts dissolve once outcome metric (WATCH vs CONV vs VIRAL), funnel stage, content genre and platform are separated.

### Cited Findings
- **Lo-fi vs polished.**
  - TikTok: lo-fi +33% consideration; native ads +27% completion — [Creative Center](https://ads.tiktok.com/business/creativecenter/insight); [MAGNA](https://magnaglobal.com/entertaining-and-authentic-tiktok-ads-perform-best-with-consumers/)
  - vs arXiv 2601.15278: "professional" production positively associated with TikTok views, "homemade" negatively — [arXiv](https://arxiv.org/html/2601.15278v1)
  - vs Penn State: low production value lowers credibility — [Penn State](https://www.bellisario.psu.edu/medialab/research-article/does-video-production-value-influence-the-credibility-of-science-informatio)
  - vs MAGNA: high creative quality boosts repurposed-ad memorability +37%.
  - Reconciling evidence: "real" look was positive in the same arXiv study, and SnapUGC finds technical quality only weakly related to watch time. Authenticity and technical quality are separate axes.
- **Close-up vs wider.**
  - Ling et al.: wide shots rare in viral videos.
  - VidMob/Snap: close-ups +120% VVR.
  - vs VidMob 2020: face <20% of frame +31% CTR; "limit close-ups".
  - vs arXiv 2601.15278: wide shots positive for views (single topic).
- **Direct gaze.**
  - VidMob 2023: talking to camera +14% 2s VTR.
  - vs VidMob 2020: <50% eye contact gives 1.7× CTR.
  - vs VidMob cross-platform 2021: direct gaze −6.67% view rate.
  - vs JCR (To & Patrick): averted gaze drives more clicks and purchases except for informational appeals.
- **First-person POV.** Peng et al. 2025: immersion and virality up — [EMAC](https://proceedings.emac-online.org/pdfs/A2025-126236.pdf). vs Ling et al. 2021: first-person less common among viral TikToks (21% vs 28%).
- **Fast vs slow.**
  - TikTok: "fast scene changes draw users in"; 5+ scenes +171% conversion (gaming).
  - vs inverted-U academic findings; Emplifi slow pacing +7.8% 30 s retention; Stuppy slow motion raises virality.
- **Person on screen.**
  - VidMob/TikTok and CreatorIQ: strong early hook.
  - vs Emplifi Reels: −2.4% 30 s retention and −7.4% reach.
  - vs Ling: emotion had little bearing on virality.
  - vs SnapUGC: visual emotion adds nothing to watch % prediction.

### Inferences
- A consistent reconciliation:
  - Faces, direct address and expressive close-ups win the *first 2–10 s* (hook/VTR).
  - Sustained watch-through and clicks depend more on content substance, product visibility and moderate pacing.
  - Over-reliance on the creator's face (large face, constant eye contact, many framing switches toward the presenter) may help the hook but hurt later metrics or sales. Douyin "social framing" was positive for engagement but negative for sales.
- "Polished vs lo-fi" is mostly a false binary in this evidence. The negative signals cluster on *ad-like* cues (logos, celebrities, repurposed TV formats, special effects, black bars), not on sharpness or good lighting.

### Gaps
- No head-to-head WATCH study on TikTok varies production polish while holding content constant.
- Conflicts are across platforms (TikTok, Snap, Facebook Reels, Instagram, Douyin, Bilibili) and years (2020–2026). Platform UI and algorithm changes may explain some disagreement; this was not testable with the sources found.
