# CIN checker take-home project

_Source: Claude_  
_Link: <https://claude.ai/chat/cdb5b4c9-dac8-3a51-b701-b23df9f403f1>_  
_Model: claude-sonnet-5-6_  
_Created: 2026-12-26T13:53:23.362336Z_  
_Updated: 2026-12-27T10:01:02.274386Z_  

## Human

CIN checker  
Thank you for applying to FileSure. This is your take-home project: one task, about 3 hours.  
FileSure (filesure.in) holds the official records of every Indian company and LLP: master data, directors, financials, filings and the original MCA documents. A small team builds it with the best AI tools available.  
Use AI. We expect it. Claude, ChatGPT, Cursor, Copilot, anything you like. We are not testing whether you can work without AI. We are testing how well you work with it: how you prompt it, how you check it, and what you make with it.  
There is one task. It takes about 3 hours. Send everything from the [Send your work](https://careers.filesure.in/project/send) tab by Tuesday, 29 December at 11:59 pm India time.  
The task: build a CIN checker  
Every Indian company has a 21-character Corporate Identity Number (CIN), for example L17110MH1973PLC019786. Every LLP has an LLPIN, for example AAA-1234. Build a web page where someone pastes a list of CINs and LLPINs, one per line, and gets back what each one means:

* Valid or not (and if not, exactly what is wrong)  
* Company or LLP  
* Listed or unlisted  
* State  
* Year of incorporation  
* Company type (public, private, one-person company, government company, …)

Research the CIN format yourself. Then put the page online on any free host (GitHub Pages, Vercel, Netlify, …).  
Design counts as much as the code. Design it as if it were going live on filesure.in tomorrow, for CAs, lawyers and business owners. We will judge:

* How clear and pleasant it is to use, the first time, with no instructions  
* Layout, typography, spacing and colour  
* How it looks and works on a phone as well as on a laptop  
* What it shows when the input is empty, wrong, or very long

What to send

1. Live link to the page. It must open for anyone, without signing in.  
2. Code repository. A public GitHub link, with all your code pushed.  
3. Your full AI chats. Every conversation you had with AI for this task, unedited. We read them to see how you prompt. For Claude.ai or ChatGPT, share links to the chats, and also save each chat as a Markdown file (.md) in a folder named ai-chats in your repository. Use a chat-export browser extension: it saves the whole chat as Markdown in one click. We need Markdown, not PDF or screenshots. Open the file and check it shows your own messages in full. Don’t ask the AI to write out the chat for you: that is a rewrite, not the chat. We can’t always open share links, and a chat we can’t read counts as not sent. For Claude Code, Cursor or another editor, export the chat history into that same folder.  
4. A video where you show us your project, as you would in a live interview. About 5 minutes, 10 at most. How to make it is just below.

---

## Assistant

I'll check the current CIN and LLPIN rules first, then build the checker as a single page you can put on GitHub Pages.

🧩 [index.html](#artifact-create-file-mnt-user-data-outputs-index-html)

🧩 [README.md](#artifact-create-file-mnt-user-data-outputs-readme-md)

I've built a first version of the checker (`index.html`) with a short `README.md`. **I haven't run or tested it**, so do that before you send it.

It checks each segment of a CIN and says what's wrong, handles LLPINs, marks duplicates, filters results, exports to CSV, and adapts to phones and dark mode.

**To get it live by Tuesday, 29 December**  
1. Create a public GitHub repository and upload both files.  
2. Under Settings → Pages, deploy from the `main` branch, root folder.  
3. Open the link in a private window and on your phone.

**What to check yourself**  
- **Test inputs:** try empty input, 20 and 22 characters, a letter O in place of a zero, a future year, a made-up state code and 1,000 lines.  
- **Real CINs:** compare several against official records, including a government company and older companies from Odisha, Uttarakhand, Telangana and Chhattisgarh.  
- **Codes:** the company types match a published guide, but that isn't an official source. I didn't separately verify the state codes or LLPIN format. ([indiafilings](https://www.indiafilings.com/learn/cin-number-meaning "cin number meaning"))  
- **Limits:** a CIN's company type doesn't settle everything. `GOI` and `SGC` don't tell you public or private, so the page says so.

**For the submission**  
- Export this chat as it is, into `ai-chats/`. The task asks for it unedited.  
- In the video, show something you tested, what you found and what you changed. That demonstrates how you check AI work far better than a tour of the features.

Once you've tried it, send me anything that looks wrong or awkward, especially on your phone, and we'll fix it.

**Sources**

1. [cin number meaning](https://www.indiafilings.com/learn/cin-number-meaning)

---

## Human

`U72900KA2020PTC134567` is a synthetic placeholder CIN—it is not registered to a real active company and is widely used in compliance guides as an illustrative example

---

## Assistant

I couldn't confirm that. My search for `U72900KA2020PTC134567` showed no exact match, only other CINs, and nothing showing that compliance guides use it as an example. That doesn't prove it's unregistered. A number ending in `134567` looks made up, but it could still have been issued, so check official MCA records before calling it a placeholder.

Going by the format rules in your checker, it should pass as:

- **Company:** unlisted private limited  
- **State:** Karnataka  
- **Year:** 2020  
- **Industry code and registration number:** `72900` and `134567`

It works as a format test input. In your README or video, I'd call it a "made-up test number, not verified against MCA records". If you got the claim from another AI chat, it's a nice example to show in your video of something you checked rather than accepted.

---

## Human

**Pasted (8680 bytes):**

Review of your FileSure CIN Checker HTML
I've reviewed your HTML and JavaScript against the assignment requirements and researched the CIN and LLPIN formats.
Needs corrections before submission
My overall verdict: Your implementation is a good starting point. It already includes many features expected in the assignment, including multiple-number processing, CIN decoding, LLPIN recognition, error messages, filtering, CSV export and responsive styling.

However, there are some important validation issues that I would fix before publishing it.
1. What you have done correctly
Requirement	Result
Multiple CINs/LLPINs	Implemented
One number per line	Implemented
CIN length validation	Implemented
Listed/unlisted detection	Implemented
State extraction	Implemented
Incorporation year	Implemented
Company type extraction	Implemented
LLPIN recognition	Implemented
Specific error messages	Implemented
Empty input handling	Implemented
Long input handling	Implemented
CSV download	Implemented
Mobile-friendly layout	Implemented
Dark mode	Implemented
The overall structure is sensible. You have also included an important disclaimer explaining that correct formatting does not prove that a company exists.

That distinction is essential for this project.
2. Important problems to fix
Problem 1: LLPIN validation
Your current code:
const llp=id.match(/^([A-Z]{3})-?(\d{4})$/);

This accepts both AAA-1234 and AAA1234.

The assignment gives AAA-1234 as its example. I recommend requiring the hyphen so that the input follows the displayed format:
const llp = id.match(/^([A-Z]{3})-(\d{4})$/);

Also, you currently reject 0000:
if(llp[2]==="0000")

Don't assume this is invalid without an authoritative numbering rule. Validate the documented format separately from whether the number has actually been allotted.

Reference: Government LLPIN example.
Problem 2: Company type descriptions are inaccurate
Your current mapping includes:
FLC:"Public financial lease company",
FTC:"Private subsidiary of a foreign company",

These descriptions are not sufficiently accurate.

The CIN ownership codes distinguish public/private companies and government or foreign-company categories.

For example, the older government classification documentation describes:
- FLC – Public limited foreign company incorporated in India.
- FTC – Private limited foreign company incorporated in India.
- GOI – Union Government company.
- SGC – State Government company.
- PLC – Public limited Indian non-government company.
- PTC – Private limited Indian non-government company.
See CIN ownership code documentation.

I recommend changing your mapping to:
const TYPES = {
  PLC: "Public limited company",
  PTC: "Private limited company",
  OPC: "One Person Company",
  GOI: "Union Government company",
  SGC: "State Government company",
  NPL: "Section 8 / not-for-profit company",
  FTC: "Private limited foreign company",
  FLC: "Public limited foreign company",
  GAP: "Public guarantee and association company",
  GAT: "Private guarantee and association company",
  ULL: "Public unlimited liability company",
  ULT: "Private unlimited liability company"
};

These are useful legacy classifications; verify the applicable classification against actual MCA records rather than assuming this list is exhaustive for every historical or current company.
Problem 3: Industry code validation is incomplete
Currently, you only check:
if(!/^\d{5}$/.test(ind))

This checks whether the industry code has five digits.

But it does not check whether the five-digit code actually exists in the applicable NIC classification.

For example, a random five-digit number could pass this check.

Improvement: Use a recognised NIC code dataset and check whether the entered industry code exists. If you don't have the dataset, clearly describe this as a five-digit format check rather than verified industry-code validation.

Reference: MCA SPICe+ NIC code instructions.
Problem 4: Government company classification
Currently, you display GOI and SGC under the heading Company type.

But government ownership and public/private company classification are different concepts.

You should consider separating these into:
- Company classification
- Ownership classification
This would make the output more meaningful to CAs and lawyers.
Problem 5: Your example contains an incorrect CIN
In your JavaScript:
U72200KA2015PTC08251

This contains only 20 characters, not 21.

Your own application will correctly reject it.

Replace it with a correctly sized illustrative example, for instance:
U72200KA2015PTC008251

This has the correct 21-character structure. It is an illustrative format example, not a verified registered CIN.
Problem 6: CSV download needs improvement
Your CSV currently exports:
- Line
- Input
- Valid
- Kind
- Listing
- State
- Year
- Company type
- Problems
- Notes
But it does not export the industry code or registration number.

I recommend adding:
const keys = [
  "Kind",
  "Listing",
  "Industry code",
  "State",
  "Year of incorporation",
  "Company type",
  "Registration number"
];

And populate those fields in the CIN result:
r.f = {
  Kind: "Company",
  Listing: l === "L" ? "Listed" : "Unlisted",
  "Industry code": ind,
  State: STATES[st],
  "Year of incorporation": yr,
  "Company type": TYPES[type],
  "Registration number": num
};

Keep the LLP-specific fields as not applicable where appropriate.

Also, improve CSV formula-injection protection by sanitising leading whitespace and control characters before spreadsheet-sensitive characters.
Problem 7: Invalid results hide useful information
Your current code displays decoded fields only when:
r.ok

This means that if a CIN has a valid state, year and company type but an invalid listing character, the user sees only the error.

A better approach is to display all successfully recognised components, even when the overall CIN is invalid.

For example:
- Overall status: Invalid
- State: Maharashtra
- Year: 2020
- Company type: Private limited
- Error: Invalid listing character
This makes the tool more useful.
Problem 8: State-code mapping needs review
Your STATES object contains historical and alternative codes, including:
- OR and OD for Odisha
- UK and UR for Uttarakhand
- TG and TS for Telangana
- DD and DN for formerly separate union territories
Don't automatically treat every alternative as interchangeable. Some may represent historical CIN records. Maintain a documented mapping and test against actual MCA examples.
3. Design review
Good foundation
Your design has several good decisions:
- IBM Plex Sans and IBM Plex Mono give it a professional appearance.
- Light and dark themes are supported.
- The layout adjusts for smaller screens.
- Green and red borders distinguish valid and invalid results.
- Results are displayed in individual cards.
- The empty state explains the CIN structure.
One improvement I recommend is adding a small results summary above the cards:
Validation summary
10
Total

7
Valid

3
Invalid

Illustrative design suggestion.
This makes the application feel more like a finished business product.
4. Final assessment
Area	My assessment
HTML structure	Good
CSS design	Good
JavaScript structure	Good
CIN decoding	Mostly correct
LLPIN validation	Needs adjustment
Company type mapping	Needs correction
Industry validation	Incomplete
Error handling	Good, can improve
CSV export	Good, can improve
Responsive design	Good
Overall assignment fit	Good foundation
5. What I recommend doing before submission
Final correction checklist
0/10 completed

[ ] Correct the LLPIN validation rules.
[ ] Correct the company type descriptions.
[ ] Improve industry code validation or clearly state its limitations.
[ ] Separate government ownership from company classification.
[ ] Replace the incorrect example CIN.
[ ] Include industry and registration number in CSV export.
[ ] Display partially decoded information for invalid CINs.
[ ] Review historical state-code mappings.
[ ] Test empty input, duplicates, invalid inputs and large lists.
[ ] Test the deployed website on desktop and mobile.

My recommendation: Don't discard your existing HTML. Keep the current design and improve the validation logic. You already have a substantial portion of the assignment implemented.

One more thing: your application currently performs local format validation, not actual MCA database verification. Your disclaimer correctly explains this. Keep it.

Useful references for your final implementation:
- Official MCA master data help
- Government CIN/LLPIN examples
- CIN structure and ownership codes
I would not submit this exact version yet. Fix the issues above, test it, and then publish it.

---

## Assistant

I'll check the disputed company codes first, then apply only the points that hold up.

The guides agree on `FTC` but disagree on `FLC`, so I'll fix only what has support, then run a quick test.

I updated `index.html`: the review was partly right. A quick test of the checking logic on 10 inputs behaved as expected, but I haven't tested the page itself in a browser, so replace your copy and try it on your laptop and phone.

**Changed**  
- Invalid CINs now show the parts that can still be read, marked as unconfirmed.  
- The CSV now includes industry code and registration number, and the industry code is labelled as checked for digits only.  
- `0000` in an LLPIN now gets a caution instead of a rejection, since I have no source for that rule.  
- `GAP` and `GAT` are now "guarantee and association", following one recent guide. Other guides say "general association", so confirm this one. ([incorpx](https://www.incorpx.io/blog/cin-number-format-meaning-explained "CIN Number Explained: What Each of the 21 Characters Means"))  
- `FLC` now says that sources differ. Many guides call it a financial lease company, while another says it's a public subsidiary of a foreign company. ([weedoo](https://weedoo.in/blog/cin-number-full-form-format-how-to-find-company-cin-2026 "CIN Number: Full Form, Format, and How to Find Any Company’s CIN (2026)"), [falconebiz](https://www.falconebiz.com/blogs/cin-number-meaning-format-and-state-codes-explained.html "CIN Number: Meaning, Format and State Codes Explained"))

**Not changed**  
- **The "incorrect" example:** the 20-character CIN is there on purpose, to show what an error looks like.  
- **Missing LLPIN hyphen:** accepting it and saying so is friendlier for pasted lists.  
- **Government ownership as a separate field:** your task lists "government company" as a company type, and the page already explains that the code doesn't say public or private.  
- **Summary counts:** the filter buttons already show total, valid and not valid.  
- **Older state codes:** keeping the alternatives avoids rejecting older CINs, though they still need checking against real records.

This gives you good video material: a review suggested several fixes, and you accepted some and rejected others for stated reasons. Make sure you agree with each choice, because you may be asked to defend it.

**Sources**

1. [CIN Number Explained: What Each of the 21 Characters Means](https://www.incorpx.io/blog/cin-number-format-meaning-explained)  
2. [CIN Number: Full Form, Format, and How to Find Any Company’s CIN (2026)](https://weedoo.in/blog/cin-number-full-form-format-how-to-find-company-cin-2026)  
3. [CIN Number: Meaning, Format and State Codes Explained](https://www.falconebiz.com/blogs/cin-number-meaning-format-and-state-codes-explained.html)

---

## Human

after clicking the check numbers only it has to print whether it is valid or not

---

## Assistant

Results now appear only when you click **Check numbers**. Pasting no longer runs the check, "Try an example" only fills the box, and editing the text clears old results so they can't be mistaken for the new input. Ctrl+Enter (Cmd+Enter on Mac) still works as a keyboard shortcut.

I kept the details under each valid or not valid result, because your task asks for them. If you meant that each line should show only "Valid" or "Not valid", tell me, but I'd advise against it for this submission.

---

## Human

Final review of your updated CIN Checker HTML  
I've checked the revised source code. This version is better than your first submission, particularly in how it handles partially invalid CINs and CSV exports.

Improved implementation  
 A few fixes remaining

1. What is now correct?  
Feature	Assessment  
21-character CIN parsing	Good  
CIN component extraction	Good  
LLPIN recognition	Good  
Missing LLPIN hyphen handling	Good  
Invalid CIN error messages	Good  
Partial decoding of invalid CINs	Improved  
CSV industry and registration fields	Improved  
Empty input	Good  
Duplicate detection	Good  
Filtering results	Good  
Show more functionality	Good  
Mobile-responsive CSS	Good  
Dark mode	Good  
MCA verification disclaimer	Good  
2. Four issues I would still fix  
Issue 1: LLPIN is marked as unlisted

You currently have:  
Listing:"Unlisted (LLPs cannot list shares)"

This is understandable, but the assignment asks for listed/unlisted information for companies. For LLPs, listing status is not applicable.

Change it to:  
Listing: "Not applicable"

Issue 2: LLPIN results don't include the registration identifier

You currently display:  
r.f={  
  Kind:"LLP",  
  Listing:"Unlisted (LLPs cannot list shares)",  
  State:"Not in an LLPIN",  
  "Year of incorporation":"Not in an LLPIN",  
  "Company type":"Limited liability partnership"  
};

Add the identifier itself:  
r.f={  
  Kind:"LLP",  
  Listing:"Not applicable",  
  State:"Not encoded in LLPIN",  
  "Year of incorporation":"Not encoded in LLPIN",  
  "Company type":"Limited liability partnership",  
  "LLPIN":r.id  
};

Issue 3: Your FTC description needs correction

You currently have:  
FTC:"Private subsidiary of a foreign company"

This is too specific. Use:  
FTC:"Private limited foreign company incorporated in India"

The foreign-company classification is documented in CIN references.   
https://www.taxmann.com+1

Issue 4: CSV formula protection

Your current protection checks the first character only:  
.replace(/^[=+\-@]/,"'$&")

A spreadsheet can also interpret values as formulas when whitespace or control characters appear before these symbols.

Sanitise leading whitespace and control characters before checking for formula prefixes.

This is a worthwhile security improvement.  
3. One important limitation to understand  
Your CIN validation checks:  
- Five-digit industry code structure.  
- Recognised state codes.  
- Four-digit incorporation year.  
- Recognised company type.  
- Registration number structure.  
But it does not establish that every combination is a valid MCA-issued CIN.

For example, a five-digit industry code can pass your validation even if it is not an officially recognised NIC code.

Your current label, Industry code (digits only checked), is therefore a good and honest choice.

Also, MCA provides separate company/LLP master-data services for actual record verification. See the [official MCA help documentation](https://www.mca.gov.in/MCA21/dca/WebHelp/Help_MCA21_English.pdf?utm_source=chatgpt.com#page=24).

---

## Assistant

I made three of the changes in `index.html` and left one out. The script passes a syntax check, but I haven't retested the page.

- **LLP listing:** it now reads "Not applicable to LLPs".  
- **LLPIN:** the card heading already shows it, so I didn't repeat it below. I added a "Read as" column to the CSV, which shows the tidied number next to what was typed.  
- **CSV protection:** formulas hidden behind leading control characters are now neutralised too.  
- **`FTC`, not changed:** the guides I found describe it as a subsidiary of a foreign company. A company incorporated in India isn't a "foreign company" under the Companies Act, so the suggested wording could mislead a CA or lawyer.

That review's MCA link carries a `chatgpt.com` tag. If you used ChatGPT for these reviews, include those chats in `ai-chats/` too, since the task asks for every AI conversation about it.

I'd stop taking review rounds now. Publish the page, test it on your phone and laptop, then record the video while there's still time before Tuesday night.

---

## Human

The foreign-company classification is documented in CIN references.

---

## Assistant

I'll look for that reference, ideally an official one, before changing the label.

I didn't find a reference supporting "private limited foreign company incorporated in India", so I've left the label as **"Private subsidiary of a foreign company"**.

- A tax site describes `FTC` as a subsidiary of a foreign company as a private limited company. ([taxguru](https://taxguru.in/company-law/understanding-corporate-identification-number-cin.html "Understanding Corporate Identification Number (CIN)"))  
- A recent guide likewise calls it a private company that is a subsidiary of a foreign company. ([falconebiz](https://www.falconebiz.com/blogs/cin-number-meaning-format-and-state-codes-explained.html "CIN Number: Meaning, Format and State Codes Explained"))

These are secondary sources, not official proof. One tool site says MCA has not published a public specification of the CIN, and I found none in my searches. ([ofinlegal](https://ofinlegal.com/tools-calculators/cin-llpin-lookup/ "CIN & LLPIN Lookup: Decode and Verify a Company Number"))

The review's Taxmann link had no page title or passage showing what it says, and it didn't come up in my search. If you can open it and it gives official wording for `FTC`, paste the passage here and I'll reassess. Otherwise, add one line to your README: "Company type meanings are taken from secondary guides and are not confirmed by an official MCA specification."

**Sources**

1. [Understanding Corporate Identification Number (CIN)](https://taxguru.in/company-law/understanding-corporate-identification-number-cin.html)  
2. [CIN Number: Meaning, Format and State Codes Explained](https://www.falconebiz.com/blogs/cin-number-meaning-format-and-state-codes-explained.html)  
3. [CIN & LLPIN Lookup: Decode and Verify a Company Number](https://ofinlegal.com/tools-calculators/cin-llpin-lookup/)

---

## Human

B. CSV formula protection still has a bug  
Your current expression is:

```
.replace(/^[\u0000-\u0020]\*[=+\-@]/,"'$&")
```

The `\*` means a literal asterisk. It does not mean zero or more whitespace characters.  
Use a safer helper:

```
const q = v => {
  let s = String(v ?? "");
  if (/^[\s\u0000-\u001f]*[=+\-@]/.test(s)) {
    s = "'" + s;
  }
  return '"' + s.replace(/"/g, '""') + '"';
};
```

This handles leading whitespace and control characters before formula-sensitive symbols.  
C. LLPIN CSV fields are incomplete  
Your LLPIN output does not contain the new `Industry code` or `Registration number` fields, which means those CSV cells will be blank.  
That is acceptable because they don't apply to LLPs. However, add an explicit LLPIN column to the CSV or include the normalised LLPIN under the `Read as` column, as you already do.  
3. One official reference worth using  
The [MCA Master Data Services documentation](https://www.mca.gov.in/MCA21/dca/WebHelp/Help_MCA21_English.pdf?utm_source=chatgpt.com#page=24) confirms that users can search company and LLP master data using CIN and LLPIN.  
You can also use the official MCA services:

* [Find CIN](https://mca.gov.in/content/mca/global/en/mca/fo-llp-services/findCinFinalSingleCom.html?utm_source=chatgpt.com)  
* [Find LLPIN](https://www.mca.gov.in/content/mca/global/en/mca/fo-llp-services/find-llpin.html?utm_source=chatgpt.com)

Your disclaimer correctly distinguishes structural validation from actual company-record verification.

---

## Assistant

I'll check the file itself, since the line you quoted isn't what I meant to write.

Your file doesn't have that bug, so I haven't changed it. Line 141 has `[\u0000-\u0020]*` with a plain `*`, meaning zero or more. The `\*` was probably added when the code was copied or converted to Markdown.

I ran that line on formulas preceded by nothing, a space, a tab, a line break and a control character. All were prefixed with `'`, and `AAA-1234` was left as it was.

- **LLPIN in the CSV:** nothing more is needed. The normalised number is under "Read as", and blank industry and registration cells are correct for an LLP.  
- **MCA links:** they're sensible places to check real records, but I haven't opened them, and finding a company there doesn't confirm what each type code means.

The code doesn't need another review. The next step is to publish it, then try the CSV download and the layout on your laptop and phone.

---

## Human

give some instructions on how to use the website like giving the cin/llpin number to check in a redirecting  page given a title in home page

---

## Assistant

I'll add a "How to use this checker" link on the home page that opens a separate instructions page.

Your home page now has a **"How to use this checker"** link under the title. It opens `how-to-use.html`, which explains how to enter CINs and LLPINs, read the results and download them.

It opens in a new tab so that anything already pasted into the checker isn't lost. Upload both files to the same folder in your repository, then click the link on the live site to confirm it works.

I kept the checker on the home page so first-time users can start straight away. If you meant that the home page should show only the title, with the number box on a second page, tell me and I'll change it.

---

## Human

not in a new tab instead give it in a same page but after clicking it has to show how to use it

---

## Assistant

The instructions are now on the same page. Click **"How to use this checker"** under the title to show them, and click it again to hide them. Nothing you've typed is affected.

Replace `index.html` in your repository with this version. You no longer need `how-to-use.html`, so delete it if you've already uploaded it.

---

## Human

focus on these improvements:

* Laptop: Wider content, well-spaced result cards and buttons in one row.  
* Mobile: Full-width buttons, comfortable text area, readable results and no horizontal scrolling.  
* Touch-friendly: Larger buttons that are easier to tap.  
* CSV download: Easy to access on both devices.  
* Large lists: Keep your existing Show More feature.

---

## Assistant

I've made the layout changes in `index.html`, but I haven't viewed it on a screen, so check it before you publish.

- **Laptop:** the content is wider, result cards have more space, and buttons sit in a row with **Download CSV** at the right of the filter row.  
- **Mobile (640px and narrower):** buttons are full width and stacked, result details are in one column, and long entries wrap instead of scrolling sideways.  
- **Touch:** buttons are at least 48px tall, and the "How to use" line has a larger tap area.  
- **CSV:** the download button appears above the results once you've checked something, so you don't have to scroll past a long list.  
- **Large lists:** "Show more" still adds 100 results at a time.

On your phone, paste more than 100 lines, including one very long string with no spaces. Check that nothing scrolls sideways, that "Show more" works and that the CSV downloads and opens.

---

## Human

for try an example give with answers as it is an example

---

## Assistant

**"Try an example"** now fills the box and shows the results straight away. The four examples give two valid results (a CIN and an LLPIN) and two not valid ones with their reasons.

For your own numbers, results still appear only after you click **Check numbers** (or press Ctrl/Cmd+Enter). Replace `index.html` in your repository with this version.

---

## Human

how to comeback to check the number after clicking try an example

---

## Assistant

Click **Clear**, next to "Try an example". It removes the example numbers and results and puts the cursor back in the box, so you can type or paste your own and click **Check numbers**.

You can also select everything in the box and paste over it. The old results disappear as soon as the text changes.

---

## Human

Design counts as much as the code. Design it as if it were going live on filesure.in tomorrow, for CAs, lawyers and business owners. We will judge:

* How clear and pleasant it is to use, the first time, with no instructions  
* Layout, typography, spacing and colour  
* How it looks and works on a phone as well as on a laptop  
* What it shows when the input is empty, wrong, or very long

---

## Assistant

I'll look at filesure.in first so the redesign fits the site.

I couldn't confirm FileSure's colours from the page text, so I'll keep a clean neutral palette and put the effort into first use, errors and empty states.

I've redesigned `index.html` around your four points. The script passes a syntax check, but I haven't seen the page rendered, so judge the look on your own screens.

- **First use:** the box has a visible label and a live count of numbers entered. Before you check anything, an example CIN is shown split into labelled parts.  
- **Layout and colour:** there's a larger heading, a clearer input box, status badges and a summary such as "2 of 4 correctly formed".  
- **Phone and laptop:** the CIN parts wrap onto new lines on narrow screens, and your full-width mobile buttons are unchanged.  
- **Empty:** clicking **Check numbers** with nothing entered now tells you what to do.  
- **Wrong:** in a 21-character CIN, the faulty part is outlined in red, with the reason below.  
- **Very long:** long entries are cut short, and results still load 100 at a time.

Check it at laptop width and on your phone, in both light and dark mode. Try the empty box, "Try an example", and a few hundred lines. Send me a screenshot of anything that looks crowded or unclear and I'll fix that specifically.

The deadline is Tuesday at 11:59 pm India time, so publish this version and leave time for the video and chat export.

---

## Human

_[image: 1798297614159_image.png]_

like this only the filesure page looks like

---

## Assistant

I restyled `index.html` after your screenshot. I haven't seen it rendered, so compare the two side by side.

- **Layout:** a white top bar, a pale grey background, and rounded white cards with thin borders.  
- **Two columns on laptop:** a side card lists what each result shows, with the disclaimer in a cream box. The checker is in the large card on the right.  
- **Phone:** the cards stack, with the checker first.  
- **Style:** purple buttons and links, dark navy text and the Geist font. The colours and font are my visual estimate, not FileSure's official values.

I didn't copy their logo or wordmark. The header says "CIN checker" with a link to filesure.in, so it doesn't look like an official FileSure page while it's hosted as your project.

Open it on your laptop and phone, and send me a screenshot of your page if the spacing or colours look off.

---

## Human

_[image: 1798297690283_image.png]_

the front page looks like this so make the design looks like this

---

## Assistant

I've restyled `index.html` after the front page. The script passes a syntax check, but I haven't seen it rendered.

- **Hero:** a large centred headline, "Company numbers, decoded.", with the last word in purple.  
- **Background:** the faint grid of plus signs with soft pink and peach tints.  
- **Input:** a rounded card with a label strip, the number box and a purple **Check numbers** button.  
- **Below the card:** a pill-shaped **Try an example** button and the "How to use" line.  
- **Removed:** the side card from the previous version. The disclaimer is now at the bottom.

I used my own headline and didn't copy their logo, menu or sign-up buttons, which wouldn't work on your page and could make it look like the official site.

Open it on your laptop and phone, then check an empty box, the example and a long list. If it looks right, I'd stop changing the design and publish it, so you have time for the video and chat export before Tuesday night.

---

## Human

A valid result means the format is correct. It does not prove the company or LLP exists, or that its status is current. Confirm on official records. "remove this"

---

## Assistant

I removed that line from `index.html`. Each result still says **"Valid format"** rather than just "Valid".

I'd keep a shorter version for this submission, because a CA or lawyer could read a green tick as proof that the company exists. Something like "Checks the format only, not official records." would do, and I can add it under the box if you like.

---

## Human

_[image: 1798297905488_image.png]_

give it like this

---

## Assistant

I'll rearrange each result card to follow that layout.

Each result card in `index.html` now follows your screenshot: status and line number at the top, then the CIN split into labelled parts, then one row per detail with a divider between rows. I haven't seen it rendered.

I kept the page's purple colours, and it still switches to dark mode with your device. If you want the dark green from the screenshot too, tell me.

I also shortened the row label to "Industry code", as shown, and moved the note that it's only checked for five digits into "How to use this checker".

---

## Human

adjust it with page shrinking and elaborating also adaptable for mobile and laptop

---

## Assistant

I'll make the layout stretch and shrink smoothly with the window width.

I took this to mean the page should adjust as the window gets smaller or larger, and updated `index.html` for that:

- **Wide screens:** when there are several results, the cards sit in two columns.  
- **Narrower screens:** they drop to one column, and spacing scales down.  
- **Small phones (420px and below):** each detail's label sits above its value, so long text has room.

I haven't seen it rendered. On your laptop, drag the browser window slowly from wide to narrow, then check it on your phone.

If by "shrinking and elaborating" you meant tapping a result to collapse or expand its details, tell me and I'll add that. It would also make long lists much easier to scan.

---

## Human

remove how to read a cin

---

## Assistant

I removed the "How to read a CIN" box from `index.html`. Before you check anything, the page now shows just the input area, **Try an example** and "How to use this checker". Clicking **Check numbers** on an empty box still tells you to paste a number first.

---

## Human

remove try an example

---

## Assistant

I removed the **Try an example** button and its code from `index.html`. The grey placeholder in the box and "How to use this checker" still show sample numbers, so first-time users can see what to enter.

---

## Human

check the csv in that there it is some waste columns remove it

---

## Assistant

I trimmed the CSV in `index.html`. It now has these columns:

**CIN / LLPIN, Valid, Kind, Listing, State, Year of incorporation, Company type, Problems**

I removed Line, Input, Read as, Industry code, Registration number and Notes, and added the single "CIN / LLPIN" column in place of Input and Read as. It shows the number tidied up, in capitals and without stray spaces.

Warnings such as "unusual listing type" now appear only on the page, not in the CSV. If you want any column back, tell me which. Download a new CSV to see the change, as files you saved earlier will still have the old columns.

---

## Human

remove the problems column in csv file

---

## Assistant

I removed the **Problems** column. The CSV now has **CIN / LLPIN, Valid, Kind, Listing, State, Year of incorporation** and **Company type**.

A number marked "No" in the CSV no longer says why, so anyone who needs the reason will have to check it on the page.

---

## Human

make it adaptable for both dark and white theme

---

## Assistant

The page already follows your device's light or dark setting, so I'll add a button that lets you switch it yourself.

I added a theme button to the top bar of `index.html`. It shows **Dark theme** or **Light theme**, depending on which you can switch to.

The page starts with your device's setting. Once you click the button, the browser remembers your choice for the next visit, where storage is allowed.

The scripts pass a syntax check, but I haven't seen either theme rendered. Check both on your laptop and phone, especially the input box, result cards, red error outlines and purple buttons.

---

## Human

_[image: 1798299564806_image.png]_

change the name of theme into this logo for laptop

---

## Assistant

I'll draw a simple toggle with a moon for laptop screens and keep the words on phones.

On laptop screens (wider than 640px), the theme button in `index.html` is now a toggle switch. In light theme the knob sits on the left, and in dark theme it slides right onto a purple track. Phones still show the words.

I drew a simple version with a crescent moon instead of using your image, since it's marked "Licensable" and may need a paid licence.

I haven't seen it rendered, so click it a few times on your laptop. Then narrow the window to check that the text button comes back.

---

## Human

for laptop put toggle in theme changing like clicking it  and also for mobile make it as toggle changing when swipe

---

## Assistant

The theme toggle in `index.html` now works on both devices:

- **Laptop:** click the switch to change between light and dark.  
- **Mobile:** swipe right on the switch for dark, or left for light. Tapping it also works, for anyone who doesn't think to swipe.

Phones now show the same switch with the moon in place of the text.

The scripts pass a syntax check, but I haven't tried the swipe on a phone, so test it on your live page. Start the swipe on the switch itself.

---

## Human

Every Indian company has a 21-character Corporate Identity Number (CIN), for example L17110MH1973PLC019786. Every LLP has an LLPIN, for example AAA-1234. Build a web page where someone pastes a list of CINs and LLPINs, one per line, and gets back what each one means:

* Valid or not (and if not, exactly what is wrong)  
* Company or LLP  
* Listed or unlisted  
* State  
* Year of incorporation  
* Company type (public, private, one-person company, government company, …) "in this format the output should be deliverable"

---

## Assistant

I'll make every result show those six points, with those names and in that order.

Every result in `index.html` now shows the same six points, in your order:

1. **Valid or not**, with exactly what is wrong if it isn't  
2. **Company or LLP**  
3. **Listed or unlisted**  
4. **State**  
5. **Year of incorporation**  
6. **Company type**

I ran four sample inputs (a valid CIN, an LLPIN, a short CIN and one with a wrong first letter) and each gave all six. An LLPIN shows "Not in an LLPIN" for state and year, because the number doesn't contain them. Where part of a faulty CIN can't be understood, it says "Could not read".

I removed the industry code and registration number rows, though both still appear in the labelled parts of the CIN. The CSV uses the same names, but still has no column explaining what's wrong, since you asked me to remove it.

---

## Human

(https://Kesigaabj20.github.io/CIN-checker/) "it is not opening"

---

## Assistant

I'll check the link and the repository behind it.

Your upload is fine, but the site isn't being served. The repository is public, and `index.html` is in the top folder and matches the latest version apart from a final line break. The live address returned an error, so the most likely cause is that **GitHub Pages isn't turned on**, though I can't see that setting.

1. Open `github.com/Kesigaabj20/CIN-checker` and go to **Settings**.  
2. Select **Pages** in the left menu.  
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.  
4. Choose branch **main** and folder **/ (root)**, then select **Save**.  
5. Wait a few minutes, then open `https://kesigaabj20.github.io/CIN-checker/`

Type the address without the brackets or quotation marks. If Pages was already on, open the **Actions** tab and check whether "pages build and deployment" failed. If it did, send me a screenshot of the error.

Before you submit, the repository also needs your `ai-chats` folder. I only saw `index.html` there, so add `README.md` too. The README I wrote is now out of date on a few points, and I can update it when the page is live.

---

## Artifacts

### <a id="artifact-create-file-mnt-user-data-outputs-index-html"></a>index.html

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CIN and LLPIN checker</title>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@500&family=IBM+Plex+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark;--bg:#f3f5f9;--card:#fff;--ink:#14213d;--mute:#56627a;--line:#d5dbe7;--blue:#1d4ed8;--ok:#11703f;--bad:#b42318;--warn:#8a5a00;--hi:#e8eefc}
@media (prefers-color-scheme:dark){:root{--bg:#0e1524;--card:#172136;--ink:#e8edf7;--mute:#a5b0c6;--line:#2c3954;--blue:#8fb0ff;--ok:#6fd39b;--bad:#ff9a90;--warn:#f0c463;--hi:#22304f}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "IBM Plex Sans",system-ui,sans-serif}
main{max-width:860px;margin:auto;padding:40px 16px 64px}
h1{font-size:clamp(1.7rem,5vw,2.5rem);line-height:1.15;margin:0 0 8px}
p{margin:0 0 16px}.mute{color:var(--mute)}
textarea{width:100%;min-height:170px;padding:16px;border:1px solid var(--line);border-radius:10px;background:var(--card);color:var(--ink);font:500 16px/1.8 "IBM Plex Mono",monospace;resize:vertical}
.bar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin:12px 0}
button{font:500 15px "IBM Plex Sans",system-ui,sans-serif;padding:10px 16px;border-radius:8px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer}
button.main{background:var(--ink);border-color:var(--ink);color:var(--card)}
button[aria-pressed=true]{background:var(--hi);border-color:var(--blue)}
:focus-visible{outline:3px solid var(--blue);outline-offset:2px}
article{background:var(--card);border:1px solid var(--line);border-left:5px solid var(--ok);border-radius:8px;padding:16px;margin-bottom:12px}
article.bad{border-left-color:var(--bad)}
.top{display:flex;flex-wrap:wrap;gap:4px 12px;justify-content:space-between;align-items:baseline}
.id{font:500 clamp(.95rem,4.3vw,1.2rem) "IBM Plex Mono",monospace;overflow-wrap:anywhere}
.id span:nth-child(even){color:var(--blue);background:var(--hi)}
.v{font-weight:700;color:var(--ok)}.bad .v{color:var(--bad)}
dl{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin:14px 0 0}
dt{font-size:.82rem;color:var(--mute)}dd{margin:0;font-weight:500}
ul{margin:10px 0 0;padding-left:20px}.warn{color:var(--warn)}
.empty{border:1px dashed var(--line);border-radius:10px;padding:24px}
.empty .id{display:block;margin:8px 0}
[hidden]{display:none}
</style>
</head>
<body>
<main>
<h1>Check CINs and LLPINs</h1>
<p class="mute">Paste one per line. You’ll see which are correctly formed and what each one says. Nothing you paste leaves your browser.</p>
<label for="in" hidden>CINs and LLPINs</label>
<textarea id="in" aria-label="CINs and LLPINs, one per line" spellcheck="false" autocapitalize="characters" placeholder="L17110MH1973PLC019786&#10;AAA-1234"></textarea>
<div class="bar">
<button class="main" id="go">Check numbers</button>
<button id="ex">Try an example</button>
<button id="clr">Clear</button>
</div>
<div class="bar" id="tools" hidden>
<button data-f="all">All</button><button data-f="ok">Valid</button><button data-f="bad">Not valid</button>
<button id="csv">Download CSV</button>
</div>
<div id="out" aria-live="polite"></div>
<button id="more" hidden>Show more</button>
<p class="mute" style="margin-top:32px">A valid result means the format is correct. It does not prove the company or LLP exists, or that its status is current. Confirm on official records.</p>
</main>
<script>
const $=id=>document.getElementById(id);
const STATES={AN:"Andaman and Nicobar Islands",AP:"Andhra Pradesh",AR:"Arunachal Pradesh",AS:"Assam",BR:"Bihar",CH:"Chandigarh",CT:"Chhattisgarh",CG:"Chhattisgarh",DD:"Daman and Diu",DN:"Dadra and Nagar Haveli",DL:"Delhi",GA:"Goa",GJ:"Gujarat",HR:"Haryana",HP:"Himachal Pradesh",JK:"Jammu and Kashmir",JH:"Jharkhand",KA:"Karnataka",KL:"Kerala",LA:"Ladakh",LD:"Lakshadweep",MP:"Madhya Pradesh",MH:"Maharashtra",MN:"Manipur",ML:"Meghalaya",MZ:"Mizoram",NL:"Nagaland",OR:"Odisha",OD:"Odisha",PY:"Puducherry",PB:"Punjab",RJ:"Rajasthan",SK:"Sikkim",TN:"Tamil Nadu",TG:"Telangana",TS:"Telangana",TR:"Tripura",UP:"Uttar Pradesh",UR:"Uttarakhand",UK:"Uttarakhand",WB:"West Bengal"};
const TYPES={PLC:"Public limited company",PTC:"Private limited company",OPC:"One person company",GOI:"Union government company",SGC:"State government company",NPL:"Not-for-profit company (Section 8)",FTC:"Private subsidiary of a foreign company",FLC:"Public financial lease company",GAP:"Public general association",GAT:"Private general association",ULL:"Public company, unlimited liability",ULT:"Private company, unlimited liability"};
const NOW=new Date().getFullYear();

function check(raw){
  const id=raw.toUpperCase().replace(/[\s\u200B\u00A0.]/g,"").replace(/[\u2010-\u2015]/g,"-");
  const r={raw,id,ok:false,errors:[],notes:[],parts:[id],f:{}};
  const llp=id.match(/^([A-Z]{3})-?(\d{4})$/);
  if(llp){
    r.id=llp[1]+"-"+llp[2];r.parts=[r.id];
    if(llp[2]==="0000")r.errors.push("The number after the letters cannot be 0000.");
    if(!id.includes("-"))r.notes.push("Added the missing hyphen.");
    r.f={Kind:"LLP",Listing:"Unlisted (LLPs cannot list shares)",State:"Not in an LLPIN","Year of incorporation":"Not in an LLPIN","Company type":"Limited liability partnership"};
  }else if(id.length!==21){
    r.errors.push(/^[A-Z]{1,4}-?\d{1,6}$/.test(id)?"An LLPIN has 3 letters then 4 digits, like AAA-1234.":`A CIN has 21 characters. This has ${id.length}, so ${id.length<21?21-id.length+" missing":id.length-21+" extra"}.`);
  }else{
    const p=r.parts=[id[0],id.slice(1,6),id.slice(6,8),id.slice(8,12),id.slice(12,15),id.slice(15)];
    const [l,ind,st,yr,type,num]=p;
    const bad=(at,what,got)=>r.errors.push(`${at}: ${what}. Found “${got}”.`);
    if(!/^[LU]$/.test(l))bad("Character 1","must be L (listed) or U (unlisted)",l);
    if(!/^\d{5}$/.test(ind))bad("Characters 2–6","industry code must be 5 digits",ind);
    if(!STATES[st])bad("Characters 7–8","not a recognised state code",st);
    if(!/^\d{4}$/.test(yr))bad("Characters 9–12","year must be 4 digits",yr);
    else if(+yr<1850||+yr>NOW)bad("Characters 9–12",`year must be between 1850 and ${NOW}`,yr);
    if(!TYPES[type])bad("Characters 13–15","not a recognised company type",type);
    if(!/^\d{6}$/.test(num)||num==="000000")bad("Characters 16–21","registration number must be 6 digits, not all zeros",num);
    if(r.errors.length&&/O|I/.test(ind+yr+num))r.notes.push("Check for the letter O typed as zero, or the letter I typed as one.");
    if(l==="L"&&/^(OPC|PTC)$/.test(type))r.notes.push("Unusual: this type is not normally listed. Verify on official records.");
    r.f={Kind:"Company",Listing:{L:"Listed",U:"Unlisted"}[l],State:STATES[st],"Year of incorporation":yr,"Company type":TYPES[type]};
    if(/^(GOI|SGC)$/.test(type))r.notes.push("This code shows government ownership, not whether the company is public or private.");
  }
  r.ok=!r.errors.length;
  return r;
}

let rows=[],filter="all",limit=100;
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const cut=s=>s.length>60?s.slice(0,60)+"…":s;
const list=(a,c)=>a.length?`<ul class="${c}">${a.map(x=>`<li>${esc(x)}</li>`).join("")}</ul>`:"";

function card(r){
  return `<article class="${r.ok?"":"bad"}"><div class="top"><div class="id">${r.parts.map(x=>`<span>${esc(cut(x))}</span>`).join("")}</div><div class="v">${r.ok?"✓ Valid format":"✕ Not valid"}</div></div>
  <div class="mute">Line ${r.line}${r.dup?`, repeats line ${r.dup}`:""}</div>${list(r.errors,"")}
  ${r.ok?`<dl>${Object.entries(r.f).map(([k,v])=>`<div><dt>${k}</dt><dd>${esc(v)}</dd></div>`).join("")}</dl>`:""}${list(r.notes,"warn")}</article>`;
}

function draw(){
  $("tools").hidden=!rows.length;
  if(!rows.length){
    $("more").hidden=true;
    $("out").innerHTML=`<div class="empty"><strong>How to read a CIN</strong><span class="id"><span>L</span><span>17110</span><span>MH</span><span>1973</span><span>PLC</span><span>019786</span></span><span class="mute">Listing, industry, state, year, company type, registration number.</span></div>`;
    return;
  }
  const good=rows.filter(r=>r.ok).length,counts={all:rows.length,ok:good,bad:rows.length-good},names={all:"All",ok:"Valid",bad:"Not valid"};
  document.querySelectorAll("[data-f]").forEach(b=>{const f=b.dataset.f;b.textContent=`${names[f]} (${counts[f]})`;b.setAttribute("aria-pressed",f===filter)});
  const shown=rows.filter(r=>filter==="all"||r.ok===(filter==="ok"));
  $("out").innerHTML=shown.slice(0,limit).map(card).join("")||`<p class="empty">No numbers in this group.</p>`;
  $("more").hidden=shown.length<=limit;
  $("more").textContent=`Show more (${shown.length-limit} left)`;
}

function run(){
  const seen={};rows=[];limit=100;filter="all";
  $("in").value.split("\n").forEach((text,i)=>text.split(/[,;\t]/).forEach(v=>{
    if(!v.trim())return;
    const r=check(v.trim());r.line=i+1;
    if(seen[r.id])r.dup=seen[r.id];else seen[r.id]=r.line;
    rows.push(r);
  }));
  draw();
  if(!rows.length)$("in").focus();
}

$("go").onclick=run;
$("in").onkeydown=e=>{if(e.key==="Enter"&&(e.ctrlKey||e.metaKey))run()};
$("in").onpaste=()=>setTimeout(run);
$("ex").onclick=()=>{$("in").value="L17110MH1973PLC019786\nAAA-1234\nU72200KA2015PTC08251\nU74999XX2030PTC000001";run()};
$("clr").onclick=()=>{$("in").value="";run()};
$("more").onclick=()=>{limit+=100;draw()};
document.querySelectorAll("[data-f]").forEach(b=>b.onclick=()=>{filter=b.dataset.f;limit=100;draw()});
$("csv").onclick=()=>{
  const keys=["Kind","Listing","State","Year of incorporation","Company type"];
  const q=v=>`"${String(v??"").replace(/^[=+\-@]/,"'$&").replace(/"/g,'""')}"`;
  const data=[["Line","Input","Valid",...keys,"Problems","Notes"],...rows.map(r=>[r.line,r.raw,r.ok?"Yes":"No",...keys.map(k=>r.ok?r.f[k]:""),r.errors.join(" "),r.notes.join(" ")])];
  const a=document.createElement("a");
  a.href=URL.createObjectURL(new Blob(["\ufeff"+data.map(d=>d.map(q).join(",")).join("\r\n")],{type:"text/csv"}));
  a.download="cin-check.csv";a.click();
};
draw();
</script>
</body>
</html>

```

### <a id="artifact-create-file-mnt-user-data-outputs-readme-md"></a>README.md

# CIN and LLPIN checker

A single static page (`index.html`). No build step, and pasted data stays in the browser.

## Format

CIN, 21 characters: listing (L/U), 5-digit industry code, 2-letter state, 4-digit year, 3-letter company type, 6-digit registration number.

LLPIN: 3 letters, hyphen, 4 digits. It does not encode state or year.

## Judgement calls

- "Valid" means the format is correct, not that the entity exists.
- GOI and SGC do not say whether a company is public or private.
- A missing LLPIN hyphen is accepted and noted.
- Listed OPC or private company is flagged, not rejected.
- Foreign company (FCRN) and foreign LLP numbers are not supported.

## Sources to verify against

The company type codes were checked against secondary guides, for example https://www.indiafilings.com/learn/cin-number-meaning and https://www.bajajfinserv.in/what-is-cin. State codes and the LLPIN format come from AI model knowledge and still need checking against MCA records.
