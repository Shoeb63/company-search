# Company search page with CSV and deploy

**Created:** 12/29/2026 7:12:41  
**Updated:** 12/29/2026 9:36:30  
**Exported:** 12/29/2026 9:46:42  
**Link:** [https://claude.ai/chat/489dbbf6-9028-48e0-8519-f63026c4cb6f](https://claude.ai/chat/489dbbf6-9028-48e0-8519-f63026c4cb6f)  

## User:

> 12/29/2026 7:12:41

> File: companies.csv

> File: 

## Assistant:

> 12/29/2026 7:13:33

> Looking at the user's attachments and the pasted project text.
>
> - Looking at the user's attachments and the pasted project text.
> - **Done**

Main pehle aapki CSV dekh leta hoon, phir FileSure brief ke hisaab se company search page banata hoon.

> Checking how the search handles edge cases.
>
> - Read frontend design guidance
> - Inspect CSV structure
> - Check twins, suffixes, ID formats
> - Choosing a search design for matching names and CINs.
> - Building the single-file search page
> - Checking how the search handles edge cases.
> - Updating memory
> - Presenting file(s)...
> - **Done**

Company search ka `index.html` ready hai. Maine ise abhi browser mein test nahi kiya hai.

Ye typo, former name aur company number se search karta hai, aur state/status filter, no-match help aur CSV download deta hai. Aapki list mein 600 mein se 308 companies ka naam kisi aur se same hai, isliye har result mein state, status, date, capital aur number dikhta hai.

**Deploy (deadline 31 Dec, 11:59 pm)**

1. Public GitHub repo mein `index.html` aur `companies.csv` saath rakho.
2. Settings → Pages → `main` branch se publish karo.
3. Local test ke liye `python -m http.server` chalao. File par double-click karne se CSV load nahi hogi.

**Submit se pehle khud check karo**

- Phone aur laptop dono par, light aur dark mode mein kholo.
- Galat spelling, purana naam, aadha number, `asdfgh` aur bahut lamba text try karo.
- Jo galat ya ajeeb lage, mujhe isi chat mein batao. AI steering ke 35 points hain, aur video ke liye asli examples yahin se milenge.

**AI chat export:** ye chat bhi unedited `.md` mein `ai-chats/` folder mein jayegi. Public repo mein daalne se pehle padh lo ki koi personal baat to nahi dikh rahi. Video mein apne shabdon mein bolna, script mat padhna.

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:14:28

Bhai ye to sab claude ko dedenge or claude banake dedega normally hum kuch alag sa banate hai thoda esme unique dikhe

## Assistant:

> 12/29/2026 7:14:36

> Choosing a signature feature.
>
> - Choosing a signature feature.
> - **Done**

Sahi pakde. Basic search box lagbhag har applicant ka banega. Alag dikhne ke liye features aapke data se nikalne chahiye:

1. **Twin compare (mera top pick):** same naam wali companies ko side by side dikhao aur jo cheez alag hai (state, status, saal, capital) use highlight karo. 600 mein se 308 companies ka naam repeat hota hai, to ye asli problem hai.

2. **Company number decoder:** number ke andar state, saal aur company type chhupe hote hain, jaise `UP`, `2023`, `PTC`. Use tod kar samjhao, taaki CA ya lawyer ek nazar mein padh sake. Sample rows mein ye data se match karta dikha, baaki rows check karni hongi.

3. **"Ye result kyun aaya":** jaise "bluepeek ko Bluepeak samjha" ya "purane naam se mila". User ko search par bharosa hota hai.

4. **Guided narrowing:** bahut saare results aayein to page puche "Kaunsa state?" aur ek tap mein filter lag jaye.

Meri salah hai **1 aur 2** lo. Chaaron aadhe-adhoore banane se do achhe se banana behtar hai, aur live round mein samjhana bhi aasaan hoga.

Aap kaunse do loge? Ya apna koi idea ho to batao: socho ek lawyer galat company chun le, to use kya dikhna chahiye tha? Aisa apna soch kar diya hua direction aapki AI chat aur video dono mein alag dikhega.

## User:

> 12/29/2026 7:15:09

1,3,4 ?

## Assistant:

> 12/29/2026 7:15:29

> Implementing the reason-based scoring in the card.
>
> - Implementing the reason-based scoring in the card.
> - **Done**

Theek hai, teeno (twin compare, "ye result kyun aaya", guided narrowing) isi page mein add kar raha hoon.

> Ran command, presented file
>
> - Add compare, match reason and narrowing
> - Presenting file(s)...
> - **Done**

Teeno features `index.html` mein add ho gaye hain. Browser mein abhi test nahi kiya, to purani file replace karke ye check karo:

1. **Twin compare:** `Aarohan Foods` search karo aur "Compare them" dabao. Jo rows alag hain wo shaded dikhni chahiye. Phone par table side mein scroll honi chahiye.
2. **Ye result kyun aaya:** `bluepeek` likho. Card par dikhna chahiye ki ise "Bluepeak" padha gaya. `Everline Foods` se purane naam wala message check karo.
3. **Guided narrowing:** `private` ko chhod kar koi common word, jaise `steels`, likho. "Which state?" ke buttons aane chahiye, aur state chunne ke baad "Which status?".

**Video ke liye line (apne shabdon mein):** "308 companies ka naam kisi aur se same hai, isliye sirf dhundna kaafi nahi tha. Sahi wali pehchanna bhi zaroori tha."

Test mein jo toota ya ajeeb laga, uska screenshot yahin bhejo.

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:17:19

Bhai tu run ker check kr sdb sahi hai

## Assistant:

> 12/29/2026 7:18:44

Theek hai, page ko headless browser mein chala kar laptop aur phone dono size par check karta hoon.

> Fixing the layout so both phone companies show in the comparison table.
>
> - Run browser tests on desktop and phone
> - Judging the match message's wording.
> - Check phone layout
> - Check compare table on phone
> - Fixing the layout so both phone companies show in the comparison table.
> - **Done**

Phone par ek asli bug mila: compare table mein doosri company dikh hi nahi rahi. Ise aur kuch chhoti cheezein theek karke dobara test kar raha hoon.

> Preparing the testing summary and the example note.
>
> - Fix issues and rerun tests
> - Recheck compare table on phone
> - Adjusting the table's column widths so it fits the dialog.
> - Tighten table and retest
> - Confirm compare table fits
> - Preparing the testing summary and the example note.
> - Presenting file(s)...
> - **Done**

Run karke check kar liya, aur jo dikkatein mili wo theek kar di. Nayi `index.html` hi use karna.

**Chal raha hai:** galat spelling, purana naam, poora, aadha ya 1 galat akshar wala number, bahut lamba text, state/status chips, filters, compare aur results download. Laptop aur phone size par koi JavaScript error ya page ka side scroll nahi aaya.

**Theek kiya:**

- Phone par compare table mein **doosri company dikh hi nahi rahi thi**. Ab do companies saath dikhti hain.
- `blue peak foods` par "check the spelling" likha aata tha, jabki sirf space ka farak tha.
- `ltd` likhne par "No match" aata tha bina wajah bataye. Ab wajah likhi aati hai.
- Compare mein date ka format cards se alag tha.
- Phone par results upar laane ke liye download buttons list ke neeche kar diye.

**Ye aap check karo:** asli phone (khaas kar iPhone), "Copy number" button, aur GitHub Pages wala live link. Ye maine test nahi kiye.

**Video ke liye:** "AI ne kya galat kiya" mein compare table wala bug sachha example hai. Bas ye saaf bolna ki wo testing mein pakda gaya, jo aapke kehne par chalayi gayi thi.

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:20:52

![Screenshot_2026-12-29-07-20-40-34_ae33c6f1cf6771e633bcb779de95c7e0.jpg](https://claude.ai/api/e3367f14-56f5-4029-aae6-909a3c7f6202/files/f0dc56ff-66a0-47ef-bcb3-4b937a46949d/preview)

## Assistant:

> 12/29/2026 7:21:26

> Tracing how a failed file load clears its error message.
>
> - Tracing how a failed file load clears its error message.
> - **Done**

Ye asli bug hai. Is preview mein `index.html` ke saath `companies.csv` nahi hai, isliye data load hi nahi hua, aur type karte hi error ki jagah galat "No companies match" aa gaya. Ise theek kar raha hoon.

> Ran command, presented file
>
> - Fix load-failure handling and test both cases
> - Presenting file(s)...
> - **Done**

Theek ho gaya. Ab data load na ho to search band rehta hai, saaf error dikhta hai, aur CSV khud chunne ka option aata hai.

**Phone par aise test karo:**

1. Nayi `index.html` kholo.
2. "Choose File" se `companies.csv` select karo.
3. `Aarohan Foods` likho. 4 companies aani chahiye.

Agar preview mein file chunne ka option na chale, to seedha GitHub Pages link par test karo. Wahan `companies.csv` saath hogi, to apne aap load ho jayegi. Repo mein dono files ek hi folder mein rakhna.

Ye bug mere test se chhoot gaya tha, kyunki maine sirf CSV ke saath test kiya tha. **Aapne phone par pakda**, to video ke liye ye sabse achha example hai: kya dikha, kyun hua, aur kaise theek karwaya.

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:21:57

No buttons working not even text box

## Assistant:

> 12/29/2026 7:22:10

> Deciding which language to reply in.
>
> - Deciding which language to reply in.
> - **Done**

You're right. The page couldn't load the CSV in the preview, so my last change disabled everything. I'll make a `preview.html` with the data built in, so you can test it on your phone.

> Ran command, presented file
>
> - Build and test a self-contained preview
> - Presenting file(s)...
> - **Done**

Open `preview.html` on your phone. The company data is inside the file, so search and buttons should work. I tested it in a headless browser at phone size: 600 companies loaded, and search, compare and "Show 20 more" worked.

**Which file to use:**

- `preview.html` is only for testing on your phone. Don't upload it to GitHub.
- `index.html` goes in your repo with `companies.csv` in the same folder. It is your real submission.

The app's preview may still block "Copy number" and the downloads, so check those on your GitHub Pages link.

> File: [/mnt/user-data/outputs/preview.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Fpreview.html)

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:23:53

Good but can we customize the colour of website it's look ai generated Fully add some good black and white or what colour you think look like real website will be better use that

## Assistant:

> 12/29/2026 7:24:13

> Setting the layout with a list and dividers.
>
> - Setting the layout with a list and dividers.
> - **Done**

I'll restyle it in black and white, with colour only for company status, so it reads more like a real records site.

> Ran command, viewed file, presented file
>
> - Apply black and white theme and check
> - Check laptop look
> - Presenting file(s)...
> - **Done**

Done. Both `preview.html` and `index.html` now have a black and white design:

- Black text and borders on a white background
- Flat list with thin dividers instead of rounded cards
- A cleaner font (IBM Plex Sans)
- Colour only on company status, so Active and Strike Off are easy to tell apart

If your phone is in dark mode, you will see white on black.

I checked it at laptop and phone size and saw no errors or sideways scroll. Open `preview.html` and tell me what still looks AI-made.

> File: [/mnt/user-data/outputs/preview.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Fpreview.html)

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:24:59

No white background and black text do that and add a screen colour change button black or white

## Assistant:

> 12/29/2026 7:25:08

> Setting up a light default theme with a toggle.
>
> - Setting up a light default theme with a toggle.
> - Add theme button and test it
> - Presenting file(s)...
> - **Done**

Done. The page now opens with a **white background and black text**, even if your phone is in dark mode.

There is a **Dark mode** button at the top right. Tap it for a black screen, then tap **Light mode** to go back.

I tested the switching in a headless browser, and the choice stayed after a reload there. The app preview may forget it, so check that on your GitHub Pages link.

> File: [/mnt/user-data/outputs/preview.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Fpreview.html)

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:25:37

Rate this project

## Assistant:

> 12/29/2026 7:25:43

> Scoring the project against the weighted rubric.
>
> - Scoring the project against the weighted rubric.
> - **Done**

**About 7/10 as a page today.** I built it, so treat my score as generous, and FileSure may judge differently.

| Area | My estimate | What holds it back |
|---|---|---|
| Functionality | 16/20 | Not yet tested on a live link |
| Architecture | 12/20 | Everything is in one file, with no README or tests in the repo |
| Design | 7/10 | Clean, but still plain |
| AI steering | 18/35 | Most prompts were short, with little context or reasoning |
| Presentation | Not rated | No video yet |

**Your best moments** were asking for something unique, asking me to test it, and catching the broken preview on your phone.

**To improve, in this order:**

1. **Put it live** on GitHub Pages and test it on your phone. Without a link, the rest doesn't count.
2. **Understand the search.** In the live round you must change it yourself, with AI help. Ask me to explain how `bluepeek` finds `Bluepeak`, then say it back in your own words.
3. **Prompt with reasons.** Instead of "make it better", write something like "A CA on a phone can't see the first result without scrolling. Fix that."
4. **Add a README** covering what you built, your decisions and the limits. I can help once you tell me the decisions in your own words.

You have until Thursday, 31 December, so deploy today and record the video tomorrow.

## User:

> 12/29/2026 7:26:21

Host it on GitHub I have added connector

## Assistant:

> 12/29/2026 7:26:28

> Checking which connectors are available.
>
> - Checking which connectors are available.
> - **Done**

Let me check what the GitHub connector lets me do in this chat.

> Planning manual steps for uploading the files.
>
> - Searching available tools: GitHub repository create push files pages
> - Searching connectors
> - Planning manual steps for uploading the files.
> - **Done**

I can't host it from here. I don't see any GitHub tools in this chat, so I can't create a repo or push files. If you added the connector just now, check that it is turned on for this chat. **Don't paste your GitHub password or token here**, especially since this chat will be submitted.

You can do it from your phone's browser in about 5 minutes:

1. On github.com, sign in as **Shoeb63** and create a new **public** repo named `company-search`. Tick "Add a README".
2. Tap **Add file → Upload files**, choose `index.html` and `companies.csv`, then **Commit changes**. Keep those exact names, and don't upload `preview.html`.
3. Go to **Settings → Pages**. Under "Branch", choose `main` and `/ (root)`, then **Save**.
4. Wait a minute or two, then open `https://shoeb63.github.io/company-search/`

If a menu is hidden on your phone, turn on "Desktop site" in the browser.

Once it opens, search `bluepeek`, tap **Compare them** on any result, and try **Copy number** and both downloads. Send me a screenshot if anything breaks.

## User:

> 12/29/2026 7:32:54

Now check

## Assistant:

> 12/29/2026 7:33:14

> Checking whether the GitHub connector is now available.
>
> - Checking whether the GitHub connector is now available.
> - **Done**

Checking the GitHub connector and your repo now.

> Searched tools
>
> - Searching available tools: GitHub get me, search repositories, create repository, push files, get file contents
> - **Done**

The GitHub connector is available now. Let me see if the repo exists.

> Deciding how to push the files to the repository.
>
> - Get file or directory contents
> - Deciding how to push the files to the repository.
> - Searching available tools: create_repository GitHub new repository
> - Create repository
> - **Done**

The connector works for reading, but GitHub refused to let it create a repository (403, not allowed for this integration). So **nothing is hosted yet**, and I found no `Shoeb63/company-search` repo.

Do this on github.com:

1. Create a **public** repo named `company-search` and tick "Add a README".
2. Tap **Add file → Upload files**, upload `index.html` and `companies.csv`, and **Commit**. Uploading them yourself avoids copying mistakes in the 600 company rows.
3. Open **Settings → Pages**, choose `main` and `/ (root)`, and **Save**.

Then reply **"done"**. I'll try to read the repo through the connector and check that the files are right. Your live link should be `https://shoeb63.github.io/company-search/`.

If I can't read it, check in GitHub's settings that the connector's app has access to this repo, or send me a screenshot of the live page.

## User:

> 12/29/2026 7:34:44

Repository banadi upload to kerlega

## Assistant:

> 12/29/2026 7:35:02

> Checking the repository contents before uploading.
>
> - Checking the repository contents before uploading.
> - **Done**

Pehle repo check karta hoon.

> Setting up the first file in the repo.
>
> - Get file or directory contents
> - Setting up the first file in the repo.
> - **Done**

Repo mil gayi, abhi khaali hai. Pehle ek chhoti README se check karta hoon ki upload ki permission hai ya nahi.

> Manual upload steps ki taiyari ho rahi hai.
>
> - Create or update file
> - Manual upload steps ki taiyari ho rahi hai.
> - Presenting file(s)...
> - **Done**

Upload main nahi kar paya. Aapki repo mil gayi (abhi khaali hai), lekin GitHub ne file likhne par **403** de diya, yaani is connector ke paas likhne ki permission nahi hai. To upload aapko hi karna hoga, 2 minute lagenge:

1. `index.html` download karo. `companies.csv` wahi file use karo jo aapne mujhe bheji thi.
2. Ye kholo: https://github.com/Shoeb63/company-search/upload/main
3. Dono files chuno aur **Commit changes** dabao. Naam bilkul `index.html` aur `companies.csv` hi rahein, `index (1).html` jaisa nahi.
4. **Settings → Pages** mein `main` aur `/ (root)` chun kar **Save** karo.

1-2 minute baad site yahan khulni chahiye: https://shoeb63.github.io/company-search/

Upload ke baad **"ho gaya"** likhna. Main repo padh kar check karunga ki files sahi naam se pahunchi hain.

> File: [/mnt/user-data/outputs/index.html](https://claude.ai/api/organizations/e3367f14-56f5-4029-aae6-909a3c7f6202/conversations/489dbbf6-9028-48e0-8519-f63026c4cb6f/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Findex.html)

## User:

> 12/29/2026 7:41:41

Check ker readme bhi add kerdeni chahiye text mae dena if yes

## Assistant:

> 12/29/2026 7:41:53

> Ran command, used tool
>
> - Get file or directory contents
> - Compare repo files with local ones
> - **Done**

Dono files bilkul sahi upload hui hain. Ab live link check karta hoon.

> Drafting a README the user can copy and paste.
>
> - [https://shoeb63.github.io/company-search/](https://shoeb63.github.io/company-search/)
> - Drafting a README the user can copy and paste.
> - **Done**

**Haan, README add karni chahiye.** Aapki `index.html` aur `companies.csv` sahi upload hui hain, repo wali files meri files se bilkul match karti hain. Live link main yahan se nahi khol paya, wo aap check karo.

Repo mein **Add file → Create new file** dabao, naam `README.md` rakho, ye paste karo aur commit karo:

```markdown
# Company search

Search 600 made-up companies by name, former name or company number, even with small spelling mistakes.

**Live:** https://shoeb63.github.io/company-search/

## Features
- Typo-tolerant search with a short reason for each match
- Side-by-side compare for companies that share a name
- State and status filters, with one-tap narrowing for long result lists
- Help when nothing matches
- CSV download of the full list or current results
- Light and dark mode, works on phone and laptop

## How it works
The page loads `companies.csv` in the browser. Words like "Private" and "Limited" are ignored. Each query is compared with current and former names using edit distance, so swapped or wrong letters still match. Results are ranked by match score.

## Run locally
    python -m http.server
Then open http://localhost:8000

## Limits
- All records load in the browser. A real register with lakhs of companies would need server-side search.
- There are no automated tests in this repository.

## Built with
HTML, CSS and JavaScript. Code written with Claude; AI chats are in `ai-chats/`.
```

Commit se pehle "How it works" padh kar samajh lo, live round mein yahi poochenge.

**Ab baaki:** Settings → Pages on karo, is chat ka `.md` export `ai-chats/` folder mein daalo (export mein aapka email ya roll number jaisi personal details to nahi, ye dekh lena), aur video record karo.

## User:

> 12/29/2026 7:43:27

Matlab 
Ab baaki: Settings → Pages on karo, is chat ka .md export ai-chats/ folder mein daalo (export mein aapka email ya roll number jaisi personal details to nahi, ye dekh lena), aur video record karo.

## Assistant:

> 12/29/2026 7:43:33

> Planning the Hinglish explanation of the output format.
>
> - Planning the Hinglish explanation of the output format.
> - **Done**

Matlab teen kaam baaki hain:

**1. Site ko live karo (Settings → Pages)**

- `company-search` repo kholo → **Settings** → left menu mein **Pages** (phone par na dikhe to "Desktop site" on karo).
- "Branch" mein `main` aur `/ (root)` chuno → **Save**.
- 1-2 minute baad https://shoeb63.github.io/company-search/ kholo.

**2. Ye chat repo mein daalo**

- Laptop par ye chat Claude.ai mein kholo aur kisi **chat export browser extension** se `.md` file download karo.
- GitHub par **Add file → Upload files** se us file ko `ai-chats/` folder mein daalo. Phone se ho to **Create new file** mein naam `ai-chats/claude-chat.md` likhne se folder ban jata hai, phir poora export paste karo.
- File khol kar dekho ki aapke saare messages poore dikh rahe hain. Claude se chat likhwana allowed nahi hai.
- Is chat ka **share link** bhi banao. Agar kisi aur AI se bhi is project par baat ki hai, to wo chats bhi daalo.

Chat **unedited** honi chahiye, to usme se kuch kaatna mat. Repo public hai, isliye upload se pehle padh lo, aur koi private cheez dikhe to FileSure se pooch lo.

**3. Video (lagbhag 5 minute)**

Screen share aur camera on rakho. Page chala kar dikhao, `bluepeek` se result tak ka raasta samjhao, ek decision batao, aur phone wala bug (data load nahi hua tha) kaise pakda. Script mat padhna.

Sab kuch FileSure ke **Send your work** tab se **31 December, 11:59 pm** tak bhejna hai. Pehle step 1 karke live page ka screenshot bhej do.

## User:

> 12/29/2026 9:34:00

[Skip to content](https://github.com/Shoeb63/company-search/settings/pages#start-of-content)

1. [Shoeb63](https://github.com/Shoeb63)
2. [company-search](https://github.com/Shoeb63/company-search)

Repository navigation

* 
* [Code](https://github.com/Shoeb63/company-search)
* [Issues](https://github.com/Shoeb63/company-search/issues)
* [Pull requests](https://github.com/Shoeb63/company-search/pulls)
* [Agents](https://github.com/Shoeb63/company-search/agents?author=Shoeb63)
* [Actions](https://github.com/Shoeb63/company-search/actions)
* [Projects](https://github.com/Shoeb63/company-search/projects)
* [Wiki](https://github.com/Shoeb63/company-search/wiki)
* [Security and quality](https://github.com/Shoeb63/company-search/security)
* [Insights](https://github.com/Shoeb63/company-search/pulse)
* [Settings](https://github.com/Shoeb63/company-search/settings)

GitHub Pages source saved. 
Settings: Shoeb63/company-search

* 
* 
* Access
   * 
      * 
      * 
* 
* Code, planning, and automation
   * 
      * 
   * 
   * 
      * 
      * 
      * 
      * 
      * 
   * 
      * 
      * 
      * 
      * 
      * 
      * 
   * 
   * 
   * 
* 
* Security and quality
   * 
   * 
      * 
      * 
      * 
      * 
* 
* Integrations
   * 

GitHub Pages
[GitHub Pages](https://pages.github.com/) is designed to host your personal, organization, or project pages from a GitHub repository.
Build and deployment
Source
Branch
Your GitHub Pages site is currently being built from the `main` branch. [Learn more about configuring the publishing source for your site](https://docs.github.com/articles/configuring-a-publishing-source-for-github-pages/).
Learn how to [add a Jekyll theme](https://docs.github.com/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll) to your site.
Custom domain
Custom domain
Custom domains allow you to serve your site from a domain other than `shoeb63.github.io`. [Learn more about configuring custom domains](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site).

Enforce HTTPS
— Required for your site because you are using the default domain (`shoeb63.github.io`)
HTTPS provides a layer of encryption that prevents others from snooping on or tampering with traffic to your site.
When HTTPS is enforced, your site will only be served over HTTPS. [Learn more about securing your GitHub Pages site with HTTPS](https://docs.github.com/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https).
Visibility
GitHub Enterprise
With a GitHub Enterprise account, you can restrict access to your GitHub Pages site by publishing it privately. You can use privately published sites to share your internal documentation or knowledge base with members of your enterprise. You can try GitHub Enterprise risk-free for 30 days. [Learn more about the visibility of your GitHub Pages site.](https://docs.github.com/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)
Footer
© 2026 GitHub, Inc.
Footer navigation

* [Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
* [Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
* [Security](https://github.com/security)
* [Status](https://www.githubstatus.com/)
* [Community](https://github.community/)
* [Docs](https://docs.github.com/)
* [Contact](https://support.github.com/?tags=dotcom-footer)
* Manage cookies
* Do not share my personal information

## Assistant:

> 12/29/2026 9:34:02

**Sahi ho gaya.** Pages save ho gaya hai aur site abhi build ho rahi hai.

1-2 minute baad ye link kholo (incognito tab mein, taaki pata chale bina sign-in ke khulta hai):

https://shoeb63.github.io/company-search/

Check karo:

- `bluepeek` likhne par Bluepeak companies aayein.
- **Compare them**, **Copy number** aur dono **Download** buttons chalein.
- **Dark mode** button chale, aur reload ke baad bhi wahi mode rahe.

Agar **404** aaye to 2-3 minute ruk kar refresh karo. Fir bhi na khule to repo ke **Actions** tab ka screenshot bhejo.

Powered by Claude Exporter (https://www.ai-chat-exporter.net)
