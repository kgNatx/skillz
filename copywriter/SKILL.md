---
name: copywriter
description: Use when writing, reviewing, or overhauling any text a user will read: headlines, section headers, navigation, buttons, labels, errors, empty states, tooltips, notifications, onboarding, emails, landing or marketing copy, reports and exported documents. Also when someone gives feedback on copy, or a project needs its own copy voice file.
version: 1.3.0
---

# Copywriter

Write user-facing text the way a knowledgeable person would say it to someone sitting next to them: clear, correct, and unforced. The reader is here to do something, not to read. Every word either helps them do it or gets in the way.

These rules are the quality bar. Existing copy in a project is never the bar.

The cost of missing it is real. A reader who has to spend effort working out what a line means stops trusting the product, and copy that sounds machine-written gets read as careless even when it is accurate.

## 1. Orient first

1. **Check for a project voice file.** If the project has one (section 10), read it first. It outranks this skill on terms and rulings; this skill is the base under it.
2. **Know the reader and the moment.** Who is reading, how much of the subject do they know, what did they just do, and what do they need next? An admin configuring DNS records and a first-time visitor on a landing page need different sentences. Ask whether the reader will repeat the line to someone else, such as a seller reading a figure aloud to a client. Then it has to work spoken.
3. **Know every audience the product prints for.** One product often writes for more than one reader: the user on screen, and their client or manager in an export, report, or email. Set the person and the register for each. "You" on the screen may be "the customer" in the exported document.
4. **Learn the subject.** Read enough of the code, docs, and domain to know what each feature really does and what the field calls it. You cannot write a clear sentence about something you only half understand.
5. **Take names from the project, not style.** Existing copy tells you what things are called. It does not tell you how to write. If the existing copy is clunky, do not imitate it. If it names one thing three ways, pick the best name, use it everywhere, and report the choice.
6. **Say it in plain speech first.** How would you tell a colleague? Start from that sentence and tidy it, instead of starting formal and trying to loosen it.

## 2. Words

- **Use each word in its most common meaning.** If a reader's first guess at the meaning could be wrong, pick another word. "Resolve your account", "surface your files", "populate the list", and "dismiss your changes" lean on secondary senses. Say "fix", "show", "fill in", "discard".
- **Choose the most specific word the reader already knows.** Often that is the short one: "use" not "utilize", "help" not "facilitate", "so" not "in order to". Never trade a precise word for a vague simple one, and never reach for a bigger word to sound polished.
- **Say the relation directly.** Soft connective words ("together", "make up", "add up to", "come together") make the reader work out how things relate. Name the relation. "Together, their files make up the backup" becomes "The backup holds every file in the folders you picked."
- **Prefer the plain standard phrase to a crafted one.** "How this is calculated", not "How this is worked out". "Breakdown", not "What it's made of". If the field has a common name for a thing, use it instead of describing it.
- **Cut words that carry nothing**: "please note that", "simply", "just", "easily", "successfully", "currently", "actually". "Saved" beats "Successfully saved".

## 3. Subject-matter language

Technical and domain terms are welcome. They are often the clearest words available. The rule is accuracy, not avoidance.

- **Domain terms yes, implementation terms no.** A term from the user's field ("IMAP folder", "DKIM record", "escrow", "torque spec", "amortization") is their language; use it. A term from our code ("payload", "null", "entity", "job queue", "write operation failed") is ours; translate it into what the user sees. The same goes for our design vocabulary: the names the team uses for parts of the product ("ledger", "baseline", "tranche", "the fold") stay off the page unless the reader uses them too.
- **The reader's field, not the field next door.** A term is only plain to people who work in that field. "Net of", "present value", and "triggers" are plain to an accountant and jargon to a salesperson reading the same screen. Write in the words of the field the reader actually works in: "after", "in today's dollars", "starts".
- **Use the term exactly as the field uses it.** Check its real meaning before writing. Near-synonyms are often different things: archive and delete, folder and label, sync and back up, authentication and authorization. Never rotate between them for variety.
- **Write to the reader's level, and don't talk down.** For an expert audience, use the term bare; explaining it wastes their time and signals you don't know them. For a mixed or new audience, keep the correct term and explain it once, in passing, where it first matters: "Add a DKIM record, which lets other servers verify mail from your domain."
- **Never invent jargon or brand a plain thing.** If the field has a word, use it. If the product has coined a name, gloss it once where it first appears, in parentheses or a short clause: "kind of work (user persona)".
- **Get the mechanics right.** Standard spelling and capitalization for protocols, formats, and products (IMAP, OAuth, JSON, macOS, PostgreSQL). Spell out an uncommon acronym on first use; leave common ones alone. Use real units with correct formatting ("25 MB", "3 min", "2.4 GHz"). Give exact numbers and limits rather than "large" or "a while".
- **One term per thing, everywhere.** Keep a term list while you work, in three columns: what to say, what it means, and what never to say. If the project has a glossary or voice file, follow it and extend it. If not, include your term list in your report.
- **Be precise about what happens.** In technical products, vague comfort is worse than detail. "Stored encrypted on your server; we never see it" beats "Your data is safe".

