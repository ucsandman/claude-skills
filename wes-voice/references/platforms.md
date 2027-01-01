# Platform fit: what each feed ranks, and how that shapes a draft

Read this after samples.md and stories.md whenever the piece is a public post. Voice comes from the samples. Shape comes from here. Each section carries its research date and sources so it can be checked. When the target platform's section is older than 60 days, or the platform has no section, refresh first with the query at the bottom and update this file in the same turn.

## X (researched 2027-01-01, from X's own source)

Source: github.com/xai-org/x-algorithm, commit 303c941 (2026-12-24). Read there: README.md (Notable Updates, Scoring and Ranking), home-mixer/params/param.rs and vm-ranker/params.rs (the weights match in both). X says these defaults track its main production values and that it runs experiments on top, so treat them as a snapshot, never as a promise of reach.

What changed since September:
- 2026-10-08: the ranking model got better at predicting how long someone will spend on a post.
- 2026-10-13: retrieval is now also trained to surface posts people read all the way through.
- Between 2026-11-25 and 2026-12-24: quote went from 5 to 7, "not interested" from -53.07 to -61.8.

What the ranker does. It predicts how likely this viewer is to take each action, multiplies each prediction by a weight and sums them. Weights: copy-link share 20, quote 7, reply 5 (plus 15 on an original post when the two accounts follow each other), DM share 5, follow 4, share 2.118, repost 1, like 0.708, link open 0.2. Time spent after clicking in carries 0.385 and dwell time 0.0075, both on continuous values. Negatives: report -234, not interested -61.8, mute -58.8, block -31.2. Posts from accounts the viewer doesn't follow are multiplied by 0.75.

Read the weights correctly. They scale a predicted probability, not a count. X's README names "1 report cancels out 468 likes" as the common mistake, and earlier versions of this file made it. Never write that one action is "worth" N of another.

Also in the code: a new-author boost for low-impression authors, with a 50,000 follower cap and a 2 hour post-age limit. There is no link penalty and no hashtag term among the weights. The video quality view weight is 0. There is a 25.0 weight on a predicted "posted a video" action that the README doesn't explain, so don't build advice on it.

Older and not re-checked against the code: Nikita Bier said on 2026-07-28 that links no longer need to go in replies, and Musk said in 2025-10 that a bare link with almost no description gets weak distribution (AdTechRadar 2026-07-28, Social Media Today 2025-10-19).

How a draft changes:
- Make it worth reading to the end. Short, one story, no filler lines. Signal: the October time-spent and read-through changes.
- Write it so one specific person would send it to another. Signal: the copy-link and DM share weights.
- End on a real question only when Wes wants the answer. Signal: the reply and quote weights. A question bolted on to collect replies is engagement bait and comes out.
- The text says exactly what the attached image or clip shows.
- The link can stay in the body next to a real description. Build detail can go in a first reply.
- Nothing that reads as hype or ragebait. Signal: the negative weights.
- Attach the real thing, image or clip, because it's the evidence. Don't claim video ranks higher.
- No hashtags. Nothing in the weights rewards them.
- Post when Wes can answer replies for the first 2 hours. Signal: the new-author boost's age limit.

## LinkedIn (researched 2026-09-06)

