# RecruitVerify

**A job-scam verification site.** RecruitVerify checks job messages and emails for common scam warning signs. It gives a rule-based concern score, explains each warning sign it finds, and suggests what to do next.

> RecruitVerify is a guide, not proof. A "Low Concern" result does not prove an offer is genuine. Always verify the employer independently before you share personal information or make any payment.

---

## Features

| # | Feature | Video | Thumbnail |
|---|---------|-------|-----------|
| 01 | Purpose of RecruitVerify | [Watch](media/videos/01-purpose-of-recruitverify.mp4) | [View](media/thumbnails/01-purpose-of-recruitverify.jpg) |
| 02 | Site navigation | [Watch](media/videos/02-site-navigation.mp4) | [View](media/thumbnails/02-site-navigation.jpg) |
| 03 | Checking a message | [Watch](media/videos/03-checking-a-message.mp4) | [View](media/thumbnails/03-checking-a-message.jpg) |
| 04 | Chat bot | [Watch](media/videos/04-chat-bot.mp4) | [View](media/thumbnails/04-chat-bot.jpg) |
| 05 | Multi-language support | [Watch](media/videos/05-multi-language.mp4) | [View](media/thumbnails/05-multi-language.jpg) |
| 06 | Games: Scam Swipe | [Watch](media/videos/06-games-scam-swipe.mp4) | [View](media/thumbnails/06-games-scam-swipe.jpg) |
| 07 | Games: Scam Chat | [Watch](media/videos/07-games-scam-chat.mp4) | [View](media/thumbnails/07-games-scam-chat.jpg) |
| 08 | Helplines and Learn | [Watch](media/videos/08-helplines-and-learn.mp4) | [View](media/thumbnails/08-helplines-and-learn.jpg) |
| 09 | History and reports | [Watch](media/videos/09-history-and-reports.mp4) | [View](media/thumbnails/09-history-and-reports.jpg) |
| 10 | Account security | [Watch](media/videos/10-account-security.mp4) | [View](media/thumbnails/10-account-security.jpg) |
| 11 | Background security checks | [Watch](media/videos/11-background-security-checks.mp4) | [View](media/thumbnails/11-background-security-checks.jpg) |
| 12 | Admin dashboard | [Watch](media/videos/12-admin-dashboard.mp4) | [View](media/thumbnails/12-admin-dashboard.jpg) |

Re-edited versions of videos 01, 02 and 11 are in [`media/videos/re-edited/`](media/videos/re-edited/).

### Highlights

- **Message checking:** paste text, or read it from a screenshot. Text is extracted in the browser, and the image is never uploaded.
- **Concern score (0–100):** a rule-based score with a confidence level and a highlighted explanation of each warning sign.
- **Optional AI second opinion:** it never changes the score. Some personal details are removed before the text is sent.
- **Guest pass:** 24-hour access with no password. Checks are deleted when the pass ends or at sign-out.
- **Languages:** English, Burmese, Tamil and Chinese.

---

## Repository structure

```
RecruitVerify/
├── README.md
├── docs/
│   ├── checkpoints/
│   │   └── checkpoint-1…4-cover-sheet.pdf  # Cover sheets for checkpoints 1–4
│   ├── demo/
│   │   └── demo-narration-script.md        # Narration script for the PoC demo video
│   ├── presentation/
│   │   └── D16_Deck_REDCIPHER.pptx         # Project presentation deck (stored with Git LFS)
│   └── project-management/
│       └── T-D03 Project schedule v19_5 - QUAH CHIN HENG.xlsx
└── media/
    ├── thumbnails/                          # Thumbnail for each feature video (01–12)
    └── videos/                              # Feature walkthrough videos (01–12)
        └── re-edited/                       # Re-edited versions of selected videos
```

## Working with this repository

The presentation deck is larger than GitHub's 100 MB file limit, so it is stored with [Git LFS](https://git-lfs.com/). To get the full file when you clone:

```bash
git lfs install
git clone https://github.com/ChinHeng/RecruitVerify.git
```

## Team

Team **REDCIPHER**
