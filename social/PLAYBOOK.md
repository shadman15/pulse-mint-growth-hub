# Pulsemint social playbook

How every post in `queue.json` should be written from December 2026 on. It is
based on what the top LinkedIn creators actually do, and on what the 2026
LinkedIn and Facebook data says gets reach. Read this before writing anything.

## The one-line version

Write about **getting and keeping work**, not about voice agents. Open with
something a stranger would stop scrolling for, often a story that seems to be
about something else, then turn it into a point a small business owner can use
today. Mention Pulsemint rarely and lightly.

## What the research says

**What the algorithm rewards (LinkedIn, 2026)**
- **Dwell time is the main signal.** Posts people actually read beat posts they
  skim. Top posts average about 200 words, and median engagement rises with
  length. Short lines, lots of white space, a story that pulls you down the page.
- **Saves and private shares beat likes.** Write things people want to keep:
  scripts, sums, checklists, frameworks.
- **Proper comments help, one-word ones do not.** End on something people have
  an opinion about, not "comment below".
- **External links cost reach**, roughly 19% to 60% depending on the study, and
  a link in the first comment no longer gets round it. Facebook is similar: Meta
  says 97.3% of feed views go to posts with no outside link.
- **Stay on one broad topic.** LinkedIn's 2026 ranking model rewards accounts
  that stick to a consistent theme. So off-topic stories must always land back
  on the niche.
- **Generic, AI-sounding posts get suppressed.** Every post needs a real point
  of view or a specific detail.
- **Hashtags make little difference.** Skip them.
- **Formats, best to worst:** document carousels, native video, an image with
  text, then plain text. Image posts get roughly three times the engagement of
  text-only posts.

**What the top creators do**
- **Tension in the first line, no warm-up.** Bold claim, curiosity gap, a
  number, or the opening of a story. Eight to ten words.
  - Ken Cheng: "I turned down £50,000 on Saturday. For a bike ride with my son."
  - Chris Donnelly: "IKEA replaced 8,500 customer service roles with AI..."
  - Eric Partaker: "Your best people don't complain. They update their resumes."
- **They talk about the reader's life, not their own product.** Lara Acosta:
  "my content is never about me, it's about them."
- **They use top-of-funnel topics that everyone recognises**, even in a narrow
  niche, then bring them back to it.
- **A personal or off-topic opening that turns into a business point**: a
  salary story, a mistake, a family moment, a famous company, a joke about a
  feed cliché.
- **The ending does the asking.** A checklist people apply to themselves, a
  firm opinion, or a question with an obvious answer they want to give.
- **A consistent visual look** so their posts are recognisable in the feed.
  Real photos of the person, plus framework visuals and diagrams people save.

## The content mix

Rotate through these five types. Never run two of the same type back to back.

| Type | Share | What it is | Example |
| --- | --- | --- | --- |
| **The detour** | about 30% | A true story from somewhere else (history, a famous company, Lowestoft, pop culture) that turns into a lesson about getting work | Domino's 30 minutes, the Lowestoft herring fleet, Mariah Carey's 26 years |
| **The laugh** | about 20% | Something every tradesperson or small business owner will recognise and laugh at, then a real point | The contacts in every tradesperson's phone, three quotes and one turned up |
| **Steal this** | about 25% | A script, sum or checklist they can use today. Built to be saved | The follow-up text after a quote, the review request, the Google listing checklist |
| **The hard truth** | about 15% | A firm opinion people will agree or argue with | The busy month is the dangerous one |
| **Pulsemint** | about 10% | A light mention of what Shadman builds, inside a post that is useful without it | One line at the end of the Domino's post |

**Topics that belong in the niche:** what an enquiry is worth, where work comes
from, speed of reply, following up quotes, lost leads sitting in your phone,
reviews, the Google listing, repeat customers, word of mouth, feast and famine,
seasonal demand, turning up, pricing conversations, January planning.

**Topics to keep rare:** how the voice assistant works, what it will not do,
AI honesty. These went out a lot in October and November 2026.

## Writing rules

