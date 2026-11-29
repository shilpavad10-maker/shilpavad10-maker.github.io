# Cancer Care: Build the First Page

A step-by-step guide to building the first page of the **Cancer Care** blog on GitHub Pages. Follow the parts in order. Parts 1 and 2 are the thinking (your definitions and your project description). Part 3 is the building (a calm, readable website with images).

> **Your job is to make this your own.** The drafts below are starting points. Read each source yourself and rewrite every definition and sentence in your own words. Your mentor will review them with you.

---

## Part 1: Make three decisions

### Decision 1: What does "late diagnosis" mean?

There are two common meanings:

| Meaning | What it says |
|---|---|
| **Advanced stage at diagnosis** | This refers to cancer that has already grown and spread to other areas of the body, usually referring to Stage III or Stage IV|
| **Delayed diagnosis** | A diagnosis that is late due to a patient's hesitation in seeking help which leads to a lag between the first symptoms that appeared and the final medical detection of the disease. This is typically at a stage where the diagnosis begans worsening which causes there to be a limitation to the treatments.
|

**Chosen definition for this blog: advanced stage at diagnosis (stage III or IV).**

Why this choice: Advanced stage diagnosis is a main focus because it refers to a certain point of the diagnosis where the cancer has grown very deeply into the tissues nearby, reaching areas such as the lymph nodes and therefore spreading into organs before it is first detected. It shows how dangerous it starts to become if it is not detected at an early stage, affecting more parts of the body.

**Draft definition (rewrite in your own words):**

>In this blog, the term "late diagnosis" refers to a point in the diagnosis where the patient's cancer was first detected at a more serious stage, either stage III or IV. At stage III the cancer has moved farther to other tissues but has not reached distant organs. However, stage IV refers to metastatic cancer in which it has spread to distant organs and other parts of the body.

**Sources to read and cite:**

