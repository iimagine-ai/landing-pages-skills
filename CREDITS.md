# Credits

Each skill here is original text written by IIMAGINE. It was built from the open-source skills below (all MIT unless stated), with the additions listed. The text of a source skill is not copied; overlap is checked before a skill is published.

### Landing page A/B test plan

Built from:

- [landing-page-optimizer by guia-matthieu](https://github.com/guia-matthieu/clawfu-skills/blob/main/skills/content/landing-page-optimizer/SKILL.md) (MIT)
- [landing-pages by LeadMagic](https://github.com/LeadMagic/gtm-skills/blob/main/skills/inbound/landing-pages/SKILL.md) (MIT)

What IIMAGINE added:

- Works out the visits and the weeks a test needs from the current conversion rate, with a table, before it starts
- Sets the winner rule in numbers before any result is seen and refuses to read the test early
- Uses full weeks and the same traffic mix for both versions, so a weekday or source effect does not decide it
- Ends with the next test or the adoption, so every test feeds the next

### Landing page body copy and proof

Built from:

- [copywriting by LeadMagic](https://github.com/LeadMagic/gtm-skills/blob/main/skills/creative/copywriting/SKILL.md) (MIT)
- [landing-copy by ericrisco](https://github.com/ericrisco/rsc-harness/blob/main/skills/landing-copy/SKILL.md) (MIT)

What IIMAGINE added:

- Writes every section as feature, benefit, proof, so no benefit stands alone
- Ranks proof types by how checkable they are and puts the strongest next to the claim it backs
- Applies the rule against fake reviews and requires permission for named people
- Cuts a section when no proof or visitor question supports it

### Landing page calls to action and forms

Built from:

- [landing-page-optimizer by thatrebeccarae](https://github.com/thatrebeccarae/claude-marketing/blob/main/skills/landing-page-optimizer/SKILL.md) (MIT)
- [page-cro by Humblytics](https://github.com/Humblytics/humblytics-marketing-skills/blob/main/skills/page-cro/SKILL.md) (MIT)

What IIMAGINE added:

- Asks for only the details the follow-up really uses and counts every extra field as a cost
- Writes labels, errors and touch-target sizes to the accessibility rule so a form is usable on a phone
- Adds one qualifying question for lead pages, because the page cannot see lead quality
- Writes the consent line and the thank-you handoff so the form is complete

### Landing page headline and hero

Built from:

- [landing-page-copy by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/landing-page-copy/SKILL.md) (MIT)
- [landing-page-copywriter by OneWave-AI](https://github.com/OneWave-AI/claude-skills/blob/main/landing-page-copywriter/SKILL.md) (MIT)

What IIMAGINE added:

- Gives three options of different types (clear, benefit, proof), each checked for a claim with proof
- Runs a five-second test the agent can apply: what is it, who is it for, what do I do
- Copies the promise from the ad or link, so the first words the visitor sees match what brought them
- Marks any word that is a superlative or a result and ties it to proof or removes it

### Landing page message match with ads

Built from:

- [landing-experience-checker by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/orchestrate/landing-experience-checker/SKILL.md) (Apache-2.0)
- [ad-creative-builder by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/orchestrate/ad-creative-builder/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Scores six promise types one by one (offer, price, wording, audience, image, action) instead of giving one vague score
- Treats a price or term difference as a blocker, since it can mislead visitors
- Says which side to fix: the page when the ad is true and specific, the ad when it promises something the page cannot
- Handles many ads for one page with one variant per main promise

### Landing page mobile and speed checklist

Built from:

- [ads-landing by BenAIOS](https://github.com/BenAIOS/benai-skills/blob/develop/plugins/ads/skills/ads-landing/SKILL.md) (MIT)
- [landing-page-optimizer by thatrebeccarae](https://github.com/thatrebeccarae/claude-marketing/blob/main/skills/landing-page-optimizer/SKILL.md) (MIT)

What IIMAGINE added:

- Reads the three Core Web Vitals against the published thresholds at the 75th percentile and says whether the numbers are field or lab
- Maps each failing metric to its usual causes on a landing page (hero image, late banners, heavy scripts)
- Orders fixes by expected gain and effort, so the first fix is the cheapest big one
- Checks the phone view of the first screen and the touch targets, not only the speed score

### Landing page objections and FAQ

Built from:

- [page-cro by MoizIbnYousaf](https://github.com/MoizIbnYousaf/marketing-cli/blob/main/skills/page-cro/SKILL.md) (MIT)
- [landing-page-copy by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/landing-page-copy/SKILL.md) (MIT)

What IIMAGINE added:

- Starts from real evidence of doubt (support questions, lost sales, review complaints) and marks every other objection as a guess
- Sorts doubts into price, trust, fit, effort and timing, so each gets the right kind of answer
- Answers with proof or with an honest limit, never with a claim the owner cannot back
- Places each answer next to the point of doubt and keeps the FAQ short

### Landing page offer and audience brief

Built from:

- [launch-page-strategy by MustBeSimo](https://github.com/MustBeSimo/web-design-studio/blob/main/skills/launch-page-strategy/SKILL.md) (MIT)
- [landing-page-cro by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/landing-page-cro/SKILL.md) (MIT)

What IIMAGINE added:

- Works out the conversion rate the page must reach from the traffic cost and the target cost per result, so the brief starts from a number
- Separates facts the owner can prove from guesses and lists every missing proof before any copy is written
- Limits the page to one offer and one action and says when a second action must become a second page
- Writes the value statement in one fixed sentence the copy skills reuse, so the page does not drift

### Landing page audit

Built from:

- [page-cro by Humblytics](https://github.com/Humblytics/humblytics-marketing-skills/blob/main/skills/page-cro/SKILL.md) (MIT)
- [landing-pages by LeadMagic](https://github.com/LeadMagic/gtm-skills/blob/main/skills/inbound/landing-pages/SKILL.md) (MIT)

What IIMAGINE added:

- Checks the data and the tracking before judging anything, so no fix is based on wrong numbers
- Scores each fix by impact and effort with a table and orders them, so the first fix is the one worth most
- Compares the page with the owner's own results for the same traffic source, not with a generic benchmark
- Sends each fix to the one skill that owns it

### Landing page structure and wireframe

Built from:

- [wireframe-writer by yaxeen](https://github.com/yaxeen/storytelling-skills/blob/main/skills/wireframe-writer/SKILL.md) (MIT)
- [wireframe-reviewer by yaxeen](https://github.com/yaxeen/storytelling-skills/blob/main/skills/wireframe-reviewer/SKILL.md) (MIT)

What IIMAGINE added:

- Chooses page length from the commitment the action asks for, with a written rule, instead of a fixed template
- Gives every section one job and one question it answers, and cuts any section that answers none
- Places the action at fixed points (first screen, after the proof, at the end) and forbids a second competing action
- Writes the wireframe in mobile order first, because most paid visits are on phones

### Landing page SEO basics

Built from:

- [product-seo by tipsai](https://github.com/tipsai/product-seo/blob/main/skills/product-seo/SKILL.md) (MIT)
- [landing-page-copy by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/landing-page-copy/SKILL.md) (MIT)

What IIMAGINE added:

- Starts with the decision whether the page should be indexed, because paid-only and thank-you pages usually should not be
- Ties the title and the first heading to the same promise as the ad and the hero
- States only what Google documents (the keywords tag is unused, the description has no length limit but is cut to fit) and says where a limit is not documented
- Gives a settings list the page builder can copy

### Landing page thank-you page

Built from:

- [thank-you-page by coleschaffer](https://github.com/coleschaffer/copywritingskills-rmbc/blob/main/skills/thank-you-page/SKILL.md) (MIT)
- [landing-page-cro by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/landing-page-cro/SKILL.md) (MIT)

What IIMAGINE added:

- Confirms what happened and what comes next with a time the business can keep, which cuts follow-up questions
- Allows one secondary step at most and checks it does not compete with the result already counted
- Sets the page to stay out of search and the result event to fire once
- Writes the confirmation message to match the page, so the visitor sees one voice

### Landing page tracking and events

Built from:

- [landing-page-cro by SkillMedev](https://github.com/SkillMedev/skills/blob/main/skills/landing-page-cro/SKILL.md) (MIT)
- [ads-landing by BenAIOS](https://github.com/BenAIOS/benai-skills/blob/develop/plugins/ads/skills/ads-landing/SKILL.md) (MIT)

What IIMAGINE added:

- Names the recommended event for each result, so reports and ad tools understand it
- Fires the conversion once on a real success, not on a page reload of the thank-you page
- Keeps the source tags through form steps and redirects, so the result is credited to the right traffic
- Ends with a test table the owner can run before any traffic is sent

### Landing page visual and layout guidance

Built from:

- [landing-copy by ericrisco](https://github.com/ericrisco/rsc-harness/blob/main/skills/landing-copy/SKILL.md) (MIT)
- [landing-page-optimizer by thatrebeccarae](https://github.com/thatrebeccarae/claude-marketing/blob/main/skills/landing-page-optimizer/SKILL.md) (MIT)

What IIMAGINE added:

- Briefs each image by its job (show the product, the result or the people) and prefers real images the owner holds
- Sets one visual priority per screen so the action button is the strongest element
- Writes size and touch-target rules for phones, with the accessibility numbers named
- Adds alt text and image dimensions to the brief, which also protect speed

### Audit and improve a landing page

Built from:

- [page-cro by Humblytics](https://github.com/Humblytics/humblytics-marketing-skills/blob/main/skills/page-cro/SKILL.md) (MIT)
- [landing-experience-checker by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/orchestrate/landing-experience-checker/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Fixes tracking before judging the page, so changes never rest on wrong numbers
- Runs the message-match check on the ads that send most of the traffic, which is often the cheapest fix
- Sends only the large changes to a test and applies small clear fixes directly after approval
- Records what changed and when, so the next audit can judge it

### Create a landing page

Built from:

- [launch-page-strategy by MustBeSimo](https://github.com/MustBeSimo/web-design-studio/blob/main/skills/launch-page-strategy/SKILL.md) (MIT)
- [wireframe-writer by yaxeen](https://github.com/yaxeen/storytelling-skills/blob/main/skills/wireframe-writer/SKILL.md) (MIT)

What IIMAGINE added:

- Stops at the brief if the main claim has no proof, so no page is written on an unproven promise
- Holds the build until the owner approves the draft, and holds publishing until speed, tracking and search settings pass
- Keeps one action and one offer through every step
- Ends with a dated review against the needed conversion rate

### Run a landing page A/B test

Built from:

- [landing-page-optimizer by guia-matthieu](https://github.com/guia-matthieu/clawfu-skills/blob/main/skills/content/landing-page-optimizer/SKILL.md) (MIT)
- [landing-pages by LeadMagic](https://github.com/LeadMagic/gtm-skills/blob/main/skills/inbound/landing-pages/SKILL.md) (MIT)

What IIMAGINE added:

- Writes the decision rule before any result exists
- Reads the test only after the planned whole weeks and the minimum conversions
- Keeps one change per test
- Ends with the owner's decision and the next test
