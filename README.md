**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 하루에 다 끝내는 자연어 분석 서머리 노트 — 저녁반

AI 연구실 해설 · 쪽지시험 대비 · 비전공자용

**바로 보기:** https://adminmrobo.github.io/LLM_summary_note/ · 부록 실전 연습장 https://adminmrobo.github.io/LLM_summary_note/practice/

내일이 박사의 쪽지시험입니다. 오전에 머신러닝, 오후에 딥러닝을 마친 인턴 시아와 모아가 저녁에는 자연어 분석 범위를 여섯 교시 14단계로 정리합니다. 조수 하루가 수식을 대신 묻고, 초파리 연구원이 함정을 짚고, 주판봇이 숫자를 셉니다. 교시가 끝날 때마다 박사가 쪽지시험 네 문제를 내고, 종례에는 모의 면접을 봅니다. **단계마다 게임이나 시연이 하나씩** 있고, 맨 끝 부록에서 가상 쇼핑몰을 직접 운영합니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 구성 (index.html)

| 교시 | 단계 | 내용 | 게임·시연 |
|---|---|---|---|
| 1교시 사람 말을 읽는 컴퓨터 | 1~2 | NLP의 뜻·과제·세 시대, 여덟 걸음 파이프라인 | 과제 맞히기 8장면, 후기 한 줄의 여덟 걸음 여행(고전·현대·LLM) |
| 2교시 글 다듬고 자르기 | 3~4 | 전처리·불용어·어간/표제어, 토큰화·서브워드 | 다듬기 스위치로 감정 판정 지키기, 작은 BPE 사전 만들기 |
| 3교시 글자를 숫자로 | 5~7 | 단어 주머니·n-그램, TF-IDF, 임베딩·코사인 | 순서만 다른 두 후기, 낱말 무게 달기, 장난감 뜻의 지도 + 가까운 말 게임 |
| 4교시 글에 딱지 붙이기 | 8~9 | 감성 분류(TF-IDF + 로지스틱), 개체명·품사 | 모델 속이기(AI 판단 코너), 형광펜 개체 칠하기 + 개체 단위 F1 |
| 5교시 트랜스포머와 LLM | 10~11 | RNN→트랜스포머·셀프 어텐션, BERT·GPT·LLM 맞춰 쓰기 | "배"는 누구를 볼까, 작은 언어 모델(이어 쓰기·가린 말·적응 방법) |
| 6교시 찾고, 재고, 쓰기 | 12~14 | 유사도·검색·주제, 평가 지표, 현장 실수 | 문의 묶기와 검색, 판정 뒤집기 채점표, 실수 고치기 6장면 |
| 종례 | — | 면접 11문항 | 뒤집는 카드 + 확인 6문제 |

그 밖에 성적표(30문제), 치트시트(과제 → 시작 방법), 14단계 정리 표, 지식 색인, 온톨로지·서지 꾸러미가 있습니다.

## 부록 실전 연습장 (practice/index.html)

가상 쇼핑몰 "모아마켓"의 세 장면. 초록 상자는 환경, 파랑 상자는 내 결정입니다. 장면마다 미션 셋(최적 찾기 / 함정 관찰 / 환경을 바꿔도 결론 유지).

1. **가게 후기판** — 부정어 지키기·두 낱말 묶음·판정 문턱으로 불만 후기 F1 올리기
2. **고객센터** — TF-IDF와 뜻 사전, 문턱으로 같은 문의 묶기
3. **사내 챗봇(RAG)** — 검색 방법·건넬 문서 수 k·"모른다" 답하기로 정답률과 비용 맞추기

주소 끝에 `#shop`, `#desk`, `#bot`을 붙이면 그 장면이 바로 열립니다.

## 자료와 숫자