Sources: SocialPilot 2026-08-07, Stackmatix 2026-08-20, Sales & Marketing Engineers 2026-08-13, Piyush Mantri 2026-08-09, Melanie Goodman 2026-08-28 (summarizing LinkedIn's own published ranking note: "Long Dwell" and "Contribution" are the two heaviest actions).

What the ranker does. Long dwell is the top signal, the target is 31 to 60 seconds of reading, and a "see more" click counts. Comment quality and conversation depth beat likes; one-word comments and "comment YES" bait are classified and halve reach. The first hour of real discussion decides second and third degree distribution. Personal profiles out-reach company pages by about 70 percent. External links in the body are deprioritized. Replying to comments inside 30 minutes lifts total comments. Keep 12 or more hours between posts.

How a draft changes:
- Two short lines before the fold that make the reader click "see more". The event and the result, nothing else.
- The body is long enough to hold 30 plus seconds: what happened, what broke, what the fix was, what Wes actually believes. Every paragraph earns its place with a concrete detail. No bullet walls, no arrows.
- No link in the body. Name the product in plain words and put the URL in the first comment, posted immediately.
- End on a question a specific reader can answer with a sentence, not a yes.
- Wes replies to every comment in the first hour with substance.
- For a complex idea, lead with one clean infographic that turns it into a single visual. In the source playbook this was the single biggest reach lever (a 4K to 300K impressions jump in 6 months, reposted by execs and AI consultants). Use the epic-infographics / marketing-studio assets, not a text wall, when the point is a concept. (added 2026-09-07, source: r/AI_Agents laid-off-growth-marketer playbook, 1w9rja4.)
- Discovery is comment-led, not just reply-led. Commenting 4 to 5 substantive times a day on the ICP's own posts pulls them to Wes's profile faster than posting alone does. Do this the week before and during a launch, not only on replies to Wes's posts. (added 2026-09-07, same source.)

## Reddit, r/SideProject and similar builder subs (researched 2026-09-06)

Sources: GrowReddit 2026-07-04, RedditMaster r/SideProject rules page, GoGlobal 2026-05-14. Direct rules fetch is blocked to bots; re-check the sidebar in a browser before posting somewhere new.

Refresh 2026-11-26: MediaFast r/SideProject page (2026-09-21, 848K members, 3 rules, could not re-verify live either) and ThreadCite (rules reviewed 2026-06) agree with the above: posting your project is the point of the sub, buyer intent is low, the posts that work pair a crisp demo screenshot or GIF with the one problem it solves and a specific ask. Still removed: "check this out", affiliate or resold products, reposts, upvote asks. The 10% own-content guideline is how mods read the poster's profile.

What gets through. Commercial projects are fine when the post is the story and the building process, not the pitch. Removed: "check this out" posts, resold or affiliate products, reposts, upvote asks. Reciprocity is the contract there, comment on other people's projects the same day. Account age, karma and cross-sub activity gates exist on most builder subs; a pre-post modmail asking where the product fits often gets whitelisted.

How a draft changes:
- Title is the build story with a real timespan or number, never the product name alone.
- Body walks the decisions and what broke, with the product as the supporting detail. One link line at the end.
- Ask for what's missing, not for upvotes or signups.
- Wes comments on three other projects before posting and answers every comment.

### Replying in someone else's help thread (researched 2026-11-25)

Sources: Redship "Reddit self-promotion rules in 2026" (page dated 2026-07-02); MorphLLM "Claude Code on Reddit" 2026-03-12 (r/ClaudeCode is the largest Claude Code sub, 4,200+ weekly contributors). The r/ClaudeCode sidebar could not be read on 2026-11-25 (Reddit returned 403 to scripts and the browser extension was not connected), so Wes reads the rules box on the page before posting there.

What gets through. Mods open the commenter's profile before deciding on a removal, and a history that is mostly product mentions gets the comment pulled. Reddit's own guideline is about 10% of activity on your own stuff; some subs run closer to 99/1. The same product named in several subs on one day, with no history in them, trips the spam model.

How a draft changes:
- Answer the question first with something usable without the tool. Signal: comments that read as advice get upvoted, comments that read as a pitch get removed.
- Say "I built it" in the sentence that names the tool. Signal: disclosed affiliation raises trust, undisclosed gets reported.
- No link in the comment. The command or the name is enough; a link goes in a reply only when someone asks. Signal: link plus pitch is the pattern mods and the spam filter key on.
- One reply in one thread, never the same text across threads or subs. Signal: the cross-sub pattern is the fastest ban.

## Reaching a non-technical buyer (trades, local service, "normies"; researched 2026-09-06)

Use this when the product's real buyer is not on X/LinkedIn/HN/builder-Reddit: a trades owner, a local service business, anyone who has the problem and the money but never reads a launch thread. Sources: r/b2bmarketing 2026-05-26, r/DigitalMarketing, mrtask.com 2026-06-21, OneUp self-promo DB 2026-07-13. Basis: @thekitze 2026-09-06, "normies are clueless and would gladly pay; indiehackers are hard to sell to."

Where they are, ranked: local trade Facebook groups and regional associations (highest trust); Google Business Profile and Nextdoor for local search; r/smallbusiness software/systems threads (the one general sub where an owner evaluating tools is on-topic); direct local outreach. Not the trade pro subs, which ban outside posts (r/HVAC routes outsiders to r/hvacadvice, homeowner Q&A only), and not builder subs for selling.

How a draft changes:
- Sell relief, not tech. "The call got answered and the quote went out while you were on the job" beats "AI back office". Say it the way the owner would say it on the phone.
- On r/smallbusiness or a trades group, lead with the shop's problem and ask for their reality. A feedback post ("is the missed call your biggest leak, or is it X?") is on-topic; a launch pitch gets removed. No link in the post, demo link in a comment only if asked.
- 58% of subs ban self-promo or gate it 9:1 (OneUp DB). Check the exact sub's sidebar before posting and comment in the community first.
- The highest-conversion move is usually not a broadcast post at all: a helpful comment in an existing "what software do you use" thread, or direct outreach with a demo link, beats any launch.

## Hacker News (researched 2026-09-14)

Sources: HN's own Show HN guidelines (news.ycombinator.com/showhn.html) as quoted by Favors.dev 2026-08-03; daily.dev Ads 2026-06-03; Flowjam 2026-06-22.

What gets through. A Show HN is only for "things people can run on their computers or hold in their hands". A blog post, a waitlist, a landing page with no product behind it, a newsletter or a point release gets flagged. Two conditions catch people out: the project has to be yours, and you have to be present to discuss it. The guidelines also ask you to lower the barrier as far as it goes, which is why the email wall is the most complained-about thing in Show HN threads. The non-trivial rule is the one that aged hardest in the AI era: readers apply it before they finish the title, so the post has to say how and why it was built, personally. Front page needs roughly 30 to 50 upvotes in the first hour (daily.dev 2026-06), and there is no way to buy position, no scheduling and no hunter.

How a draft changes:
- Title is boring and specific, with a digit, a version or a time box. "Show HN: I cut my AWS bill 82% with a 200-line Lambda" beats "How I saved money on AWS" (Flowjam 2026-06). No superlatives, no adjectives, nothing that reads like an ad.
- The link goes straight to the thing a reader can run, not to a marketing page.
- The first comment is the real launch post, written before posting: who Wes is, one sentence of what it does, the problem, why he built it, the technical part, what is different, then the ask for feedback.
- Name the ugly thing yourself in the first comment. An unsigned binary, a missing platform, a known false positive: HN finds it in ten minutes, and stating it first reads as honesty while omitting it reads as hiding.
- No email wall, no sign-up gate between the link and the working product.
- Answer every comment fast and technically, in the first hour. Response speed matters more than post time. Never ask for votes, anywhere, including other channels.

## Refresh procedure

X comes from its own repo, not from blogs: read the README's Notable Updates and `home-mixer/params/param.rs` at the latest commit (`gh api repos/xai-org/x-algorithm/contents/home-mixer/params/param.rs -H "Accept: application/vnd.github.raw"`) and record the commit.

For the rest, run these through web_search, read two current sources per platform, then rewrite that platform's section with today's date. Write what the source says, never a guarantee:
- "LinkedIn algorithm <month year> what's working dwell time comments"
- "r/<sub> rules self promotion <year>" plus the sub's sidebar in a browser
- "Show HN what works <year>" for HN
Keep the "How a draft changes" list tied to a named signal. A rule with no signal behind it gets deleted.