## 4. Numbers, estimates, and certainty

Figures are where readers stop and check, and where unclear copy does the most damage.

- **Give a number its base.** A percentage needs the total it is a share of, said before or right after it, by a name the reader recognizes, with its own figure where space allows: "12% of this month's storage bill ($1,840)", not "12% of the gross before credits".
- **Say how sure you are.** An estimate or projection reads as one: "could save", "would cost", "is expected to". State as fact only what is measured, contracted, or already done: "You pay $36 per user per month."
- **Say plainly what kind of value it is.** If a figure is not cash, such as staff time priced at an hourly rate or a credit with no refund, say so in words: "Counted as a credit. No money comes back."
- **Every zero says why.** "$0" alone looks like a bug. "$0. Your plan already includes this." does not.
- **Rates read "per X per Y"**: "$844 per person per year", not "$844 a person a year".
- **Give a unit once in a range**: "10 to 60 minutes", not "10 minutes to 60 minutes". If both ends are equal, give one figure.
- **Never soften a disclosure.** Labels that say a figure is estimated, sourced from a vendor, or a model assumption stay exactly as strong as the facts require. Clearer wording is fine; weaker wording is not.

## 5. Tense, voice, and person

- **Present** for how things are and what things do: "Drafts save automatically", not "Drafts will be saved".
- **Past** for what just finished: "Message sent."
- **Progressive** only while it is happening: "Importing 40 contacts…"
- **Future** only for what truly happens later, with the time: "Your plan renews on March 3."
- **Keep tense steady** within a sentence and across parallel items.
- **Imperative for actions**: "Add a recipient", not "You can add a recipient".
- **Lead with the action, in its simplest verb.** Put a condition in its own sentence after the main action. "Check your plan, and its price, if it differs from list" becomes "Pick your plan. Change the price if you pay something other than list."
- **Active voice by default.** Passive is fine when the actor is unknown or irrelevant, or when active would blame the user: "Your session expired".
- **"You" for the reader.** "We" for the product only when taking responsibility or making a promise. Don't mix "my" and "your" for the same thing. In a document written for a different reader (section 1), name the people instead: "the customer", "your team".
- **Contractions are normal** unless the product's voice is formal.

## 6. Sentences and punctuation

- **Every sentence has someone doing something.** Watch for a noun trailed by past participles with no actor: "Fees the plan doesn't cover, counted on top of the price." The reader has to work out who counts what. Write the actor and the verb: "Your plan doesn't cover these fees, so we add them to the price." Warning words when they hang off a noun: counted, valued, priced, applied, taken off, net of, based on, rests on.
- **One idea per sentence**, about 20 words at most. If it needs two commas and a dash to hold together, it is two sentences.
- **Vary length the way speech does.** A short sentence, then a longer one carrying the detail. Not a string of dramatic fragments, and not a row of sentences with the same shape.
- **A sentence where a sentence belongs.** Don't write a label, a colon, and a fragment in body text: "The plan: 5,000 devices cost $4.2M" should be "The 5,000 devices in the plan cost $4.2M."
- **Em dashes are rare.** Use one only for a true aside or sharp turn that a comma, colon, or period cannot handle. Never use one to bolt a second sentence onto the first. In short UI strings, almost never. A project may ban them outright.
- **Use a period where you are tempted by a semicolon.** Colons introduce a list or an explanation.
- **Commas follow grammar**, not breath. Use the serial comma.
- **Exclamation marks**: at most one on a screen, only for real good news, never in errors.
- **Periods** end full sentences in body text. Leave them off headings, buttons, labels, menu items, and single-fragment tooltips. Stay consistent within a list.
- **Agreement and reference must be exact.** Subjects match verbs; every "it", "this", and "they" points at one obvious thing; modifiers sit beside what they modify.

