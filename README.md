# MenoPaws

**Turning menopause stories into research data, self-advocacy and guided community.**

MenoPaws is a place for education, self-advocacy and community building around perimenopause and menopause. Paws, a friendly menopausal cat in a pink beret, guides each woman through her story in her own words. She leaves with an editable summary to bring to her doctor and a personal toolkit. If she chooses, her answers join the MenoPaws pilot, shown publicly only as group totals.

Built in one day at **Build For Her**, a women's health hackathon during SF Tech Week 2026.

**Project page and design notes:** [okipie.com/lab/menopaws](https://www.okipie.com/lab/menopaws)

## Live site

**[agentops-aby.github.io/MenoPaws](https://agentops-aby.github.io/MenoPaws/)** is the MenoPaws pilot. It stores real answers securely. The old link, `/MenoPaws/pilot/`, opens the same page.

**How it works**

- **Log in first.** The homepage has one button: **Log in to start my story**. She creates a free account (email and password, Amazon Cognito) or logs in, and her story starts straight away. Learn, Prepare, Resources and About are open to everyone.
- **One question at the end.** After her summary: **Add your answers to the MenoPaws pilot?** with **Yes, add them** or **No, keep private**. Either way her doctor summary is saved privately to her account.
- Her story is cleaned on her device (names, places, dates, contact details) and the server removes contact details again.
- Answers go to encrypted AWS databases (DynamoDB with a MenoPaws-only encryption key, 35-day backups, audit logging). Only the MenoPaws team can read them. Her email lives only in the login service, never next to her answers.
- Never stored: name, city, exact age, wellbeing or safety answers, medication names.
- In **My account** she can see, change or delete what she saved or shared, add monthly check-ins with her own chart, or delete her account and everything in it.
- **Paws Goss** (Discussion): members only, under a nickname. Every post and reply is approved by the MenoPaws team before it appears; posts mentioning self-harm or danger show helplines at once and go to the top of the queue. Posts are never used for research.
- Patterns show live group totals only once 10 or more women have shared.
- Works on phones: a Menu button, the phone's back button, and a "here's what to expect" step before the first question.
- The page loads no trackers or third-party fonts.

## The problem

Women in the menopause transition are often told their symptoms are "just stress." Their experiences rarely become evidence: most menopause data comes from company-owned apps or clinic patients, and women get little back for sharing.

## What it does

1. **Welcome** - Why MenoPaws exists, the pain points women recognize, and one clear "Log in to start my story" button.
2. **Learn** - A plain-language, step-by-step intro to perimenopause and menopause.
3. **Prepare** - Evidence-based habits for bones, heart, hot flashes and sleep, pelvic health and mood, collected into her own plan.
4. **Tell your story** - A guided chat with Paws: her story in her own words, then quick questions on symptoms, pregnancy history, health background, daily life and wellbeing. A live panel shows her story turning into structured data.
5. **Your summary** - An editable doctor summary with "things to consider together," questions to ask, a personal toolkit and helplines, then one yes/no question about sharing.
6. **Patterns** - A dashboard of what women have shared: world map, symptoms by age, ethnic background with subgroups, pregnancy history, sleep and more.

Also: **Discussion** ("Paws Goss," a team-moderated community), **Resources** (vetted organizations, care platforms, apps, helplines and studies), **About us**, and **My account**.

## Meet Paws

Paws reacts to what she hears: she talks with an opening mouth, flushes during a hot flash, gets sleepy, foggy or shivery when those symptoms are picked, and pops her beret when clicked. On the homepage her eyes follow the cursor, and when the page loads she does a joyful jump that releases a burst of hearts on landing.

## Privacy and safety by design

- **Private by default.** Her doctor summary stays in her account. Nothing is shared unless she taps **Yes, add them**.
- **One clear question.** A plain yes or no, and she can change or delete it any time in My account.
- **De-identification.** Names, places, dates and contact details are removed from her story before it is saved.
- **Never shared.** Wellbeing and safety answers, medication names, and name, email and city.
- **No one singled out.** A group appears on the dashboard only when at least 10 women share it.
- **Immediate support.** Reporting low mood or feeling unsafe at home shows the 988 Suicide & Crisis Lifeline or the National Domestic Violence Hotline right away.
- **Not a diagnosis.** MenoPaws helps her ask; her clinician answers.

## Run it

No build step and no dependencies: `index.html` is the whole app, with fonts built in. It talks to the MenoPaws API on AWS, which only accepts requests from the live site.

To publish with GitHub Pages: push this folder to a repository, then go to **Settings → Pages** and deploy from the main branch.

```
menopaws/
├── index.html                    # the whole app: HTML, CSS and JavaScript in one file
└── assets/
    ├── paws-character.svg        # original Paws character art
    ├── paws-eyes-closed.svg      # closed-eye pose
    ├── paws-mouth-resting.svg    # resting mouth
    ├── paws-mouth-talking.svg    # open, talking mouth
    ├── menopaws-poster.png       # 9:16 announcement poster
    └── logo/                     # primary, stacked, reverse and icon logos
```

## Sample data

- Until enough women have shared, the Patterns dashboard shows **synthetic sample stories**, clearly labeled. They are not real people.

## Next steps

- A university research partner, with ethics review
- A moderated community to learn and speak up together
- Spanish-language support

## Team

- **Cristina Cojocaru** - Provided medical expertise for the narrative survey.
- **Apoorva Patil** - Led product management towards final deliverables.
- **Vanessa Lew** - Shared menopause experience for product honesty.
- **Esha Menon** - Contributed group leadership and user testing.
- **Sonia Tiwari** - Designed the character and user experience.
- **Paws** - Kept us cutely motivated.
- **Claude** - Supported vibe coding.

## Key sources

- 2025 Perimenopause Focus survey of US working women ages 30 to 60, reported in *Patient Care* (Nov 2025)
- Faubion et al., "Impact of menopause symptoms on women in the workplace," *Mayo Clinic Proceedings*, 2023
- Kling et al., menopause training survey of residents, *Mayo Clinic Proceedings*, 2019
- Avis et al., Study of Women's Health Across the Nation (SWAN), *JAMA Internal Medicine*, 2015
- US Office of Management and Budget, SPD 15 race and ethnicity standards (2024)

*General information only, not medical advice.*