- 범위와 순서는 사용자가 제공한 NLP 노트 그림 18장(Ali Data Analytics 표기)을 바탕으로 했습니다. 예제 문장은 모두 한국어로 새로 만들었습니다.
- 6단계(TF-IDF 0.60·0.46)와 13단계(0.75)는 원 노트 숫자가 그대로 나오도록 같은 구조로 만들었고, scikit-learn 1.9.1로 원 노트 숫자를 재현해 검산했습니다.
- 화면의 숫자는 페이지 안에서 계산합니다(외부 라이브러리 없음). 원 노트와 다르게 쓴 곳은 페이지 바닥글에 적었습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 저녁반 해설 페이지 (단일 파일) |
| `practice/index.html` | 부록 실전 연습장 |
| `cover_one_day_nlp_pm.webp` | 표지 픽셀 그림 1920×1080 (Genspark, 480×270 원격자 4배, 무손실) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | 교시 머리 6장(1200×800) · 종례 면접 · 연습장 표지 (모두 픽셀 무손실) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 공유 미리보기 1200×630 · 썸네일 600×400 (원격자에서 잘라 정수배) |
| `docs/IMG_one_day_nlp_pm.md` | 이미지 제작 명세서 — 그림 목록·검토·Genspark 픽셀풍 프롬프트 (대화 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | 표지 첫 판 기록 |
| `cover_manifest.json` | 표지·온톨로지·언어 현황 (현황판 연결) |
| `KG_new_ids.json` | 시리즈 등록부에 더할 새 개념 ID |

## 등장인물

수험생은 인턴 시아와 모아입니다. 조수 하루(수식 과외), 초파리 연구원(함정 담당), 주판봇(검산 담당), 박사(출제자이자 선생님)가 돕습니다. 미공개 식구 X1~X3는 버튼을 눌러야 보입니다. 그림은 `adminmrobo/fruitfly-lab-expressions` 캐릭터 팩(96px)을 씁니다.

## 저자와 권리

글 · 안상선 ((주)M-Robo 대표) · https://adminmrobo.github.io/who_am_i/who_am_i.html

캐릭터 이름·설정·그림 © 안상선. 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | "배"는 누구를 볼까, 작은 언어 모델(이어 쓰기·가린 말·적응 방법) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | "배"는 누구를 볼까, 작은 언어 모델(이어 쓰기·가린 말·적응 방법) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | "배"는 누구를 볼까, 작은 언어 모델(이어 쓰기·가린 말·적응 방법) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

# A one-day natural language analysis summary note — evening session

AI Lab Explainer · quiz prep · for non-majors

**Open it:** https://adminmrobo.github.io/LLM_summary_note/index.en.html · Appendix practice lab https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is the Doctor's pop quiz. Interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, spend the evening summarizing the natural language analysis scope in six periods and 14 steps. Assistant Haru asks the formulas for them, the Fruit Fly Researcher points out the traps, and AbaBot does the counting. At the end of each period the Doctor gives four pop quiz questions, and at the close of the day there is a mock interview. **Each step has one game or demonstration**, and the appendix at the end lets you run a fictional online shop yourself.

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language version. Opening a translation address keeps you there.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Period | Step | Content | Game · demo |
|---|---|---|---|
| Period 1: Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; an eight-step pipeline | Task-guessing 8 scenes; an eight-step journey through one review line (classical · modern · LLM) |
| Period 2: Trimming and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization; tokenization and subwords | Keep sentiment judgments with the cleaning switch; build a small BPE vocabulary |
| Period 3: Turning text into numbers | 5~7 | Bag of words and n-grams, TF-IDF, embeddings and cosine similarity | Two reviews with the same words in different order, weighting words, a toy meaning map + near-word game |
| Period 4: Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic regression), named entities and parts of speech | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Period 5: Transformers and LLMs | 10~11 | RNN → Transformer and self-attention; BERT, GPT, and writing for an LLM | Which word does "bank" look at? A small language model (continuation, masked words, adaptation methods) |
| Period 6: Finding, retrieving, writing | 12~14 | Similarity, search, topics; evaluation metrics; field mistakes | Grouping and retrieving inquiries, a scoring sheet that flips verdicts, six scenes for fixing mistakes |
| Close of day | — | Interview: 11 questions | Flip cards + 6 check questions |