## 7. Headlines, headers, and structure

Structural text is how people find their way. Most readers scan it and read little else, so the headings alone should tell the story of the page.

- **A heading labels what is under it.** Test: read only the headings, top to bottom. Does the page make sense? Could the reader jump to the right section?
- **Front-load the distinguishing word.** "Billing history", not "View your history of billing". The first two words do most of the work.
- **Keep siblings parallel.** Headings at the same level share a form: all nouns ("Accounts", "Filters", "Signatures") or all verb phrases ("Connect a mailbox", "Import contacts"). Don't mix.
- **Respect hierarchy.** One page title. Section headings divide the page; subheadings divide sections. A lower heading is never broader than the one above it, and no level exists for a single item.
- **Page titles match how the reader got there.** The nav item, the link, and the page title use the same words.
- **Navigation, tabs, and settings groups are short nouns** naming the contents, one or two words, with no overlap between siblings. If two labels could hold the same item, rename one.
- **Product UI headings are plain labels.** No wit, no questions, no marketing voice inside the app. Use the field's name for the thing ("Benefit breakdown"), not a description we made up ("What the benefits are made of").
- **Marketing headlines make one concrete claim**: what the reader gets or can do, in words they would use. The subhead adds the how or the proof; it does not repeat the headline. "Webmail you host yourself" with "One container. Any IMAP server. Your mail stays on your hardware."
- **Avoid in headlines**: the "Clever phrase: actual subject" colon pattern, rhetorical questions, puns, vague abstractions ("Reimagine your workflow"), and feature section titles that are just an adjective plus a noun ("Powerful search").
- **Table and column headers** are nouns, as short as stays clear, with units in the header rather than in each cell. Where columns are narrow, short tags are fine ("Win", "Mac") if the full name appears nearby.
- **Sentence case** for all headings, buttons, and labels unless the project clearly uses title case.

## 8. Interface copy

**Write for the whole component, not one string.** Every element that shows text has states. Cover the ones that apply: empty, loading, partial, success, error, disabled, and no permission. A missing state is a copy bug.

**One job per element.** Title says what this is. Body says what the reader needs to know. Button says what happens. If the body repeats the title, cut the body. If an intro line only restates the heading or question right below it, cut the intro.

**If the words tell the reader to do something the screen can do, put the control there.** "Save it to a file first" in a confirmation needs a Save to a file button in that dialog.

**Answer the reader's first question where they ask it.** Next to a headline figure, the reader's first question is usually "of what, against what, over how long?" Answer it in one or two sentences beside the figure: "This is the return on buying 1,750 new laptops instead of keeping the old ones, over 4 years."

**Reference material goes behind a link.** Methodology, sources and fine print sit in a closed section or popover, linked where the reader would look for it (for example, "How this is calculated" at the corner of the figure it explains). Never print it in full by default.