**The structure:**
1. A hook of one or two short lines.
2. A re-hook that makes them click "see more".
3. The story or setup, in short lines.
4. The turn: "Here's the bit that matters for you."
5. The useful part: a sum, script, list or reframe.
6. A last line that invites a reply naturally.

**Length.** LinkedIn: 150 to 250 words. Facebook: 60 to 120 words, blunter and
funnier, and more likely to end with a question.

**Voice.** Plain English, the way a tradesperson talks. UK spelling. No em
dashes. No marketing words. No hashtags. At most one emoji, on Facebook only.

**Links.** None in the post body by default. The website is on every image. Add
a link only when the post is pointless without it.

**Honesty, which matters more than reach:**
- Never invent a customer, case study, testimonial, statistic or first-person
  story about Shadman. A trade audience can smell it, and it is his name on it.
- Every outside story or figure has to be checked against a real source before
  it goes in the queue.
- Worked sums use clearly hypothetical numbers ("say your average job is £600").
- Scripts for the reader can use placeholders like [name] or [link].
- The assistant tells callers it is an AI if they ask, does not quote prices,
  and does not promise dates.

## Images

Every post gets an image. Cards are built in the brand style: dark green
`#04110c`, mint `#34d399`, Inter, with `pulsemint.co.uk` in the corner. They are
1200x1200 and saved to `public/social/`, which the site serves at
`https://pulsemint.co.uk/social/<name>.png`.

Rotate through these formats:
- **Phone mock-ups**: a text conversation, a contacts list, a message to steal.
  These stop the scroll because they look like a screenshot.
- **Big-type facts**: one striking number or date from the story ("26 years",
  "$2,000", "1913").
- **Frameworks people save**: a sum, a five-question worksheet, a checklist, a
  simple chart.

Do not use company logos or anyone else's branding on a card. Mentioning the
company by name in the text is fine.

**What would help most:** real photos of Shadman, in the van, at the desk, on a
call, around Lowestoft. Posts with a real face consistently outperform designed
cards. As soon as there is a folder of them in the repo, use one on every third
or fourth post.

## Timing

Monday, Wednesday and Friday. LinkedIn goes out around midday UK time, between
11:30 and 13:00. Facebook goes out in the evening, between 18:30 and 19:30. In
December and January UTC is the same as UK time. During British Summer Time,
subtract an hour.

## Not possible yet

`publish.mjs` can only post a single image to LinkedIn and Facebook.
- **Carousels (LinkedIn document posts)** are the best-performing format on the
  platform and are not supported. Adding them needs the LinkedIn Documents API.
- **Video** is not supported on LinkedIn or Facebook. A `video` item would fall
  through to the text branch and go out without the video. Facebook video is a
  small change. LinkedIn video needs the multi-part upload flow.

Do not queue either format until the publisher supports it.

## Sources

- Creator, *Anatomy of a viral LinkedIn post* (68,944 posts):
  https://www.getcreator.io/data/anatomy-of-viral-linkedin-posts
- ViralBrain, *LinkedIn Content Intelligence Report Q3 2026*:
  https://www.viralbrain.ai/blog/linkedin-intelligence-report-q3-2026
- All In, *LinkedIn's algorithm reset in 2026*:
  https://media-all.in/en/blog/linkedin-fall-2026-algorithm-changes/
- MagicPost, *Top 20 LinkedIn creators in the UK (2026)*:
  https://magicpost.in/blog/top-linkedin-creators-uk
- ConnectSafely, *3 viral creators decoded*:
  https://connectsafely.ai/articles/best-content-linkedin-viral-creators-2026
- Kleo, *Lara Acosta*: https://kleo.so/blog/lara-acosta
- dev.to, *Viral LinkedIn post patterns, April to May 2026*:
  https://dev.to/getchime/viral-linkedin-posts-patterns-april-may-2026-55df
- Taplio, *99 LinkedIn post ideas*: https://taplio.com/blog/linkedin-post-ideas
- Buffer, *Facebook marketing strategy 2026*:
  https://buffer.com/resources/facebook-marketing