Also included: a report card (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology & bibliography package.

## Appendix practice lab (practice/index.html)

Three scenes from the fictional shop "Moa Market." Green boxes are the environment; blue boxes are your decisions. Each scene has a mission set (find the best / observe the trap / keep the conclusion when the environment changes).

1. **Shop reviews** — raise the negative-review F1 by preserving negation, two-word groups, and the judgment threshold
2. **Help desk** — group the same inquiries with TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — match accuracy and cost using the search method, the number of documents handed over k, and answering "I don't know"

Add `#shop`, `#desk`, or `#bot` to the end of the address to open that scene directly.

## Materials and numbers

- The scope and order follow the 18 NLP note slides you provided (labeled Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60 and 0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and were cross-checked by reproducing them with scikit-learn 1.9.1.
- Numbers on the screen are calculated on the page itself (no external library). Where this differs from the original note, it is stated in the page footer.

## Files

| Files | Content |
|---|---|
| `index.html` | Evening session explainer page (single file) |
| `practice/index.html` | Appendix practice lab |
| `cover_one_day_nlp_pm.webp` | Cover pixel art 1920×1080 (Genspark, 4× from 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Period header art, 6 at 1200×800 · close-of-day interview · practice lab cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer scale) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — list of images, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, and language status (linked to the status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the Fruit Fly Researcher (trap specialist), AbaBot (checker), and the Doctor (quiz writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Art uses the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. May not be used without permission.

---

<a id="zh"></a>

# A natural-language analysis summary note completed in one day — evening session

AI Lab Commentary · Quiz prep · For non-majors

**Direct link:** https://adminmrobo.github.io/LLM_summary_note/index.zh.html · Appendix practice room https://adminmrobo.github.io/LLM_summary_note/practice/

Tomorrow is Dr.'s pop quiz. In the evening, interns Sia and Moa, who finished machine learning in the morning and deep learning in the afternoon, summarize the natural-language analysis scope in six sessions and 14 steps. Assistant Haru explains the formulas, the fruit fly researcher points out the traps, and Abacus Bot counts the numbers. At the end of each session, Dr. gives four pop-quiz questions, and at closing there is a mock interview. **Each step has a game or demonstration**, and in the final appendix you run a virtual shop yourself.

## Language

This series is available in the Korean original and six translated editions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: when you first visit the Korean page, if your browser language is supported, it switches to that language edition. Opening a translated address keeps that version.
- Append `?lang=en`-style parameters to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (index.html)

| Session | Step | 内容 | Game / demonstration |
|---|---|---|---|
| Session 1 Computers that read human language | 1~2 | Meaning, tasks, and three eras of NLP; the eight-step pipeline | Eight task scenes, one-review eight-step journey (classical, modern, LLM) |
| Session 2 Cleaning and cutting text | 3~4 | Preprocessing, stopwords, stemming/lemmatization, tokenization, subwords | Keep sentiment judgment with the cleaning switch; build a small BPE vocabulary |
| Session 3 Turning letters into numbers | 5~7 | Bag of words, n-grams, TF-IDF, embeddings, cosine similarity | Two reviews in different word order, weighing words, a toy meaning map + nearby-word game |
| Session 4 Labeling text | 8~9 | Sentiment classification (TF-IDF + logistic), named entities, POS | Fooling the model (AI judgment corner), highlighter entity marking + entity-level F1 |
| Session 5 Transformers and LLMs | 10~11 | RNN to Transformer, self-attention, BERT·GPT·LLM writing for the model | Which one does "bae" attend to? A small language model (continuation, masked words, adaptation methods) |
| Session 6 Finding, reusing, writing | 12~14 | Similarity, search, topics, evaluation metrics, field mistakes | Grouping and searching inquiries, a scorecard for flipped judgments, six scenes of fixing mistakes |
| Closing | — | 11 interview questions | Flip cards + 6 check questions |

There is also a score sheet (30 questions), a cheat sheet (task → how to start), a 14-step summary table, a knowledge index, and an ontology and bibliography bundle.

## Appendix practice room (practice/index.html)

Three scenes from the virtual shop "Moa Market". Green boxes are settings, blue boxes are your decisions. Each scene has a mission set (find the optimum / observe a trap / keep the conclusion when the setting changes).

1. **Store review version** — raise negative-review F1 by keeping negation words, two-word groups, and a judgment threshold
2. **Call center** — group the same inquiries using TF-IDF and a meaning dictionary, plus a threshold
3. **Internal chatbot (RAG)** — balance accuracy and cost using search method, documents passed k, and "I don't know" answers

Append `#shop`, `#desk`, or `#bot` to the address to open that scene directly.

## Materials and numbers

- The scope and order are based on the 18 NLP note figures you provided (marked Ali Data Analytics). All example sentences were newly written in Korean.
- Step 6 (TF-IDF 0.60·0.46) and Step 13 (0.75) were built with the same structure so the original note's numbers come out, and verified by reproducing them with scikit-learn 1.9.1.
- The numbers on screen are computed on the page itself (no external libraries). Places where we differ from the original note are described in the footer.

## 文件

| 文件 | 内容 |
|---|---|
| `index.html` | Evening session commentary page (single file) |
| `practice/index.html` | Appendix practice room |
| `cover_one_day_nlp_pm.webp` | Cover pixel image 1920×1080 (Genspark, 4× of a 480×270 source, lossless) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Session header images 6 (1200×800) · closing interview · practice room cover (all pixel-lossless) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Share preview 1200×630 · thumbnail 600×400 (cropped from the source at integer multiples) |
| `docs/IMG_one_day_nlp_pm.md` | Image production spec — figure list, review, Genspark pixel-style prompts (conversations 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | First cover version log |
| `cover_manifest.json` | Cover, ontology, language status (linked to status board) |
| `KG_new_ids.json` | New concept IDs to add to the series register |

## Characters

The students are interns Sia and Moa. Assistant Haru (formula tutor), the fruit fly researcher (trap handler), Abacus Bot (checking numbers), and Dr. (question writer and teacher) help. Unreleased family members X1–X3 appear only when a button is pressed. Illustrations use the `adminmrobo/fruitfly-lab-expressions` character pack (96px).

## Author and rights

Written by Ahn Sangsun (CEO, M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="ja"></a>

# ひと晩で終わる自然言語分析サマリーノート ― 夕方クラス

AI研究室 解説・小テスト対策・非専門家向け

**すぐ見る:** https://adminmrobo.github.io/LLM_summary_note/index.ja.html · 付録 実践練習帳 https://adminmrobo.github.io/LLM_summary_note/practice/

明日は博士の小テストです。午前に機械学習、午後に深層学習を終えたインターンのシアとモアが、夕方に自然言語分析の範囲を6コマ14段階で整理します。助手のハルが数式を代わりに尋ね、ショウジョウバエ研究員が落とし穴を指摘し、アバボットが数字を数えます。コマが終わるたびに博士が小テストを4問出し、終礼では模擬面接があります。**各段階にゲームやデモが一つずつ**あり、最後の付録ではバーチャルなショッピングモールを直接運営します。

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## 構成 (index.html)

| コマ | Step | 内容 | ゲーム・デモ |
|---|---|---|---|
| 1コマ 人の言葉を読むコンピュータ | 1~2 | NLPの意味・課題・3つの時代、8つのステップのパイプライン | 課題当てクイズ8場面、口コミ1行の8ステップの旅(古典・現代・LLM) |
| 2コマ 文章を整えて切り分ける | 3~4 | 前処理・ストップワード・語幹/見出し語、トークン化・サブワード | 整えるスイッチで感情判定を守る、小さなBPE辞書を作る |
| 3コマ 文字を数字にする | 5~7 | 単語袋・n-gram、TF-IDF、埋め込み・コサイン類似度 | 語順だけが違う2つの口コミ、単語の重さを量る、おもちゃの意味マップ + 近い言葉ゲーム |
| 4コマ 文章にラベルを貼る | 8~9 | 感情分類(TF-IDF + ロジスティック)、固有表現・品詞 | モデルをだます(AI判定コーナー)、蛍光ペンで固有表現を塗る + 固有表現単位のF1 |
| 5コマ トランスフォーマーとLLM | 10~11 | RNN→トランスフォーマー・自己注意、BERT・GPT・LLMの使い方 | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| 6コマ 探す・測る・書く | 12~14 | 類似度・検索・トピック、評価指標、現場のミス | 問い合わせのグループ分けと検索、判定を覆す採点表、ミスを直す6場面 |
| 終礼 | — | 面接11問 | めくるカード + 確認6問 |

ほかに成績表(30問)、チートシート(課題 → 始め方)、14段階の整理表、知識索引、オントロジー・書誌パッケージがあります。

## 付録 実践練習帳 (practice/index.html)

バーチャルなショッピングモール「モアマーケット」の3場面。緑の箱は環境、青の箱は自分の決定です。場面ごとにミションセット(最適を探す / 落とし穴を観察 / 環境を変えても結論を維持)。

1. **店の口コミ版** — 否定語を守る・2語のまとまり・判定のしきい値で不満口コミのF1を上げる
2. **コールセンター** — TF-IDFと意味辞書、しきい値で同じ問い合わせをまとめる
3. **社内チャットボット(RAG)** — 検索方法・渡す文書数k・「わからない」と答えることで正解率と費用を合わせる

アドレスの末尾に `#shop`、`#desk`、`#bot` を付けると、その場面がすぐ開きます。

## 資料と数字

- 範囲と順序は、ユーザーが提供したNLPノートの図18枚(Ali Data Analytics表記)を基にしました。例文はすべて韓国語で新たに作りました。
- 6段階(TF-IDF 0.60・0.46)と13段階(0.75)は、元のノートの数字がそのまま出るように同じ構造で作り、scikit-learn 1.9.1で元のノートの数字を再現して検算しました。
- 画面の数字はページ内で計算します(外部ライブラリなし)。元のノートと異なる書き方をした箇所はページの末尾の注記に記しました。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 夕方クラスの解説ページ (単一ファイル) |
| `practice/index.html` | 付録 実践練習帳 |
| `cover_one_day_nlp_pm.webp` | 表紙のピクセル画 1920×1080 (Genspark、480×270の元画像を4倍、無損失) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | コマ見出し6枚(1200×800) · 終礼の面接 · 練習帳の表紙 (すべてピクセル無損失) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | 共有プレビュー1200×630 · サムネイル600×400 (元画像から切り出して整数倍) |
| `docs/IMG_one_day_nlp_pm.md` | 画像制作仕様書 — 図の一覧・レビュー・Gensparkのピクセル風プロンプト (会話1〜3) |
| `docs/COVER_one_day_nlp_pm.md` | 表紙の初版の記録 |
| `cover_manifest.json` | 表紙・オントロジー・言語の現状 (現状板とリンク) |
| `KG_new_ids.json` | シリーズ登録簿に追加する新しい概念ID |

## 登場人物

受験生はインターンのシアとモアです。助手のハル(数式の家庭教師)、ショウジョウバエ研究員(落とし穴担当)、アバボット(検算担当)、博士(出題者であり先生)が手助けします。未公開の仲間X1〜X3はボタンを押すと見えます。絵は `adminmrobo/fruitfly-lab-expressions` のキャラクターパック(96px)を使います。

## 著者と権利

文 · アン・サンソン (株式会社M-Robo 代表) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission.

---

<a id="uz"></a>

# Bir kunda hammasini tugatadigan tabiiy til tahlili xulosa daftari — kechki sinf

Sun'iy intellekt laboratoriyasi tushuntirishlari · test uchun tayyorgarlik · noutbuk bo'lmaganlar uchun

**Bevosita koʻrish:** https://adminmrobo.github.io/LLM_summary_note/index.uz.html · Ilova: amaliyot daftari https://adminmrobo.github.io/LLM_summary_note/practice/

Ertaga doktorning quizi. Ertalab mashinaviy oʻqitish, tushdan keyin chuqur oʻqitishni tugatgan stajyorlar Sia va Moa kechqurun tabiiy tilni 6 dars, 14 bosqichda jamlaydi. Yordamchi Haru formulalarni soʻraydi, Meva pashshasi tadqiqotchisi tuzoqlarni koʻrsatadi, AbaBot hisoblaydi. Har dars oxirida doktor 4 ta quiz savoli beradi, yakunda mock intervyu boʻladi. **Har bosqichda oʻyin yoki namoyish** bor, ilovada esa virtual doʻkonni oʻzingiz boshqarasiz.

## Til

Bu seriya asl koreys nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning tepasidagi 🌐 til tanlash ro'yxati yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa oʻsha tilga oʻtiladi. Tarjima manzili bilan kirilsa, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda bevosita ochiladi.
- Tarjima fayli `nom.til_kodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (index.html)

| Dars | Bosqich | Mazmun | Oʻyin · namoyish |
|---|---|---|---|
| 1-dars Matnni oʻqiydigan kompyuter | 1~2 | NLP maʼnosi, vazifalari, uch davri, sakkiz bosqichli quvur | Vazifalarni top: 8 sahna, bitta sharhning sakkiz qadamli sayohati (klassik · zamonaviy · LLM) |
| 2-dars Matnni tozalash va boʻlish | 3~4 | Preprocessing · stop soʻzlar · stemming/lemmatization, tokenizatsiya · subword | Tozalash tugmasi bilan his-tuygʻu hukmini saqlash, kichik BPE lugʻat yasash |
| 3-dars Harfni raqamga aylantirish | 5~7 | Soʻz xaltasi · n-gram, TF-IDF, embedding · kosinus | Tartibi boshqa ikki sharh, soʻz ogʻirligini oʻlchash, oʻyinchoq maʼno xaritasi + yaqin soʻzlar oʻyini |
| 4-dars Matnga yorliq yopishtirish | 8~9 | His-tuygʻu tasnifi (TF-IDF + logistik), nomlangan obyekt · soʻz turkumi | Modelni aldash (AI hukm burchagi), markerda obyektlarni boʻyash + obyekt boʻyicha F1 |
| 5-dars Transformer va LLM | 10~11 | RNN→Transformer · self-attention, BERT·GPT·LLMni toʻgʻri yozish | "Bank" kimga qaraydi, kichik til modeli (davomini yozish · yashirilgan soʻz · moslashtirish usullari) |
| 6-dars Topish, baholash, yozish | 12~14 | Oʻxshashlik · qidiruv · mavzu, baholash koʻrsatkichlari, amaliy xatolar | Murojaatlarni guruhlash va qidirish, hukmni teskari aylantirish baholash jadvali, xatolarni tuzatish 6 sahna |
| Yakun | — | Intervyu 11 savol | Aylanuvchi kartochkalar + 6 ta tekshiruv savoli |

Bundan tashqari: baho varaqasi (30 savol), shpargalka (vazifa → boshlash usuli), 14 bosqich jadvali, bilimlar indeksi, ontologiya va bibliografiya toʻplami bor.

## Ilova: amaliyot daftari (practice/index.html)

Virtual doʻkon "Moa Market"ning uch sahnasi. Yashil quti — muhit, koʻk quti — sizning qarorингиз. Har sahnada vazifalar toʻplami bor: eng yaxshisini top / tuzoqni kuzat / muhit oʻzgarsa ham xulosa saqlansinmi.

1. **Doʻkon sharhlari** — inkor soʻzni saqlash, ikki soʻzli guruhlar, hukm chegarasi bilan norozilik sharhlari F1 ni oshirish
2. **Mijozlar markazi** — TF-IDF va maʼno lugʻati, chegara bilan bir xil savollarni guruhlash
3. **Ichki chatbot (RAG)** — qidiruv usuli, uzatiladigan hujjatlar soni k, "bilmayman" javobi bilan toʻgʻri javob va xarajatni moslashtirish

Manzil oxiriga `#shop`, `#desk`, `#bot` qoʻshsangiz, oʻsha sahna darhol ochiladi.

## Materiallar va raqamlar

- Mavzu va tartib foydalanuvchi bergan NLP daftari rasmlari (18 ta, Ali Data Analytics belgilari) asosida. Misol matnlarning hammasi yangidan koreyscha yozilgan.
- 6-bosqich (TF-IDF 0.60·0.46) va 13-bosqich (0.75) asl daftar raqamlari chiqishi uchun shunday tuzilgan va scikit-learn 1.9.1 bilan qayta tekshirilgan.
- Ekrandagi raqamlar sahifaning oʻzida hisoblanadi (tashqi kutubxona yoʻq). Asl daftardan farqli joylar sahifa pastida izohlangan.

## Fayllar

| Fayllar | Mazmun |
|---|---|
| `index.html` | Kechki sinf tushuntirish sahifasi (yagona fayl) |
| `practice/index.html` | Ilova: amaliyot daftari |
| `cover_one_day_nlp_pm.webp` | Muqova piksel rasmi 1920×1080 (Genspark, 480×270 asl oʻlcham 4 marta, yoʻqotishsiz) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Dars sarlavha 6 rasmi (1200×800) · yakun intervyu · daftar muqovasi (hammasi piksel yoʻqotishsiz) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Ulashish oldindan koʻrish 1200×630 · kichik rasm 600×400 (asl oʻlchamdan kesilib butun karrali) |
| `docs/IMG_one_day_nlp_pm.md` | Rasm ishlab chiqarish texnik topshirigʻi — rasm roʻyxati, tekshiruv va Genspark piksel uslubidagi prompt (1–3 suhbat) |
| `docs/COVER_one_day_nlp_pm.md` | Muqova birinchi versiya yozuvi |
| `cover_manifest.json` | Muqova, ontologiya va til holati (holat panelini bogʻlash) |
| `KG_new_ids.json` | Seriya roʻyxatiga qoʻshiladigan yangi tushuncha ID lari |

## Personajlar

Imtihon topshiruvchilari stajyorlar Sia va Moa. Yordamchi Haru (formula darsi), Meva pashshasi tadqiqotchisi (tuzoqlar), AbaBot (tekshiruv hisobi) va doktor (savol muallifi va ustoz) yordam beradi. Oshkor qilinmagan X1–X3 tugmani bosganda koʻrinadi. Rasmlar `adminmrobo/fruitfly-lab-expressions` personaj toʻplamidan (96px) olingan.

## Muallif va huquqlar

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Qahramon nomlari, sozlamalari va rasmlar © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas.

---

<a id="ru"></a>

# Итоговый конспект по анализу естественного языка за один вечер — вечерний курс

Пояснения AI-лаборатории · подготовка к контрольной · для непрофессионалов

**Смотреть сразу:** https://adminmrobo.github.io/LLM_summary_note/index.ru.html · приложение — практикум https://adminmrobo.github.io/LLM_summary_note/practice/

Завтра у Доктора контрольная. Стажёры Сия и Моа, которые утром прошли машинное обучение, а днём глубокое, вечером готовят обработку естественного языка: шесть уроков, 14 шагов. Ассистент Хару объясняет формулы, Исследователь-дрозофила ловит ловушки, АбаБот считает цифры. В конце каждого урока Доктор задаёт четыре вопроса контрольной, а на последнем уроке — пробное собеседование. **На каждом шаге есть игра или демонстрация**, а в приложении в конце вы сами управляете воображаемым магазином.

## Язык

Эта серия есть в оригинале на корейском и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на вашем языке. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), и страница откроется сразу на этом языке.
- Файл перевода называется `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (index.html)

| Урок | Шаг | Содержание | Игры·демонстрации |
|---|---|---|---|
| Урок 1. Компьютер, который читает человеческую речь | 1~2 | Значение NLP, задачи, три эпохи, конвейер из восьми шагов | Угадай задачу в 8 сценах, путешествие одного отзыва по восьми шагам (классика·современность·LLM) |
| Урок 2. Очистка и нарезка текста | 3~4 | Предобработка, стоп-слова, стемминг/лемматизация, токенизация и подслова | Переключатель очистки и сохранение оценки тональности, сборка маленького словаря BPE |
| Урок 3. Превращаем буквы в числа | 5~7 | Мешок слов и n-граммы, TF-IDF, эмбеддинги и косинусное сходство | Два отзыва с одними словами в разном порядке, взвешивание слов, карта игрушечных смыслов + игра на близкие слова |
| Урок 4. Наклеиваем ярлыки на текст | 8~9 | Классификация тональности (TF-IDF + логистическая регрессия), именованные сущности, части речи | Обмануть модель (раздел ИИ-судьи), закрашивание сущностей маркером + F1 по сущностям |
| Урок 5. Трансформер и LLM | 10~11 | От RNN к трансформеру и самовниманию, BERT·GPT·LLM — подберите подписи | Куда смотрит слово «ключ», маленькая языковая модель (дописывание·пропуски·методы адаптации) |
| Урок 6. Найти, проверить, написать | 12~14 | Сходство·поиск·темы, метрики оценки, ошибки на практике | Группировка и поиск обращений, таблица оценок с переворотом решения, шесть сцен исправления ошибок |
| Завершение дня | — | Собеседование из 11 вопросов | Перевёртываемые карточки + 6 проверочных вопросов |

Кроме того, есть табель (30 вопросов), шпаргалка (задача → с чего начать), сводная таблица из 14 шагов, указатель знаний и пакет онтологии и библиографии.

## Приложение: практикум (practice/index.html)

Три сцены воображаемого магазина «МоаМаркет». Зелёный блок — условия, синий — ваши решения. В каждой сцене три задания: поиск лучшего, наблюдение за ловушкой, сохранение вывода при смене условий.

1. **Версия для магазина с отзывами** — сохранить «не», объединить два слова, двигать порог, поднимая F1 по жалобам
2. **Служба поддержки** — TF-IDF и словарь смыслов, объединяем одинаковые обращения порогом
3. **Корпоративный чат-бот (RAG)** — способ поиска, число документов k и ответ «не знаю», балансируем точность и стоимость

Добавьте к адресу `#shop`, `#desk` или `#bot` — сцена откроется сразу.

## Материалы и цифры

- Объём и порядок опираются на 18 страниц конспекта NLP, которые вы предоставили (обозначения Ali Data Analytics). Все примеры написаны заново на корейском.
- Шаг 6 (TF-IDF 0.60·0.46) и шаг 13 (0.75) построены так, чтобы давать цифры исходного конспекта. Цифры перепроверены с scikit-learn 1.9.1.
- Цифры на странице считаются прямо в браузере (внешних библиотек нет). Где мы отступили от конспекта, это указано внизу страницы.

## Файлы

| Файлы | Содержание |
|---|---|
| `index.html` | Страница пояснений для вечерней смены (один файл) |
| `practice/index.html` | Приложение: практикум |
| `cover_one_day_nlp_pm.webp` | Обложка, пиксельный рисунок 1920×1080 (Genspark, ×4 с 480×270, без потерь) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Шапки уроков 1200×800 (6 шт.), итоговое собеседование, обложка практикума (все без потерь пикселей) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Превью для соцсетей 1200×630 · миниатюра 600×400 (вырезано из исходника по целым кратным) |
| `docs/IMG_one_day_nlp_pm.md` | Техническое задание на изображения — список рисунков, проверка, пиксельный промпт для Genspark (диалоги 1–3) |
| `docs/COVER_one_day_nlp_pm.md` | Журнал первой версии обложки |
| `cover_manifest.json` | Обложка, онтология и статус языков (связано со статусной доской) |
| `KG_new_ids.json` | Новые идентификаторы понятий для реестра серии |

## Персонажи

Экзаменуемые — стажёры Сия и Моа. Помогают ассистент Хару (объяснение формул), Исследователь-дрозофила (ловушки), АбаБот (проверка расчётов) и Доктор (составитель вопросов и наставник). Скрытые члены семьи X1–X3 появляются по нажатию кнопки. Рисунки взяты из набора персонажей `adminmrobo/fruitfly-lab-expressions` (96 px).

## Автор и права

Текст · Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Имена, настройки и рисунки персонажей © Ahn Sangsun. Без разрешения использование запрещено.

---

<a id="vi"></a>

# Ghi chú tóm tắt phân tích ngôn ngữ tự nhiên học trong một ngày — lớp buổi tối

Giải thích Phòng thí nghiệm AI · Ôn thi nhanh · Dành cho người không chuyên

**Xem ngay:** https://adminmrobo.github.io/LLM_summary_note/index.vi.html · Phụ lục sân tập thực hành https://adminmrobo.github.io/LLM_summary_note/practice/

Ngày mai là bài kiểm tra nhanh của Tiến sĩ. Sáng học học máy, chiều học học sâu, tối thực tập sinh Sia và Moa tổng hợp phạm vi phân tích ngôn ngữ tự nhiên gồm 14 bước trong sáu tiết. Trợ lý Haru hỏi công thức thay, Nhà nghiên cứu Ruồi giấm chỉ ra cạm bẫy, AbaBot đếm số liệu. Mỗi tiết kết thúc, Tiến sĩ ra bốn câu kiểm tra nhanh, và cuối buổi có phỏng vấn thử. **Mỗi bước có một trò chơi hoặc phần trình diễn**, và phụ lục cuối cho phép bạn trực tiếp điều hành một cửa hàng online giả lập.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu đã vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/LLM_summary_note/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc (index.html)

| Tiết | Bước | Nội dung | Trò chơi·Trình diễn |
|---|---|---|---|
| Tiết 1 Máy tính đọc ngôn ngữ người | 1~2 | Ý nghĩa, nhiệm vụ và ba thời kỳ của NLP, quy trình tám bước | Đoán nhiệm vụ 8 cảnh, hành trình tám bước qua một dòng đánh giá (cổ điển·hiện đại·LLM) |
| Tiết 2 Làm sạch và cắt văn bản | 3~4 | Tiền xử lý·từ dừng·gốc từ/lemma, tách token·subword | Giữ nguyên phán đoán cảm xúc bằng công tắc làm sạch, tự làm từ điển BPE nhỏ |
| Tiết 3 Biến chữ thành số | 5~7 | Túi từ·n-gram, TF-IDF, embedding·cosine | Hai đánh giá khác thứ tự, cân trọng số từ, bản đồ nghĩa đồ chơi + trò chơi từ gần nghĩa |
| Tiết 4 Gắn nhãn cho văn bản | 8~9 | Phân loại cảm xúc (TF-IDF + logistic), thực thể tên·từ loại | Đánh lừa mô hình (góc phán đoán AI), tô bút dạ quang thực thể + F1 theo thực thể |
| Tiết 5 Transformer và LLM | 10~11 | Từ RNN đến transformer·self-attention, BERT·GPT·LLM, viết cho LLM | "Bank" nhìn vào ai, mô hình ngôn ngữ nhỏ (viết tiếp·từ bị che·cách thích ứng) |
| Tiết 6 Tìm, tái sử dụng và viết | 12~14 | Độ tương tự·tìm kiếm·chủ đề, chỉ số đánh giá, sai lầm thực tế | Nhóm câu hỏi và tìm kiếm, bảng chấm điểm đảo phán đoán, sửa sai sáu tình huống |
| Tổng kết | — | 11 câu phỏng vấn | Thẻ lật + 6 câu kiểm tra |

Ngoài ra còn có bảng điểm (30 câu), tờ mẹo (từ bài tập → cách bắt đầu), bảng tổng kết 14 bước, chỉ mục tri thức, và gói bản thể học·thư mục.

## Phụ lục sân tập thực hành (practice/index.html)

Ba cảnh của cửa hàng ảo "Moa Market". Hộp xanh lá là môi trường, hộp xanh dương là quyết định của bạn. Mỗi cảnh có bộ nhiệm vụ (tìm tối ưu / quan sát bẫy / giữ kết luận khi đổi môi trường).

1. **Bản đánh giá cửa hàng** — Giữ từ phủ định, gộp hai từ, tăng F1 đánh giá tiêu cực bằng ngưỡng phán đoán
2. **Trung tâm chăm sóc khách hàng** — Gộp các câu hỏi giống nhau bằng TF-IDF và từ điển nghĩa, cùng ngưỡng
3. **Chatbot nội bộ (RAG)** — Cân đối tỷ lệ đúng và chi phí bằng phương pháp tìm kiếm, số tài liệu đưa vào k và trả lời "không biết"

Thêm `#shop`, `#desk`, `#bot` vào cuối địa chỉ để mở thẳng cảnh đó.

## Tài liệu và số liệu

- Phạm vi và thứ tự dựa trên 18 hình trong ghi chú NLP do người dùng cung cấp (ký hiệu Ali Data Analytics). Các ví dụ câu đều được tạo mới bằng tiếng Hàn.
- Bước 6 (TF-IDF 0.60·0.46) và bước 13 (0.75) được xây dựng với cấu trúc để ra đúng các số trong ghi chú gốc, đã kiểm tra lại và tái tạo số của ghi chú gốc bằng scikit-learn 1.9.1.
- Các số trên màn hình được tính ngay trên trang (không dùng thư viện ngoài). Những chỗ diễn đạt khác ghi chú gốc được ghi ở chân trang.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang giải thích cho lớp buổi tối (tệp đơn) |
| `practice/index.html` | Phụ lục sân tập thực hành |
| `cover_one_day_nlp_pm.webp` | Hình bìa pixel 1920×1080 (Genspark, phóng to 4 lần từ 480×270, không mất chất lượng) |
| `sc_period1~6.webp` · `sc_final_interview.webp` · `practice/cover_practice.webp` | Sáu ảnh đầu tiết 1200×800 · Phỏng vấn cuối buổi · Bìa sân tập (đều pixel không mất chất lượng) |
| `og_one_day_nlp_pm.jpg` · `thumb_one_day_nlp_pm.webp` | Xem trước chia sẻ 1200×630 · Ảnh nhỏ 600×400 (cắt từ ảnh gốc theo bội số nguyên) |
| `docs/IMG_one_day_nlp_pm.md` | Đặc tả sản xuất hình ảnh — danh sách hình, kiểm tra, lời nhắc pixel kiểu Genspark (hội thoại 1~3) |
| `docs/COVER_one_day_nlp_pm.md` | Ghi chép bản bìa đầu tiên |
| `cover_manifest.json` | Bìa·bản thể học·tình trạng ngôn ngữ (liên kết bảng trạng thái) |
| `KG_new_ids.json` | Mã khái niệm mới để thêm vào sổ đăng ký loạt bài |

## Nhân vật

Thí sinh là thực tập sinh Sia và Moa. Trợ lý Haru (gia sư công thức), Nhà nghiên cứu Ruồi giấm (phụ trách cạm bẫy), AbaBot (phụ trách kiểm tra số liệu) và Tiến sĩ (người ra đề kiêm thầy giáo) hỗ trợ. Các thành viên bí mật X1~X3 chỉ hiện ra khi bấm nút. Hình ảnh sử dụng bộ nhân vật `adminmrobo/fruitfly-lab-expressions` (96px).

## Tác giả và bản quyền

Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html

Tên nhân vật, thiết lập và hình ảnh © Ahn Sangsun. Không được sử dụng khi chưa có sự cho phép.