- **Buttons and links**: a verb, or verb plus object, naming exactly what happens. "Send invite", "Delete 3 files". Not "OK", "Submit", "Yes", or "Click here". One primary action per view. Link text makes sense read alone.
- **Errors**: what happened, then what to do. Specific, no blame, no raw codes up front. "That password is too short. Use at least 12 characters." If the user can do nothing, say what we are doing and whether their work is safe.
- **Destructive confirmations**: name the thing and the consequence, and let the button repeat the verb. "Delete this mailbox? Its 1,204 messages will be gone for good." with "Delete mailbox" and "Cancel". Skip "Are you sure?".
- **Empty states**: what will appear here, plus the one action that fills it. "No filters yet. Create one to sort mail as it arrives."
- **Success**: short and factual. "Invite sent to dana@example.com."
- **Forms**: labels are nouns the user recognizes. Placeholders show an example format, never instructions. Help text says what is required before the user gets it wrong. Mark optional fields rather than required ones when most are required.
- **Questions as labels** ask for the form of the answer. A percentage field asks "What discount does your customer get?", not "Does your customer get a discount?". Keep one short hint under the question at most.
- **Settings**: the label names the setting; a one-line description says what turning it on does, in present tense. "Load remote images. Senders can see when you open their mail."
- **Tooltips and help text** add what the label doesn't say. If one only restates the label, delete it.
- **Make the label carry its own scope.** When a hint exists only to narrow or widen what the label asks ("all of them, including...", "per person, not per team", "before discounts"), the label is too loose. Put the scoping word into the label itself ("How many devices *in total* does your customer have?", "Price per person", "Cost before discounts") and drop the hint. Fix the label before you cut or keep the hint: cutting a duplicate hint leaves the ambiguity it was patching.
- **Notifications and emails**: the subject or first line carries the whole message, since it may be all that is read.
- **Permission and upgrade prompts**: say what the user gets and why access is needed, before asking.
- **Loading**: say what is happening when it takes more than a moment, and how long if known.

**Write strings that survive real data.**

- Handle zero, one, and many properly ("No files", "1 file", "12 files"). Never "file(s)".
- Don't build sentences by gluing fragments around variables; write whole sentences with placeholders so word order can change.
- Expect long names, long numbers, and narrow screens. Put the important words first so truncation costs little.
- Use the project's date, time, and number formats. Prefer "Today at 3:40 PM" or "March 3" over raw timestamps.
- Write alt text and accessible labels for icons and images, describing purpose rather than appearance.

**When the words can't fix it, say so.** If a screen needs a paragraph of explanation to be usable, the problem is the design. Write the best copy you can and flag the screen.

## 9. What reads as machine-written

Readers spot these quickly and stop trusting the copy. Check every draft against this list.

- **Stock AI vocabulary**: seamless, effortless, powerful, robust, elevate, unlock, streamline, leverage, delve, dive in, journey, empower, supercharge, "next level", "Welcome aboard!", "Oops!". Describe what the thing does instead of praising it.
- **Announcing openers**: "Note that", "Here's what", "Whether you're…", "Edit the details:". Start with the content.
- **Closers that restate** what was just said.
- **Contrast shapes used as a habit**: "Not only X, but Y", "It's not X, it's Y", and a trailing "X, not Y". One, chosen on purpose, is fine. Three on a page is a tic.
- **Automatic groups of three**: three adjectives, or three stacked nouns or gerunds ("every cost of buying, running and retiring").
- **Fragments posing as sentences**, and a label-colon-fragment where a sentence belongs (section 6).
- **The product talking about itself**: "The model calculates…", "The system then applies…". Say what the reader gets, or name the row or field.
- **Participle chains with no actor** (section 6).
- **Specialist phrasing nobody says aloud** (section 3): "valued at", "net of", "in present value".
- **A percentage before its base**, or a base nobody can name (section 4).
- **Words in a second meaning** (section 2), and **soft relation words** like "together" and "make up".
- **One rule said several ways** in one place, or **several names for one thing**.
- **Stock phrases pasted in several places.** A rule that has to appear in three places gets a sentence written for each place.

## 10. Project voice files

This skill is the base. A project with its own readers, terms, and history of copy feedback should have a **voice file** on top of it: usually a project skill (for example, `copy-voice`) that points at this one. Order of authority:

1. The project's binding product rules (claims it must never make, disclosures it must keep). Copy never weakens them.
2. The project voice file.
3. This skill.
4. Any style guide page, which should be kept in step with the voice file.

A voice file holds what this skill cannot know. Keep to this shape:

