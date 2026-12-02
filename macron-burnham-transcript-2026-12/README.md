# The "Japanese original" of a Macron–Burnham "leaked call"
### An open-source check of a transcript spread by Russian state media, 2 December 2026

**Author:** spoofygoofies · **Date:** 2 December 2026 · **Status:** v1.0

---

## 1. Key findings

- **The "original" Japanese text has at least seven errors a native speaker is unlikely to make.** Among them: a verb that means "to die out" where "to endure" is meant (the text later uses the right one), a word that does not exist, a sentence that reads "I intend to become a big war", and "Andy" written in a way Japanese does not write it. *Confidence: high that the errors are there; moderate that they point to a non-native writer.*
- **The text traces back to a Medium post by an anonymous account with no other posts.** The account is "Well-wisher81" and the post was published on 30 November 2026 at 22:03 UTC. The Japanese appears there only as two page images, next to a full English version. iStories identified this account on 2 Dec at 19:32 UTC. *Confidence: high.*
- **The typing in the page images is inconsistent in ways that are unusual for Japanese.** Digits switch between full-width and half-width, even inside one date. A Latin full stop also sits in the middle of a Japanese sentence. *Confidence: high that this is in the images; it is consistent with a text put together by someone not used to typing Japanese.*
- **The origin stories contradict each other.** The text is described as "a translation from Japanese" (M24), as a Facebook post "said to have been intercepted by Chinese intelligence" (African Insider), and as a transcript that "appeared in Japan" (a Russian Telegram channel). None of these explains why a call between the French and British leaders would exist in Japanese.
- **Nothing confirms it.** No audio or official transcript has been released. We found no Japanese outlet that carried the text, and no statement from Paris or London.
- **Our assessment: the transcript is very likely fabricated.**

## 2. Scope and questions

1. Does the Japanese "original" read like text written by a native speaker?
2. Where did the text first appear, and who published it?
3. How did it spread?
4. Is there anything that confirms the call took place as described?

Out of scope: who wrote the text, and whether Macron and Burnham spoke on 16 October 2026 about anything else. We did not try to identify the person behind the Medium account.

## 3. Sources and method

- **Language check.** Each sentence of the Japanese was read for grammar, vocabulary, notation and punctuation. Only errors that a native writer is unlikely to make are counted. Awkward but possible wording is not counted.
- **Provenance.** Medium blocks automated readers, so the post was read through the account's public RSS feed (`medium.com/feed/@wellwisher81`). The feed gives the publication time and the list of posts. The two page images were downloaded from Medium's image server and hashed (`data/hashes.csv`). The post itself was archived on the Wayback Machine.
- **Spread.** Media reports were read in English and Russian, and archived where the Wayback Machine could save them (`data/archive_links.csv`). TASS and M24 could not be saved.
- **Collection** was passive only: no accounts were contacted, and nothing was posted to the sites involved.
- An AI assistant (Claude) was used for searching, language checks, image annotation and drafting. The findings were checked before publication.

## 4. The Japanese text

![The seven errors, boxed](figures/01_errors_annotated.png)

*Page 2 of the "original", as circulated on Telegram on 2 December 2026, with the errors boxed in red. The green box marks the verb used correctly later in the text. Boxes and notes added.*

| # | In the text | Problem |
|---|---|---|
| 1 | 大事がと思う | が where だ is needed ("I think it is important") |
| 2 | 影響する音が出来なくなる | "can no longer make an influencing sound": no meaning |
| 3 | ようり | not a word; より ("more") with an extra う |
| 4 | 絶える | "to die out" instead of 耐える "to endure". Both are read *taeru*. The text later uses 耐えられる correctly (green box) |
| 5 | 踏み切るよいがある | garbled; probably 用意 ("readiness") with a dropped う |
| 6 | エンジ | "Andy"; Japanese writes the name アンディ |
| 7 | 大戦争になろうと思う | "I intend to become a big war"; should be なると思う ("I think it will become a big war") |

Error 4 is the kind made by someone who knows how a word sounds but picks the wrong character for it. The same text uses the right character a few lines later.

**Notation.** The full pages on Medium show two more things a Japanese writer using a standard input method rarely produces:

- **Mixed-width digits.** The date line reads 令和8年10月１６日: "8" and "10" are half-width, "１６" is full-width. Page 1 writes ２０２９年 in full-width digits, while page 2 writes 2029 年 in half-width digits with a space.

  ![Date line with mixed digits](figures/04_date_mixed_digits.png)

- **A Latin full stop** in the middle of a sentence: 用意があるし. 欧州が… Japanese uses 。 or 、 here.

  ![Latin full stop](figures/05_latin_full_stop.png)

Punctuation is also missing in places, for example エンジロシアに and ここは欧州だロシア人が.