- Late stage defined as stage III and IV, in a peer-reviewed study: [Ismail et al., Journal of Public Health Research]
https://pubmed.ncbi.nlm.nih.gov/35912393/
- Plain-language explanation of stage III (locally advanced) versus stage IV (spread to other organs): [GRAIL, "Why Finding Cancers Before It's Too Late Matters More Than Ever"](https://grail.com/stories/why-finding-cancers-before-its-too-late-matters-more-than-ever/). Note that GRAIL is a company that sells cancer screening tests, so use it for the stage explanation and confirm the numbers with a neutral source.
- **Also find and cite** the National Cancer Institute's cancer staging page (cancer.gov). A government health source is stronger than a company page for your definition.
https://www.cancer.gov/about-cancer/diagnosis-staging/staging
National Cancer Institute. “Cancer Staging.” National Cancer Institute, 14 Oct. 2022, www.cancer.gov/about-cancer/diagnosis-staging/staging. Accessed 29 Nov. 2026.
### Decision 2: Who are "the people around them"?

**Chosen focus: caregivers and close family** (spouses and partners, parents, adult children, siblings, and close friends who help with daily care).

Why this choice: it is specific enough to write about well. Children, classmates, and coworkers could be future topics.

**Draft (rewrite in your own words):**

> The term "the people around them" refers to the community they surround themselves with during their treatment as well as their recovery. This includes close relatives and friends along with caregivers that are constantly surrounding them and helping them through their journey. They help in several different ways including taking them to their appointments, assisting with their daily needs, and providing strong emotional and physical support for them.

**Sources to read and cite:**

- Caregivers of people newly diagnosed with stage III or IV colorectal cancer described serious disruption and distress: [Oncology Nursing Forum study](https://ons.org/pubs/article/227986/preview)
- Review finding that cancer negatively affects family caregivers: [Systematic review, International Journal of Environmental Research and Public Health, 2023](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10138338/)

### Decision 3: Your project description

Each sentence connects back to late diagnosis, in the required order.

**Draft (rewrite in your own words, and check the numbers against the sources):**

1. **The problem:** Late Diagnosis refers to cancer that is first detected at either stage III or stage IV which appears to be extremely common; roughly one in five cancers in both the United States and in England are said to be diagnosed at these later stages, specifically IV.
2. **The gap: Following a late diagnosis, the caregivers, close family, and friends often feel severely overwhelmed by the burdening news and have not received a simple explanation on what the stage truly is as well as the treatments to help.
3. **What this blog will do:** Cancer care explains the diagnosis in clear language that is both easy to understand provides both guidance on how to help support a loved one who is going through a challenging time, while providing care for yourself as well. 
4. **Who it is for:** Cancer care is mainly written and curated for caregivers as well as family members, but is openly available for both students and the public who are curious and want to understand why early cancer detection is so important.
5. **What makes it hopeful:** A late diagnosis does not mean an immediate loss of hope due to new treatments which allow stage III cancer to be treated with cure with an aim. These treatments keep advancing and support families step by step with confidence.
6. **Hopeful, continued:** By publicly reaching out and sharing the signs as well as screening information, the blog provides assistance and hopes to help readers detect cancer at a much earlier stage in their loved ones and maybe even themselves.
> **Check before publishing:** The "one in five" figure comes from the GRAIL page above, which describes stage IV diagnoses in the US and England. Confirm it with a neutral source such as the American Cancer Society or the National Cancer Institute and cite that source instead if you can. Do not publish a number you have not checked.

---

## Part 2: Set up the files

Your repository (`username.github.io`) should end up with this structure:

```
username.github.io/
├── README.md
├── _config.yml
├── index.md
└── assets/
    ├── css/
    │   └── style.scss
    └── images/
        ├── hero.svg
        └── ribbon.svg
```

**To create a file in the browser:** in your repo click **Add file → Create new file**. Typing a `/` in the file name creates a folder, so typing `assets/css/style.scss` makes both folders and the file. Then click **Commit changes**.

**To add the two images:** click **Add file → Upload files**, drag in `hero.svg` and `ribbon.svg`, then move them into `assets/images/` (or create `assets/images/hero.svg` first and upload into that folder). Your mentor can send you both image files.

---

## Part 3: Copy and paste these files

### File 1: `_config.yml`

This sets the site name, the soothing theme, and the tagline.

```yaml
title: Cancer Care
description: Understanding late-stage cancer diagnosis and supporting the people who walk through it
theme: jekyll-theme-cayman
show_downloads: false
lang: en
```

### File 2: `assets/css/style.scss`

This changes the theme's bright green to a calm teal and lavender palette and makes the text easier to read. **Keep the two lines of dashes at the very top.** The file will not work without them.

```scss
---
---
@import "{{ site.theme }}";

body {
  background-color: #fbf9f5;
  color: #2f3e46;
  font-family: "Georgia", "Times New Roman", serif;
}

/* Soft header */
.page-header {
  background-color: #a8d5d1;
  background-image: linear-gradient(120deg, #a8d5d1, #c9cdee);
}
.project-name,
.project-tagline {
  color: #1f3b4d;
  text-shadow: none;
}

/* Headings and links */
.main-content h1,
.main-content h2,
.main-content h3,
.main-content h4 {
  color: #3d6f73;
  font-family: "Helvetica Neue", Arial, sans-serif;
}
.main-content a {
  color: #5a6fb8;
}
.main-content a:hover {
  color: #3d6f73;
}

/* Comfortable reading */
.main-content {
  line-height: 1.8;
  font-size: 1.05rem;
}
.main-content img {
  border-radius: 12px;
  box-shadow: 0 4px 14px rgba(61, 111, 115, 0.15);
}

/* Soft "callout" box for definitions and notes */
.main-content blockquote {
  background: #eef6f5;
  border-left: 5px solid #7fb3ae;
  border-radius: 6px;
  color: #2f3e46;
  padding: 0.8rem 1.2rem;
}

/* Gentle table style */
.main-content table th {
  background: #dcebe9;
  color: #2f3e46;
}
```

### File 3: `index.md` (the first page)

Replace every part in **[brackets]** with your own words and details.

```markdown
---
layout: default
title: Cancer Care
---

![Calm sunrise over soft hills](assets/images/hero.svg)

# Welcome to Cancer Care

[My name is Shilpa Vaddadi and I started this blog to help family and caregivers be more aware of late diagnosis in cancer and provide them with simple explanations of what the diagnosis is. In addition, a main goal is to learn how to provide support for their loved ones during this time.]

## Why this blog exists

[Late diagnosis refers to the point in time where a patient's hesitation in seeking help leads to the first detection of cancer to be in advanced stages including both stage III and stage IV. This is specifically when the diagnosis begans to worsen and this causes there to be limitations to the treatments patients can receive. What individuals do not fully understand is that cancer is a term referring to more than 200 different diseases and different types of cancer can respond to specific treatments in a series of ways. My blog’s general purpose is to inform a large audience of the realities of the late cancer diagnosis, involving both their treatments, how it impacts their lives, and the community they were able to surround themselves with in order to seek comfort during a tough time. In addition, it provides aide for families on how to provide support for their loved ones going through difficult treatments. The general audience is for both patients and families to see that being diagnosed with cancer does not indicate a complete loss of hope and that building the right community can be extremely helpful to bettering the lives of many patients as well as their loved ones. Patients begin to feel hopeful during such a challenging time in their lives when they are surrounded by a community of kind, loving, and caring individuals who are willing to put in the effort to help them feel both mental peace and physical ease.]

## What is "late diagnosis"?

> **Late diagnosis** means that a patient's cancer was detected at an advanced stage such as stage III or stage IV. 
https://www.cancer.org/cancer/understanding-cancer/what-is-cancer/advanced-and-metastatic-cancer.html
Stage III usually means the cancer is larger or has spread to nearby lymph nodes. Stage IV means it has spread to distant parts of the body. [https://www.cancer.org/cancer/understanding-cancer/what-is-cancer/advanced-and-metastatic-cancer.html]

## Who this blog is for

This blog was written for family members as well as caregivers of individuals who were diagnosed with cancer at a late stage. It is also open to the general public as well as students who are curious in understanding why the early detection of cancer is crucial.

![Awareness ribbon](assets/images/ribbon.svg){: width="120"}

## What you will find here

| Topic | What it covers |
|---|---|
| **Understanding stages** | What stage I, II, III, and IV mean in plain language |
| **Why cancer is found late** | Common reasons, from symptoms that are easy to miss to gaps in access to care |
| **Supporting someone you love** | What to say, what to avoid, and practical ways to help |
| **Caring for the caregiver** | Looking after your own health and feelings |
| **Warning signs and screening** | What to watch for and when to ask a doctor |

## A message of hope

[Even though receiving a late diagnosis can mean an immediate loss of hope for patients and their families, technology has advanced as years have passed and continues to improve to help individuals during their treatment. Many people continue to have extremely fulfilling lives following their battles with cancer and being informed about treatments and their goals can help families feel less alone during hard times.]

## Important note

> The purpose of this blog is strictly for educational purposes only and is not direct medical advice. It does not take the place of professionals and doctors. If you or your loved one has symptoms or questions regarding their health, please consult a professional.

## Sources

- [What Are Advanced and Metastatic Cancers? https://www.cancer.org/cancer/understanding-cancer/what-is-cancer/advanced-and-metastatic-cancer.html]
- [Factors associated with Late-Stage Diagnosis of Breast Cancer among Egyptian Women https://pubmed.ncbi.nlm.nih.gov/35912393/]
- [Taking Care of an Adolescent and Young Adult Cancer Survivor: A systematic Review of the Impact of Cancer of Family Caregivers https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10138338/]

*Last updated: [11/29/2026]*
```

> **Note on the ribbon image:** the `{: width="120"}` part shrinks the ribbon so it does not fill the page. If it does not work on your page, delete that part and the ribbon will simply appear larger.

---

## Part 4: Check that it worked

1. Go to your repo's **Settings → Pages** and confirm the source is **Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Wait 1-2 minutes after each commit.
3. Open `https://username.github.io` (use your real username).
4. Check the list below.

**Checklist before you call it done:**

- [ ] The site shows the title **Cancer Care** and a soft teal and lavender header
- [ ] The sunrise image appears at the top of the page
- [ ] The ribbon image appears under "Who this blog is for"
- [ ] Every bracketed **[placeholder]** has been replaced with your own words
- [ ] Your definition of late diagnosis has a source link
- [ ] Every number or fact has a source, and you checked the number yourself
- [ ] The "not medical advice" note is on the page
- [ ] You read the page out loud once to catch awkward sentences

**If something looks wrong:**

- *Page is plain with no colors:* check that `assets/css/style.scss` starts with the two `---` lines and that the file is in `assets/css/`.
- *Images do not show:* check the file names and folder (`assets/images/hero.svg`) match exactly, including lowercase letters.
- *Site not updating:* wait a couple of minutes, then refresh with Ctrl+Shift+R (Cmd+Shift+R on Mac).
- *Build error:* in the repo, click the **Actions** tab to see the error message and send it to your mentor.

---

## Optional: use real photos instead

Free, calm photos can be downloaded from [Unsplash](https://unsplash.com) or [Pexels](https://www.pexels.com). Try searching for "sunrise", "holding hands", "tea cup window", or "hands support". Choose images without recognizable faces, upload them to `assets/images/`, and update the file name in `index.md`. Always add a short description in the square brackets (the alt text) and credit the photographer in your Sources list.

---

## Sources used to write this guide

- Ismail H, Mokhtar S, El-Mansy H. Factors associated with late-stage diagnosis of breast cancer among Egyptian women. *Journal of Public Health Research.* https://pmc.ncbi.nlm.nih.gov/articles/PMC9335192
- GRAIL. Why Finding Cancers Before It's Too Late Matters More Than Ever. https://grail.com/stories/why-finding-cancers-before-its-too-late-matters-more-than-ever/
- Caregivers of patients with newly diagnosed advanced colorectal cancer. *Oncology Nursing Forum.* https://ons.org/pubs/article/227986/preview
- Impact of cancer on family caregivers, systematic review. *International Journal of Environmental Research and Public Health,* 2023. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10138338/