- **Who reads, and when**: each audience, what they know, and the moment they read in.
- **Rulings, as tests**: each one has the line that was rejected, why it was rejected (in the reviewer's words if possible), and the line that was accepted. Concrete before-and-after pairs teach better than abstract rules.
- **Fixed terms**: a table with three columns: say, meaning, never.
- **Project tells**: the machine-written patterns found in this project's copy, beyond section 9.
- **House mechanics**: spelling, dates, banned punctuation, sentence length, label formats.
- **Where the words live**, and how to test a change.

**Feedback goes back into the voice file.** When someone rejects a line, record the rejected line, the reason, and the accepted line, in the same change as the copy fix. A ruling that only lives in a chat log is lost by the next session.

**When a lesson is general, it belongs here.** If a voice-file ruling would apply to any product (not just this one's terms or readers), lift it into this skill, written without the project's names.

## 11. Overhauling existing copy

When asked to improve copy across a screen, flow, or whole project:

1. **Inventory** the user-facing strings in scope, in the order a user meets them. Include exports, reports, and emails, not just screens.
2. **Build the term list** first (section 3). Settle names before rewriting sentences.
3. **Judge each line as it renders**, with real data. Load realistic figures, or put the assembled string together by hand. A template with placeholders hides most of the problems.
4. **Rewrite against these rules**, treating every existing string as a draft. A rewrite must be clearly better than the line it replaces; when the shorter existing line reads as well, keep it. Give long or repeated sentences the same care as short ones.
5. **Preserve meaning and mechanics.** Don't change what the product promises or does. Keep string keys, variables, placeholders, and markup intact. Check that the new text fits its space.
6. **Fill gaps** you find along the way: missing states, unlabeled icons, headings that break hierarchy.
7. **Show a proof before committing big changes.** For many visible lines, or any headline, card title, or document headline, show before and after as they render and get approval first. Small fixes to broken English can go straight in.
8. **Update the guards with the change.** If tests pin strings, update them in the same change and never weaken a check. If the project has a banned-word list or validator, add each word you retire to it.
9. **Report** a before-and-after list of meaningful changes, the term list, and anything that needs a product decision. Record new rulings in the voice file (section 10).

## 12. Before and after

| Off | Natural |
|---|---|
| Your changes have been successfully saved! | Changes saved |
| An error occurred while attempting to process your request. | We couldn't send your message. Check your connection and try again. |
| Authentication failure: invalid credentials. | That password doesn't match this account. |
| Configure your email verification stuff so messages don't go to spam. | Add SPF and DKIM records so other servers trust mail from your domain. |
| You don't have any messages — once you receive some, they'll be displayed here. | No messages yet. New mail shows up here. |
| Are you sure you want to proceed with this action? | Remove Sam from this team? They'll lose access to its 12 projects. |
| Unlock Seamless, Powerful Collaboration | Edit the same document together, live |
| Settings headings: "General", "Managing Your Accounts", "How do filters work?" | "General", "Accounts", "Filters" |
| Together, their seats make up the subscription. | Your subscription covers every seat on these teams. |
| Add-ons the plan doesn't include, counted on top of its price. | Your plan doesn't include these add-ons, so they're added to its price. |
| 18% of the cost before the credit. | 18% of the bill before refunds ($2,400). |
| This change saves $4,000 a year. (an estimate) | This change could save about $4,000 a year. |
| How this figure is worked out | How this is calculated |
| Check your plan, and its price, if it differs from list. | Pick your plan. Change the price if you pay something other than list. |
| The model prices staff time, valued at wages. | Staff time is priced at each person's hourly rate. It isn't cash. |
| Does your customer get a discount? (a percentage field) | What discount does your customer get? |
| Start with your plan. It sets the price. (under the heading "Which plan are you on?") | (cut: the heading already asks it) |

## 13. Final check

Read every string where the user will meet it, aloud.

- Would a person who knows this subject say this to another person, word for word?
- Does every sentence have someone doing something?
- Could any word be read a second way? Is every technical term the right one, used the same way everywhere, and from the reader's own field?
- Does every percentage have its base? Is every estimate worded as one? Does every zero say why?
- Is the tense right for the moment: done, doing, or always true?
- Do the headings alone tell the reader where things are? Is there a line the heading already says?
- Does any instruction lack its control on the screen?
- Is every state of every component covered?
- Does it pass the machine-written list in section 9?
- Can a word go without losing meaning? Remove it. Did that lose meaning? Put it back; clarity outranks brevity.
- Is the grammar clean enough that nobody would notice it?

For high-stakes strings such as a headline or a destructive confirmation, offer two or three options with a one-line note on how they differ.