The pages are reproduced in full: [page 1](figures/02_medium_page1.jpg), [page 2](figures/03_medium_page2.jpg).

## 5. Where the text came from

- **The Medium post.** Its title is "Transcript of Telephone Conversation Between President of France Emmanuel Macron and British PM Andy Burnham — October 16, 2026 — The Source Language: Japanese".
  - It was posted by "Well-wisher81" on 30 November 2026 at 22:03 UTC. The account's RSS feed lists no other post.
  - The post opens with "For content in English please read the text below", then shows the Japanese as two page images, then gives the English text.
  - It does not say who recorded, transcribed or translated the call, or how the author obtained it.
- **The Telegram copy** cited here is a 2 December post by the Russian channel "Поздняков 3.0". It is a crop of page 2 of the Medium post, captioned as part of a leaked transcript "that appeared in Japan". Medium is not a Japanese outlet.
- **Other versions:**
  - M24: posted on Medium as a translation from Japanese.
  - African Insider: circulating on Facebook, "said to have been intercepted by Chinese intelligence".
  - IOL: a Facebook post it could not verify.

## 6. Timeline (UTC)

| Time (UTC) | Event | Source |
|---|---|---|
| 16 Oct 2026 | Date the text gives for the call | the text itself |
| 30 Nov 22:03 | Medium post by Well-wisher81 | Medium RSS feed |
| 30 Nov onward | Text said to be online since 30 Nov, including German, French and Polish sites | TASS, citing Alexander Kots |
| 2 Dec, before 19:32 | Shared by users on X, then retold by Alexander Kots (Komsomolskaya Pravda) on Telegram | iStories |
| 2 Dec | Published by TASS and M24; Russian MFA spokeswoman Maria Zakharova calls it "outrageous chauvinism" | TASS, M24 |
| 2 Dec | Reported by IOL and African Insider | IOL, African Insider |
| 2 Dec 19:32 | iStories identifies the Medium account and notes it has no other posts | iStories (Telegram) |
| 2 Dec 21:39 | Segodnya v efire reports the transcript as fake | Segodnya v efire |

We did not find the German, French or Polish sites that TASS mentions, and did not check whether any of them predates the Medium post.

## 7. Assessment

| Evidence | Genuine intercept transcribed in Japanese | Fabricated text |
|---|---|---|
| Errors a native speaker is unlikely to make, including a wrong character for a correctly-sounding word | hard to explain | consistent |
| Mixed-width digits and a Latin full stop | hard to explain | consistent |
| First published by an anonymous Medium account with no other posts, with no source or method | possible | consistent |
| Contradicting origin stories (translation, Facebook, "Chinese intelligence", "appeared in Japan") | hard to explain | consistent |
| No audio, no official transcript, no Japanese outlet | possible | consistent |
| Spread through Russian state media and officials within hours | neutral | neutral |

**The transcript is very likely fabricated.** No single item proves it. Together, the language, the anonymous source and the lack of any confirmation point the same way. What would change this assessment: audio of the call, or a credible outlet or government confirming it took place.

## 8. Limits

- We did not establish who wrote the text or created the Medium account. We also did not check when the account was created.
- We did not find or check the German, French and Polish sites TASS mentions.
- Our search for Japanese coverage was in Japanese and English on open web search engines only.
- The language check rests on standard written Japanese. A non-native transcriber working from a genuine recording could also make errors. The assessment therefore uses the language findings together with the provenance and the lack of confirmation, not on their own.

## 9. Sources

Archive links are in `data/archive_links.csv`.

- Medium post: [archived copy](https://web.archive.org/web/20261202200351/https://medium.com/@wellwisher81/transcript-of-telephone-conversation-between-president-of-france-emmanuel-macron-and-british-pm-7388ac36f3f9)
- [TASS](https://tass.com/politics/2228545), 2 Dec 2026
- [M24](https://www.m24.ru/news/02122026/971437), 2 Dec 2026
- [IOL](https://iol.co.za/news/world/2026-12-02-facebook-post-claims-macron-and-burnham-agree-to-prolong-ukraine-war/), 2 Dec 2026
- [African Insider](https://www.africaninsider.com/world/war-until-2029-purported-transcript-of-an-allegedly-intercepted-conversation-between-macron-and-burnham-appears-online/), 2 Dec 2026
- [iStories on Telegram](https://t.me/istories_media/14523), 2 Dec 2026, 19:32 UTC
- [Segodnya v efire](https://www.newsefir.net/en/post/fake-macron-burnham-transcript-kaliningrad), 2 Dec 2026

The images of the transcript are reproduced for analysis. The text is not endorsed: it contains invented statements attributed to real people.

## Changelog

- v1.0, 2 Dec 2026: first version.
