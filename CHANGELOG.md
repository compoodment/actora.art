# Changelog

Public release notes for actora.art.

This changelog is visitor-facing. Private implementation, operations, and remediation details are not documented in the public repo.

## 0.3.112 - 2026-12-25

- Adding or removing a passkey now asks for one you already have.
- Account says when a passkey was last added or removed, and what to do without one.
- After a restore from a backup, deleted accounts stay deleted. The privacy statement says what can come back.
- actoraOS is now `0.3.112`.

## 0.3.111 - 2026-12-25

- The privacy statement names the short technical report that Space (space.actora.art) sends during a test of one week, and how long it is kept.
- actoraOS is now `0.3.111`.

## 0.3.110 - 2026-12-25

- The guides and the privacy statement say what the site does today: upload limits, how long a sign-in lasts, what Aurora remembers, what a report keeps, and everything your browser stores.
- The privacy statement explains what our relay server does for Space (space.actora.art).
- Files in a profile you have not published are open only to you, no longer to administrators who have the address.
- Two old notes that the site once stored in your browser are removed on your next visit.
- actoraOS is now `0.3.110`.

## 0.3.109 - 2026-12-22

- The privacy statement now says what Space (space.actora.art) keeps in your browser: your settings, and prepared maps of planets and moons so they load faster next time.
- Security updates to the tools the site is built with.
- actoraOS is now `0.3.109`.

## 0.3.108 - 2026-12-18

- Your signed-in conversations, profile, social records and preferences stay until you remove them or delete your account. Everything the site keeps to run itself, and every backup copy, is gone within 183 days of being created.
- actoraOS is now `0.3.108`.

## 0.3.107 - 2026-12-18

- Recovery keys made before the November recovery update no longer work, and the reminders to replace them are gone.
- actoraOS is now `0.3.107`.

## 0.3.106 - 2026-12-17

- Security updates to the tools the site is built with.
- actoraOS is now `0.3.106`.

## 0.3.105 - 2026-12-01

- Everyone signs in once after this update: the sign-in cookie got a stricter name and kind.
- Small fixes behind the scenes.
- actoraOS is now `0.3.105`.

## 0.3.104 - 2026-11-21

- Everything the site keeps about you behind the scenes, backups included, is now gone within six months. Logs no longer keep error text or request details. The privacy statement says what stays public on purpose, how long each thing is kept, and that emails are kept only as long as needed to answer them.
- actoraOS is now `0.3.104`.

## 0.3.103 - 2026-11-19

- AI training isn't allowed on this site: crawlers that collect pages to train AI models are refused. Search engines and AI search tools are still welcome.
- Signing out in one tab no longer makes another tab's next action fail with a server error.
- actoraOS is now `0.3.103`.

## 0.3.102 - 2026-11-18

- New recovery keys are made in your own browser; the site keeps only what it needs to check them, never the key itself.
- If you still have an older recovery key, Account and sign-in remind you to make a new one before the old one stops working.
- You get a notification when your recovery key changes.
- When you recover an account in the terminal, you're signed in after you've saved the new key.
- If you paste a recovery key into the terminal by mistake, it isn't shown or saved.
- actoraOS is now `0.3.102`.

## 0.3.101 - 2026-11-18

- Behind the scenes: clearer notes for Aurora about pictures from earlier in a chat, and better error logging. Nothing changes on the pages.
- actoraOS is now `0.3.101`.

## 0.3.100 - 2026-11-16

- Behind the scenes: the site's old unencrypted entrance is closed; everything goes over HTTPS. Nothing changes on the pages.
- actoraOS is now `0.3.100`.

## 0.3.99 - 2026-11-15

- Guests see how many messages all guests have left today, and a clear message when they're used up.
- When a text file is too long, you're told only the first 40,000 characters were read.
- When you sign in or out in another tab, Aurora's chat says why it closed.
- A dropped connection now says so, instead of "cut off".
- Aurora's own memory notes that didn't save no longer show an error line.
- actoraOS is now `0.3.99`.

## 0.3.98 - 2026-11-14

- When you ask Aurora to try again on a picture, she knows it's the same picture and reads it again carefully instead of guessing.
- The "memories used" list stays on screen and scrolls when it's long.
- actoraOS is now `0.3.98`.

## 0.3.97 - 2026-11-14

- Aurora is told the truth when something didn't work: when a picture or file can't be read whole, when an earlier attachment is no longer available, when the guests' daily searches are used up, or when a search request is too long. She says what she couldn't do instead of guessing.
- Aurora looks at your pictures herself, and while a chat is open she can look at them again when you ask a follow-up ("try again", "what does the second line say"). The site still doesn't keep your pictures.
- Aurora always keeps your saved preferences (like what to call you) in mind, not only when you mention them, and asks which memory you mean when several match.
- Aurora can read further into long pages on this site, and retries once when her AI provider is briefly busy.
- actoraOS is now `0.3.97`.

## 0.3.96 - 2026-11-14

- The block question now says you won't see each other's profiles or guestbook notes (it said "comments").
- In the terminal's Aurora chat, the keyboard focus ring around a reply's steps is no longer cut off on the left.
- On the Wall, the keyboard cursor's ring has a thin dark edge so it stays clear next to a white cell, also in erase mode, and it no longer gets cut off when the Wall scrolls.
- Aurora reads the text in a picture first, word for word, and tells you when a picture has more text than she could read instead of guessing.
- actoraOS is now `0.3.96`.

## 0.3.95 - 2026-11-14

- Small fixes so things match across the site: the terminal's chat list shows times and days the way Aurora's page does, and a downloaded chat is dated like the rest of the site.
- The guestbook calls entries "notes" everywhere (it said "comment" in a few places).
- Typing `logout` while the terminal is busy now says to try again in a moment; after an unknown command the cat looks puzzled instead of happy.
- Keyboard focus rings are the same width everywhere, and a few line spacings now match the rest of the site.
- The Wall no longer briefly shows an old guest tool choice to a signed-in visitor.
- actoraOS is now `0.3.95`.

## 0.3.94 - 2026-11-14

- Behind the scenes: the site's page code is tidied, and each page now loads the shared styles once instead of twice. Nothing changes on the pages.
- actoraOS is now `0.3.94`.

## 0.3.93 - 2026-11-14

- Behind the scenes: unused code removed, repeated code shared, and a few tests made stricter. Nothing changes on the pages.
- actoraOS is now `0.3.93`.

## 0.3.92 - 2026-11-13

- Behind the scenes: the last few internal helpers are tidied up. Nothing changes on the pages.
- actoraOS is now `0.3.92`.

## 0.3.91 - 2026-11-13

- Behind the scenes: the terminal and Wall code is split into smaller parts. Nothing changes on the pages.
- actoraOS is now `0.3.91`.

## 0.3.90 - 2026-11-13

- Behind the scenes: a few small internal helpers are tidied up. Nothing changes on the pages.
- actoraOS is now `0.3.90`.

## 0.3.89 - 2026-11-13

- Behind the scenes: the friends and blocks code is split into smaller parts. Nothing changes on the pages.
- actoraOS is now `0.3.89`.

## 0.3.88 - 2026-11-13

- Aurora no longer talks about error codes when a memory she tried to save on her own is refused; she lets it go and answers you.
- actoraOS is now `0.3.88`.

## 0.3.87 - 2026-11-12

- Behind the scenes: the last part of the admin code is split up. Nothing changes on the pages.
- actoraOS is now `0.3.87`.

## 0.3.86 - 2026-11-12

- Behind the scenes: the admin code is split into smaller parts. Nothing changes on the pages.
- actoraOS is now `0.3.86`.

## 0.3.85 - 2026-11-12

- Behind the scenes: test code no longer ships with the site. Nothing changes on the pages.
- actoraOS is now `0.3.85`.

## 0.3.84 - 2026-11-12

- Behind the scenes: the site's tools are updated. Nothing changes on the pages.
- actoraOS is now `0.3.84`.

## 0.3.83 - 2026-11-12

- Behind the scenes: the site and its public guides are now prepared together for each release. Nothing changes on the pages.
- actoraOS is now `0.3.83`.

## 0.3.82 - 2026-11-12

- Behind the scenes: repeated code is shared, with nothing changed on the pages. Returning to a tab checks your sign-in straight away.
- actoraOS is now `0.3.82`.

## 0.3.81 - 2026-11-12

- Account has a relationships list: your friends, including accounts that are no longer available, and the people you blocked, with unfriend, block and unblock.
- The old profiles' stored content and uploads are deleted. Account pictures and status lines stay.
- Pages load as normal pages; the footer redraws on each one.
- Aurora searches what you ask, your own details included; "search that" can search what she just said. She never adds things from your memories or older messages on her own, and never searches a password, key or code. She understands more ways of saying yes, can save harmless facts that mention passwords or payments, and can reword a memory.
- Long PDFs: Aurora reads the first pages and says which.
- You can erase your own Wall marks at any time; status lines can be 100 characters; display names can have joined emoji; profiles can link an email address; any badge can be hidden.
- actoraOS is now `0.3.81`.

## 0.3.80 - 2026-11-12

- Profiles have a new page. Owners edit it in place, change their picture and status line, make their own badges and choose whether the actoraOS badge shows. Visitors can send a friend request, block or report from the page.
- Old profile addresses no longer show old profile content, and Aurora, reports and account pictures follow the same rules as the page: nothing from a private profile, and nothing across a block.
- The tab icon's ear twitches once when a new notification arrives.
- Aurora's page and terminal share one engine. The PDF reader loads only when you attach a PDF.
- Fixes across the site: the footer bar is solid, the Wall's tools sit above it on phones, the bell's panel is one box, and Aurora's chat list and scroll arrow fit on phones.
- actoraOS is now `0.3.80`.

## 0.3.79 - 2026-11-11

- A new look across the site: pages sit on one frame with the cat in the corner and their own side menu, and every dialog, button and notice is shared.
- The docs have a search, and their front page holds the credits, how to reach computment and the recent changes.
- The account page, the Wall's tools, the admin page and the Aurora page are redesigned. Aurora's memory and instructions are pages of their own.
- On phones, the cat's ears in the footer take you home.
- The privacy statement is shorter in four places and points to Aurora's memory page.
- actoraOS is now `0.3.79`.

## 0.3.78 - 2026-11-11

- Buttons, fields, switches and tags are the same on every page: 32 px tall (44 px on phones), dashed when they can't be used, and no amber.
- The site no longer counts page views, no longer asks every open page which page it's on, and no longer keeps a badge history. What it had stored of these is deleted.
- actoraOS is now `0.3.78`.

## 0.3.77 - 2026-11-11

- One set of colours and text sizes on every page: nothing is smaller than 12 px, corners are square, greys and reds are fewer and match, and keyboard focus shows the same white ring everywhere.
- actoraOS is now `0.3.77`.

## 0.3.76 - 2026-11-11

- Clearer, shorter wording across the site. Everything is in lowercase, and Aurora is "it".
- The privacy statement is clearer: featured friends, signing out in the terminal, how many notifications are kept, and shorter paragraphs.
- Back and forward in the footer lose their dotted underline when there's nowhere to go.
- Signing in or out in one tab updates the site's other open tabs, except profile pages, which follow with the new profile pages.
- Stricter rules in the browser about what scripts may change on the page, a first step towards encrypting your data.
- Error messages are short fixed sentences.
- Your account details stay hidden while the site checks who's signed in.
- Guest chats are deleted 3 days after their last message.
- actoraOS is now `0.3.76`.

## 0.3.75 - 2026-11-10

- New terminal commands: `logout` signs out this browser, `logout --others` every other one, and `logout --everywhere` all of them. `sessions` lists where you're signed in.
- Friends and blocks in the terminal: `friends`, `friend add`, `accept`, `decline` and `cancel <name>`, `unfriend`, `block`, `unblock` and `blocks`. Unfriending, blocking and signing out everywhere ask first.
- `help` lists the everyday commands and `help --all` every one. Commands with options explain them with `--help`.
- Sign-out buttons on the account page and the accept and decline buttons in notifications now open the terminal with the command typed. Nothing happens until you press Enter.
- A new logo: the terminal's cat. The tab icon is its ears.
- The 404 page has the cat in a box.
- Each page has its own link preview.
- The docs moved onto the site at actora.art/docs, with every release's changes. The info page and the privacy statement live there now; their old addresses still work.
- The docs are rewritten to be shorter and clearer.
- actoraOS is now `0.3.75`.

## 0.3.74 - 2026-11-10

- Saves that change several things at once now finish completely or not at all, even if the server stops halfway.
- actoraOS is now `0.3.74`.

## 0.3.73 - 2026-11-10

- When a page breaks, the site can send a small anonymous error report so problems get found. It never includes what you type, conversations, full page addresses or who you are, is kept for seven days and never goes into backups.
- You can switch error reports off on your account page, or, without an account, for your browser on the privacy page. The privacy statement explains it in a new section.
- Deleting your account now also clears your name from older chat and profile visit records.
- actoraOS is now `0.3.73`.

## 0.3.72 - 2026-11-10

- When you block someone, they no longer see your profile, guestbook or photos, and you no longer see theirs. The page refreshes right after you block or unblock.
- Someone you blocked can still find and remove notes they left in your guestbook earlier, and nothing else of yours.
- Featured friends hide across a block, and Aurora won't describe a profile across one either.
- Your block list shows usernames only.
- Aurora's help card opens only when you ask for it: the help button or `?`.
- The bell's panel is called "notifications", fits its content, and your own sent friend request no longer counts as new.
- The info page is laid out again: each card is only as big as its text, and each recent change shows its first point with a "more" button that opens the rest as a list.
- The account page says "edit profile" and opens the editor, shows your passkey count once, and "open terminal to sign out" takes you to the terminal.
- Terminal help fits on phones, and touch screens no longer show keyboard hints.
- The page for a removed account has the normal frame and a way back home.
- Crawler table headers are in normal case, and the close button on Aurora's help card is easier to tap.
- actoraOS is now `0.3.72`.

## 0.3.71 - 2026-11-10

- Coming back to the site from another window no longer swallows your first click or makes the page blink.
- Changes you make are tied to the account the page was opened with. If you signed in as someone else in another tab, the page reloads instead of acting as the other account.
- Pop-ups are centred and styled everywhere, and the site's own confirmation replaces the browser's boxes, including before you block someone.
- Addresses that don't exist get a proper "page not found" page.
- Dates are written the same way everywhere, and failed loads show one "couldn't load, try again" line.
- Faint text is easier to read, and on phones the footer takes one row.
- The bell confirms when you accept a friend request, and only marks notices you've seen as read.
- Sign-in errors are plain sentences instead of codes, and the profile badge fits its box.
- Aurora links to profiles at their real address and can read the bio of profiles made with the current editor.
- Messages to Aurora and paint on the Wall are tied to the account the page was opened with too.
- actoraOS is now `0.3.71`.

## 0.3.70 - 2026-11-10

- Fixed a fault that could switch off Aurora's saved memories after a restart. It happened when a memory she saved herself was later marked as coming from a chat that read a file or page.
- Aurora's reply as you watch it now always matches the saved reply, down to the spaces, including the message shown when she could not finish an answer.
- Safer updates behind the scenes: a new version of the site's pages only replaces the old one once it is complete and checked, and error messages never include stored content.
- actoraOS is now `0.3.70`.

## 0.3.69 - 2026-11-10

- A block on a network address now ends after 90 days unless it is renewed, because home addresses are passed on to other people. Blocks on accounts stay until they are lifted.
- The administration log keeps entries for at most a year.
- The privacy page now says what the relay server really sees: it passes the encrypted connection through unread, and only its firewall can note your address, for at most 30 days.
- Security reports go to actora@putment.com, also listed in the site's security.txt.
- These notes now cover the chat menu, pins, downloads, finding chats, pasting screenshots and the Wall's undo and redo, and say more precisely what is kept about guest chats and attachments.
- actoraOS is now `0.3.69`.

## 0.3.68 - 2026-11-09

- Behind the scenes: Astro, the framework the site is built with, is updated to its latest compatible version.
- actoraOS is now `0.3.68`.

## 0.3.67 - 2026-11-09

- Behind the scenes: some of the site's building blocks (Preact, the icon set and Astro's helpers) are updated to their latest compatible versions.
- actoraOS is now `0.3.67`.

## 0.3.66 - 2026-11-09

- The site's own backup copies are now removed after a year. The privacy page now says deleted data can stay in backups for about 4 years at most: up to a year on the site's computer plus up to 3 years in yearly encrypted copies at Hetzner. Before, it said copies made before site updates were kept regardless of age.
- actoraOS is now `0.3.66`.

## 0.3.65 - 2026-11-09

- Behind the scenes: the site's own backup copies are trimmed to the newest 10; older ones stay only in the offsite backup, and nothing is kept longer than 3 years. (0.3.66 corrected this: about 4 years at most in total, and emails up to 5 years.)
- actoraOS is now `0.3.65`.

## 0.3.64 - 2026-11-09

- Behind the scenes: Aurora's custom instructions are stored through one simpler piece of code, a first step towards encrypting them. Nothing changes for you.
- Backup copies of the site are never kept longer than 3 years.
- actoraOS is now `0.3.64`.

## 0.3.63 - 2026-11-08

- Behind the scenes: tidied up after features that were removed earlier (messages, music, the lab, orbits, and Space, which now lives at space.actora.art). The code and documentation now describe only today's site.
- The Info page no longer lists Three.js in the site's tools; it left with Space.
- actoraOS is now `0.3.63`.

## 0.3.62 - 2026-11-08

- Behind the scenes: the site's own server is getting ready to handle encrypted connections itself, so the relay in front of it will no longer be able to read traffic. Nothing changes for visitors yet.
- Old Aurora chats from before per-chat storage are moved into the current storage and the old files retired.
- actoraOS is now `0.3.62`.

## 0.3.61 - 2026-11-07

- Sending Aurora several pictures at once works again; before, a message with a few screenshots failed with "retry". If files are still too big together, she says so.
- You can paste screenshots and other files straight into Aurora's message box.
- Files you drop or paste while another is still loading are no longer lost, and if one can't be read, Aurora says which.
- actoraOS is now `0.3.61`.

## 0.3.60 - 2026-11-06

- Aurora can save a useful fact about you on her own, from what you wrote. Each save shows under her reply with an undo, and it is marked "saved by aurora" in memory. She never does this from websites or files, and never saves passwords, keys or sensitive details like health on her own.
- Saying yes to Aurora's offer to remember something works in many more ordinary ways, in English and Dutch.
- Retrying her reply keeps the earlier answer; flip between versions with ‹ 1/2 ›.
- Her thinking shows how long she thought.
- The chat list: right-click (or ⋯, or long-press) to rename, pin, download, archive or delete a chat; select several to archive, pin or delete them at once; drag its edge to resize it, or fold it away.
- Memory and instructions open as separate panels. You edit your message in place, code blocks have a copy button, and numbered lists are no longer cut off.
- Aurora now knows the site's current version.
- actoraOS is now `0.3.60`.

## 0.3.59 - 2026-11-06

- The Aurora page is redesigned: a calm reading column, one message box with a stop button and a context meter, and a plain list of your chats with dates and a search field.
- Settings for custom instructions and memory are simpler and quieter.
- You can now see Aurora's thinking while she works. It is not saved.
- actoraOS is now `0.3.59`.

## 0.3.58 - 2026-11-05

- Aurora understands ordinary ways of asking her to remember or forget something, like "yes, save that".
- Aurora can keep short notes of her own. Settings show them apart from what you asked her to remember, and you can delete any of them.
- A memory saved in a chat where Aurora read a website or file is labelled, so an odd one is easy to spot.
- actoraOS is now `0.3.58`.

## 0.3.57 - 2026-11-05

- Aurora keeps your memories, custom instructions and chat history after she reads a website, attachment or profile. Only the rest of that one reply is limited.
- Aurora can search the web up to three times in one reply, so refining a search no longer shows a failed step.
- Links in Aurora's replies show their full address.
- The profile menu is now just profile, edit profile, account and sign out.
- Plainer wording across the site, with "sign in" and "sign out" everywhere.
- The Aurora page no longer opens with a large empty space to scroll through.
- actoraOS is now `0.3.57`.

## 0.3.56 - 2026-11-05

- Aurora's replies no longer stop mid-sentence. She has much more room per reply, and when a long answer still runs out she carries on where she stopped, in the same reply. If a reply is ever still cut short, it says so underneath.
- In the terminal, there is now a gap between your message and Aurora's reply, and while she works it says "reading your message".
- actoraOS is now `0.3.56`.

## 0.3.55 - 2026-11-05

- New terminal command: `space` takes you to [space.actora.art](https://space.actora.art/).
- The `aurora` command's description now says "talk to aurora in the terminal".
- Aurora no longer treats a question about what she remembers as a request to save or change a memory.
- Friends and guestbooks: blocking someone keeps your controls over their guestbook comments, and profile buttons update when a friendship changes.
- Fixed: a display name could appear as a link in site notices. Links with brackets in them now work in Aurora's replies.
- The privacy page is more exact: sign-ins last 30 days after last use, guest custom instructions are sent along when Aurora replies, and how long backups and Aurora's instruction history are kept.
- actoraOS is now `0.3.55`.

## 0.3.54 - 2026-11-05

- Fixed: in the terminal, sending a message again after a lost connection could send it twice. Now it picks up the reply that was already saved.
- Fixed: if the Wall could not load your tool settings at first, you could not draw until you reloaded.
- Profile pictures and badges now have hidden photo details (like location) removed, the same as other uploads. New pictures also lose their colour profile, so some wide-colour photos may look very slightly less saturated.
- Deleting a conversation from the admin side also deletes the memories Aurora saved from it.
- Aurora gives up on a stuck provider on time instead of waiting too long.
- actoraOS is now `0.3.54`.

## 0.3.53 - 2026-11-05

- Space moved to its own site, [space.actora.art](https://space.actora.art/), with no account and nothing saved. Its old address here shows a short removed page, and earlier Space saves are deleted. The privacy page is updated.
- When you sign out, or a session ends, Aurora stops a reply in progress and saves nothing from it, and the Wall's live updates stop showing that account's marks and allowance.
- Fixed: a message with an empty list line could freeze the page.
- Fixed: resetting an Aurora conversation with two tabs open could clear the other conversation.
- Fixed: deleting a chat now also removes its copy from the older chat files.
- actoraOS is now `0.3.53`.

## 0.3.52 - 2026-11-04

- The Wall: anyone can look, drawing needs an account. Visitors who aren't signed in see the Wall with a sign-in link instead of the drawing tools. The privacy page is updated.
- Recovery keys: the site no longer holds on to a new recovery key after showing it to you. If the page loses the answer while making one, it tells you to make a new key in Account. Account also tells you when you have no recovery key you can use.
- The site's documentation is shorter and in plainer words.
- actoraOS is now `0.3.52`.

## 0.3.51 - 2026-11-04

- The site keeps less data: Aurora no longer saves the words she searches for, guest conversations are deleted after 3 days instead of 8, and coded network addresses are removed after 14 days without use instead of 30. The privacy page is updated.
- actoraOS is now `0.3.51`.

## 0.3.50 - 2026-11-04

- Aurora now shows what she is doing while she works: each step gets its own line with a short note and how long it took. When she starts answering, the steps fold into one line you can open again. Her answer appears at a calm, steady pace, with the light square after the newest word while she writes.
- The site no longer counts unique visitors. It keeps only page-view totals. The privacy page is updated.
- Cleaner wording across the site, with one grey vertical bar between the parts of a line.
- actoraOS is now `0.3.50`.

## 0.3.49 - 2026-11-04

- Fixed: Aurora sometimes said "I could not finish that answer." after a web search. She now answers with what she found.
- actoraOS is now `0.3.49`.

## 0.3.48 - 2026-11-04

- When you attach something for Aurora and press Enter, it leaves the input straight away.
- The site no longer passes daily visitor totals to the owner's dashboard; the privacy statement says less as a result.
- actoraOS is now `0.3.48`.

## 0.3.47 - 2026-11-03

- Aurora can look at photos and scanned PDFs you attach. Your browser makes them smaller first; she describes them for that reply, and the pictures aren't kept.
- Aurora can read the site's public pages: the Wall, public profiles, info, privacy and crawlers.
- Pictures and videos you upload to your profile no longer keep their location or camera details. Your browser makes still pictures smaller (WebP) when it can.
- Signing out, here or in another tab, clears Aurora's conversation, attachments and your custom instructions from the screen straight away.
- Once Aurora has read outside text in a conversation (a web page, the Wall, a profile or a picture), she leaves your memories, chat history and custom instructions out of that conversation. A new chat brings them back.
- Aurora's settings stay saved when the page refreshes at the same moment.
- The visits written to the system log after 0.3.45 have been deleted.
- actoraOS is now `0.3.47`.

## 0.3.46 - 2026-11-03

- Fixed: for about twenty minutes after 0.3.45, the site's web server wrote ordinary visits (page and browser name, not your address) to the computer's system log. That's stopped.
- The first click on the footer after you come back to the window now works.
- The account menu opens the item you point at when you press Enter.
- Aurora's settings no longer flip back after you save them.
- actoraOS is now `0.3.46`.

## 0.3.45 - 2026-11-03

- A privacy statement on the site at `/privacy/`, linked from `info`.
- A `crawlers` page (open it with `page`) lists the bots that visited in the last 30 days. Only bots are counted, by name; ordinary visits aren't logged.
- actoraOS is now `0.3.45`.

## 0.3.44 - 2026-11-03

- The site's font now comes from actora.art itself, so your browser no longer asks Google for it.
- Small fixes to Aurora's chat lists and how her steps are shown.
- actoraOS is now `0.3.44`.

## 0.3.43 - 2026-11-02

- Talk to Aurora right in the terminal: type `aurora`, pick a chat or start a new one, and watch her reply as she writes. Esc (or ■ stop on a phone) stops her; `/help` lists the commands for renaming, archiving, deleting, memories and attaching files; Esc or `/exit` takes you back.
- A reply you stop still counts toward the daily message limit once Aurora has started on it.
- Aurora shows a short line for each step she takes, like searching your earlier chats, and keeps those lines with her reply.
- Aurora's note now reads "aurora is an ai. its messages can be wrong."
- actoraOS is now `0.3.43`.

## 0.3.42 - 2026-11-02

- Aurora is a little more careful: after she has read a web page or a document in a reply, she can't search your earlier chats or read your notifications in that same reply.
- actoraOS is now `0.3.42`.

## 0.3.41 - 2026-11-02

- Your picture and name in the footer are now one button that opens a small menu: profile, edit profile (opens the editor straight away), account and sign out.
- When you send your first message on a visit, the chat now notes that Aurora is an AI and that her answers can be wrong.
- Aurora knows the date, the time and the page you're on. She can look back through your own earlier chats, including older parts of long ones, and new messages now show when they were sent. She can also list what she remembers about you and read your notifications. She still can't change anything except her memories, and only when you ask.
- Deleting a chat now also deletes the memories Aurora saved from it, and shows you which ones first. Expired memories are deleted rather than hidden.
- Behind the scenes: unused code, styles and old space-station models removed.
- actoraOS is now `0.3.41`.

## 0.3.40 - 2026-11-02

- Behind the scenes: a little less repeated work when loading notifications, Aurora and moderation data, and a sturdier tool for clearing old addresses from earlier backups. Nothing changes on screen.
- actoraOS is now `0.3.40`.

## 0.3.39 - 2026-11-02

- The site no longer stores visitors' network (IP) addresses. It keeps only scrambled codes, which still let it limit and block abuse, and drops unused codes after 30 days. Addresses already stored were converted when this version started.
- actoraOS is now `0.3.39`.

## 0.3.38 - 2026-11-02

- `account` is now its own terminal command: signed in, type `account` to open your account settings. The `page` list is now info, aurora, wall and space.
- actoraOS is now `0.3.38`.

## 0.3.37 - 2026-11-01

- Lab is retired: the Wall is now at `/wall/` and Space at `/space/`, and `page wall` and `page space` open them.
- The terminal is wider and centred, long commands wrap, and everything answers straight away.
- The footer has a notifications bell with the unread number on its corner; Aurora has left the footer (her page stays), so pages load faster.
- actoraOS is now `0.3.37`.

## 0.3.36 - 2026-11-01

- Links in Aurora's replies now show which site they lead to.
- Cleared out what Music and Messages left behind.
- actoraOS is now `0.3.36`.

## 0.3.35 - 2026-11-01

- Deleted the stored songs and messages left over from Music and Messages. Reports sent to the owner keep their evidence as before.
- actoraOS is now `0.3.35`.

## 0.3.34 - 2026-11-01

- Retired the server parts of Messages. Friends, friend requests and notices keep working; the stored messages stay until the planned clean-up.
- actoraOS is now `0.3.34`.

## 0.3.33 - 2026-11-01

- Retired the server parts of Music. Nothing changes on the site; the stored songs stay until the planned clean-up.
- actoraOS is now `0.3.33`.

## 0.3.32 - 2026-11-01

- Removed Music and Messages from the site. Old links show a short notice. Friends, friend requests, notices, profiles and guestbooks stay.
- Aurora no longer plays or edits music.
- actoraOS is now `0.3.32`.

## 0.3.31 - 2026-11-01

- Removed Actora, Particles and Liminal from the Lab; Lab now holds Space and The Wall. Old links show a short notice.
- Updated the credits on the Info page.
- actoraOS is now `0.3.31`.

## 0.3.30 - 2026-10-31

- Your sign-in now stays on actora.art and is no longer shared with other sites under actora.art. You stay signed in.
- actoraOS is now `0.3.30`.

## 0.3.29 - 2026-10-31

- Aurora's replies no longer include its reasoning before the answer.
- actoraOS is now `0.3.29`.

## 0.3.28 - 2026-10-30

- Aurora answers again. The language model it used was retired by its provider in late September; Aurora now runs on a current one, and its replies show only the answer.
- actoraOS is now `0.3.28`.

## 0.3.27 - 2026-10-30

- Guest conversations with Aurora now share one daily allowance across the site. When it runs out, guests can sign in or come back the next day; signed-in conversations aren't affected.
- Updated the site's build tooling to patched releases.
- actoraOS is now `0.3.27`.

## 0.3.26 - 2026-10-12

- Following a link from one page to another now updates the address bar and the back button correctly, and the footer stays in place instead of disappearing in some browsers.
- actoraOS is now `0.3.26`.

## 0.3.25 - 2026-10-12

- Updated the Astro framework, image tooling, and vulnerable transitive frontend packages to their patched releases; clean production dependency audits report no known vulnerabilities.
- Removed the hidden `weight` terminal shortcut. The private app it opened is retired, so `weight` is now an unknown command like any other.
- actoraOS is now `0.3.25`.

## 0.3.24 - 2026-09-05

- Messages and the Social footer now support end-to-end encrypted conversations, private message requests, replies, reactions, pictures and video. Typing indicators are temporary; there are no read receipts.
- Use messaging across multiple tabs with independent drafts and conversation selections. Trusted devices, separate message recovery and optional encrypted key backup help preserve access to retained history.
- Reporting previews the selected message and its attachments before sharing them with Actora's owner. Legacy test-message history starts fresh; older operational backups keep their separate retention.
- Profiles gain a whole-page designer, isolated custom CSS, mobile arrangements, featured friends, optional public guestbooks and click-to-play Music.
- Recently played and Continue listening group album and playlist sessions, with collection-aware resume and improved mobile player controls.
- Account gains clearer Save/Discard, profile addresses and signed-in session controls. Shared footer popups and mobile controls use consistent sizing.
- actoraOS is now `0.3.24`.

## 0.3.20 - 2026-08-23

- Music management now follows a direct upload, edit, or delete model without draft/publish controls.
- Owner-wide catalog moderation moved out of the listener-facing Music page while ordinary uploaders keep item-level editing for their own tracks and playlists.
- Aurora no longer offers playlist deletion; playlist owners keep the visible confirmed deletion control in Music.
- actoraOS is now `0.3.20`.

## 0.3.19 - 2026-08-22

- Rebuilt the private Admin area as a compact control room with live site activity, Music moderation, Aurora health, storage totals, and server free-space visibility.
- Signed-in Aurora conversations no longer have arbitrary saved-conversation, per-chat message/byte, account message/byte, or archive-age ceilings. Daily use and abuse protections remain.
- actoraOS is now `0.3.19`.

## 0.3.18 - 2026-08-22

- The persistent footer now keeps the same monospaced typography on Account and every other page.
- actoraOS is now `0.3.18`.

## 0.3.17 - 2026-08-21

- Aurora now accepts natural requests and short follow-up approval for ordinary account-owned actions instead of demanding exact magic wording.
- Reordering or re-curating an owned playlist works from the original request, while destructive or privacy-changing actions keep their appropriate confirmations.
- Natural memory confirmations are less brittle, and abandoned tool work no longer returns unexpectedly after the conversation changes topic.
- actoraOS is now `0.3.17`.

## 0.3.16 - 2026-08-21

- Aurora now understands “unpause” as a direct Music control without inventing an explicit-content confirmation.
- Aurora can check the current deployed actoraOS version instead of relying on an older conversation claim.
- actoraOS is now `0.3.16`.

## 0.3.15 - 2026-08-21

- Aurora now verifies whether a requested song or playlist actually started in the browser instead of treating a scheduled Music action as successful playback.
- If the browser requires another interaction, the requested Music remains loaded and Aurora clearly directs the listener to the footer play control.
- actoraOS is now `0.3.15`.

## 0.3.14 - 2026-08-21

- Aurora can now delete the signed-in visitor's own ordinary playlists after a fresh confirmation.
- An Aurora playlist deletion can be undone for ten minutes without losing its identity, songs, details, visibility, or cover.
- Direct Music playback and shuffle requests now run immediately instead of entering a nonexistent explicit-content confirmation loop.
- actoraOS is now `0.3.14`.

## 0.3.13 - 2026-08-21

- Playlist owners can now delete an editable playlist directly from its collection controls instead of needing a hidden management surface.
- Playlist deletion remains confirmation-gated, and actoraOS is now `0.3.13`.

## 0.3.12 - 2026-08-20

- Aurora now creates a catalog-wide playlist as one complete operation instead of carrying dozens of track ids through later replies.
- Artist, album, and track matching ignores capitalization, includes every current match, and cannot create an empty playlist.
- Repeating the same completed request does not create a duplicate playlist, and stalled requests now show a truthful timeout with a retry.
- actoraOS is now `0.3.12`.

## 0.3.11 - 2026-08-20

- Aurora no longer silently forgets conversation turns after 50 messages while showing low context use.
- The context indicator now measures the same complete uncompacted conversation Aurora receives; normal compaction begins only at the displayed threshold.
- Long-running Music actions keep their original explicit authorization even when the conversation is large.
- actoraOS is now `0.3.11`.

## 0.3.10 - 2026-08-20

- Aurora now carries an explicitly requested playlist through lookup and creation as one operation instead of repeatedly describing internal track-id work.
- Existing stuck playlist conversations can continue with an ordinary reply such as `ok`; Aurora asks another question only when a required playlist detail is actually missing.
- actoraOS is now `0.3.10`.

## 0.3.9 - 2026-08-20

- Aurora now completes an approved playlist operation instead of stopping after saying that creation is starting.
- Short follow-ups such as `do it then` resume the explicit playlist request immediately before them.
- Empty Aurora responses now show an honest failure instead of a `...` message.
- actoraOS is now `0.3.9`.

## 0.3.8 - 2026-08-20

- Aurora now knows when a Music, Space, document, attachment, or fetched-page result has more pages and continues reading before making complete-catalog claims.
- Music searches show matching albums before their tracks, ignore capitalization, tolerate punctuation differences in artist names, and no longer mistake the first 15 tracks for the entire catalog.
- Naming a playlist after already asking Aurora to create it now preserves that request instead of making you repeat the action.
- actoraOS is now `0.3.8`.

## 0.3.7 - 2026-08-20

- Signed-in visitors can now ask Aurora to play Music, control playback, queue tracks or collections, and clear the upcoming queue across Actora tabs.
- Aurora can create private playlists and edit playlists you own, including their name, description, tracks, order, and visibility. Aurora cannot delete playlists.
- Publishing a private playlist or clearing a long queue asks for confirmation, and the latest playlist edit can be undone.
- actoraOS is now `0.3.7`.

## 0.3.6 - 2026-08-20

- Music now recovers when its audio-owning tab crashes or disappears without closing cleanly.
- Pressing Play in another tab now moves playback ownership to that tab, and account changes reliably stop and unload Music everywhere.
- Cross-tab controls now keep working when the browser's preferred tab channel is unavailable.
- actoraOS is now `0.3.6`.

## 0.3.5 - 2026-08-20

- Music now requires an account. Guest Music links open the homepage terminal for sign-in or registration and return to the same Music destination afterward.
- The Music page, footer player, profile showcases, catalog/media access, and Aurora's Music readers now share the same signed-in boundary.
- Signing out now stops and clears Music playback.
- actoraOS is now `0.3.5`.

## 0.3.4 - 2026-08-20

- If the tab producing the audio closes, another open Actora tab now attempts to continue from the same moment; if the browser blocks background playback, one press resumes the preserved song and position.
- Opening full Music from the footer now shows the track that is actually playing instead of empty track details beside live progress.
- Switching accounts now clears the previous account's shared now-playing state, and play/pause remains truthful while a new tab takes over playback.
- Music's standalone heading now uses the same lowercase `music` label as the footer player.
- actoraOS is now `0.3.4`.

## 0.3.3 - 2026-08-20

- Music now keeps playing while you move through actora.art and adds a compact footer player without replacing the centered actoraOS home link.
- Open Actora tabs share one playback session, so each tab can show and control the same song without doubling the audio.
- Footer shortcuts open the full Music, Aurora, and Messages pages in new tabs.
- The compact Music popup now sits above the footer and visually matches the full player.
- Aurora's status animation once again spans the full composer width.
- actoraOS is now `0.3.3`.

## 0.3.2 - 2026-08-20

- Social's footer popup title now matches Aurora's bold heading.
- actoraOS is now `0.3.2`.

## 0.3.1 - 2026-08-20

- Aurora's footer composer now keeps its normal compact controls on profile pages.
- actoraOS is now `0.3.1`.

## 0.3.0 - 2026-08-20

- Aurora's footer popup stays compact and no longer gains a page-wide horizontal scrollbar from long replies or source titles.
- actoraOS is now `0.3.0`.

## 0.2.542 - 2026-08-20

- Lab now uses square neutral experiment rows instead of rounded blue-tinted cards.
- Info now uses the same black, gray, and white visual language as the rest of actora.art while keeping its existing content and structure.
- actoraOS is now `0.2.542`.

## 0.2.541 - 2026-08-20

- Aurora's settings, help, attachment, typing, and send controls now share one aligned row, square size, and spacing rhythm.
- The abstract activity field now lines up with the typing field in full Aurora and the footer popup.
- actoraOS is now `0.2.541`.

## 0.2.540 - 2026-08-20

- The attachment, typing, and send controls now share one aligned height in both full Aurora and the footer popup.
- The focused typing field keeps its border inside the same geometry instead of appearing taller than the adjacent buttons.
- actoraOS is now `0.2.540`.

## 0.2.539 - 2026-08-20

- Aurora can now read attached PDFs, text files, Markdown, data files, and common source-code files.
- Use the square `+` beside the composer, or drag documents over Aurora on desktop. Selected files stay removable until the message is sent.
- Aurora clearly rejects images, unsupported files, oversized files, and scanned PDFs without readable text instead of pretending it can see them.
- Attachment text is used only for the current reply; chat history keeps the file label, not the document contents.
- actoraOS is now `0.2.539`.

## 0.2.538 - 2026-08-18

- Aurora source links now have clear non-underlined separators, so adjacent sources stay easy to distinguish.
- Aurora’s quota, context, and memory indicators now use simple dashes between each status.
- Aurora’s footer popup now keeps its compact layout on profile pages too.
- actoraOS is now `0.2.538`.

## 0.2.537 - 2026-08-18

- Aurora’s browser title now matches the rest of the site: `Aurora - actora.art`.
- actoraOS is now `0.2.537`.

## 0.2.536 - 2026-08-18

- Aurora, Messages, and the footer panels now use one compact down-arrow to return to the latest message.
- The footer arrow appears only when a DM is no longer at the newest message.
- actoraOS is now `0.2.536`.

## 0.2.535 - 2026-08-18

- Footer Social now matches Messages and Aurora more closely, with compact message cards, a bare composer, and the same enter-symbol send control.
- Footer conversations now support copy, report, mark unread, mute, retry, and uninterrupted typing after sending.
- actoraOS is now `0.2.535`.

## 0.2.534 - 2026-08-18

- Messages now uses Aurora's actual expanded sidebar width and balanced conversation-list spacing.
- actoraOS is now `0.2.534`.

## 0.2.533 - 2026-08-18

- Fixed the collapsed Messages controls wrapping onto separate rows.
- actoraOS is now `0.2.533`.

## 0.2.532 - 2026-08-18

- The Messages conversation rail now collapses and expands smoothly, with spacing that matches Aurora's compact sidebar.
- actoraOS is now `0.2.532`.

## 0.2.531 - 2026-08-18

- Messages now uses Aurora's compact top-row sidebar toggle instead of a floating control over the conversation list.
- Collapsed Messages keeps its conversation buttons visible in the narrow rail, just like Aurora.
- actoraOS is now `0.2.531`.

## 0.2.530 - 2026-08-18

- Messages now uses a cleaner icon-led search row and Aurora-style composer, with consistently compact conversation actions.
- The desktop conversation list can now collapse and expand smoothly while mobile keeps its one-pane navigation.
- actoraOS is now `0.2.530`.

## 0.2.529 - 2026-08-18

- Very long unbroken words now wrap inside Messages bubbles instead of adding a horizontal scrollbar to the conversation.
- actoraOS is now `0.2.529`.

## 0.2.528 - 2026-08-18

- Messages now shares Aurora's quieter typography, compact square bubbles, top-right actions, composer proportions, and denser mobile layout.
- Conversations can be marked unread from a compact menu, long threads offer a centered `latest` control, and failed sends retain a direct retry action.
- actoraOS is now `0.2.528`.

## 0.2.527 - 2026-08-18

- The GitHub, Discord, and recent-changes surfaces on Info now use Actora's square-corner aesthetic.
- actoraOS is now `0.2.527`.

## 0.2.526 - 2026-08-18

- Aurora memories now appear as readable cards with their details tucked behind an explicit edit action.
- Memory filtering, adding, editing, and confirmed deletion are easier to scan and use.
- Text fields across the site now grow with their contents instead of showing manual resize handles.
- actoraOS is now `0.2.526`.

## 0.2.525 - 2026-08-18

- Aurora, Messages, and Social now turn standard pipe-delimited Markdown into proper hard-corner tables.
- Wide tables scroll within their message on narrow screens instead of stretching the layout.
- actoraOS is now `0.2.525`.

## 0.2.524 - 2026-08-18

- Aurora now sees the complete current Space catalog instead of a smaller handwritten list.
- Space body lookups include parent, radius, mass, and available data-quality labels; names such as `S/2002 N 5` work with casual spacing and punctuation.
- Future Space roster changes must refresh Aurora's catalog before the site can build.
- actoraOS is now `0.2.524`.

## 0.2.523 - 2026-08-18

- Aurora now opens direct actora.art playlist links through Music instead of misreading the surrounding webpage.
- Correcting a playlist name retries the corrected name, and large playlist searches stay within Aurora's lookup limits.
- actoraOS is now `0.2.523`.

## 0.2.522 - 2026-08-18

- Aurora can now find public playlists by playlist details or by the published songs inside them.
- Playlist results can be inspected with useful song titles and artists; private playlists remain unavailable.
- actoraOS is now `0.2.522`.

## 0.2.521 - 2026-08-18

- Aurora can now edit an existing memory without making you forget and recreate it first.
- A plain “yes” works after Aurora asks a specific memory confirmation question; unrelated affirmations cannot change memory.
- Aurora settings use consistent dark, square buttons and dropdowns, with shorter explanations.
- actoraOS is now `0.2.521`.

## 0.2.520 - 2026-08-18

- Signed-in visitors can explicitly give Aurora short memories that carry between conversations, while guest chats remain non-persistent.
- Aurora settings now let visitors add, filter, edit, categorize, pin, expire, disable, forget, or clear their memories; bulk clearing requires confirmation.
- Aurora uses only a small relevant set per reply and shows the count beside context use. Memories never establish account roles or permissions.
- actoraOS is now `0.2.520`.

## 0.2.519 - 2026-08-18

- Aurora now finishes from information it has already gathered when a lookup reaches its bounded limit, instead of replying with a dead-end limit message.
- actoraOS is now `0.2.519`.

## 0.2.518 - 2026-08-17

- Added context-window awareness beside Aurora's message allowance, with a quiet percentage and an inspect-only view after older context is compacted.
- Aurora now retains long-conversation continuity by summarizing older turns while keeping recent messages verbatim; complete visible chat history remains untouched.
- actoraOS is now `0.2.518`.

## 0.2.517 - 2026-08-17

- Removed Aurora's per-conversation chat brief feature; global custom instructions remain available in Aurora settings.
- actoraOS is now `0.2.517`.

## 0.2.516 - 2026-08-17

- Reworked Aurora on phones with safe-area spacing, a compact header, wider messages, a roomier composer, and expandable source lists.
- actoraOS is now `0.2.516`.

## 0.2.515 - 2026-08-17

- Made explicit web research and supplied public links perform real bounded search or page-reading work before Aurora replies, so the matching activity symbols and sources are dependable.
- actoraOS is now `0.2.515`.

## 0.2.514 - 2026-08-17

- Made Aurora sample live activity frequently enough to display short search and page-reading phases without stacking polling requests.
- actoraOS is now `0.2.514`.

## 0.2.513 - 2026-08-17

- Fixed Aurora's activity poll so browsers cannot cache the ordinary pattern and hide later search, page-reading, or GitHub symbols.
- actoraOS is now `0.2.513`.

## 0.2.512 - 2026-08-17

- Fixed Aurora's search and page-reading symbols so they remain visible while Aurora processes each tool result instead of flashing too quickly to see.
- actoraOS is now `0.2.512`.

## 0.2.511 - 2026-08-17

- Made Aurora's mysterious signal react to web search, public-page reading, and GitHub reading with distinct symbol patterns instead of visible status labels.
- Matched the full Aurora and footer experiences, added accessible screen-reader announcements, and respected reduced-motion preferences.
- actoraOS is now `0.2.511`.

## 0.2.510 - 2026-08-17

- Fixed Aurora's public-page reader so website and GitHub repository links work through the live conversation path.
- actoraOS is now `0.2.510`.

## 0.2.509 - 2026-08-17

- Raised normal Aurora messages from 4,096 to 10,000 characters while keeping custom instructions at 2,000.
- Added bounded public-page reading so Aurora can inspect visitor-provided websites and public GitHub repositories, including relevant linked repository files.
- actoraOS is now `0.2.509`.

## 0.2.508 - 2026-08-17

- Added a confirmation step before Aurora custom instructions can be reset.
- actoraOS is now `0.2.508`.

## 0.2.507 - 2026-08-17

- Made enabled Aurora custom instructions persistent behavior rather than optional flavor, so recurring requests apply on every relevant reply without repeated reminders.
- actoraOS is now `0.2.507`.

## 0.2.506 - 2026-08-17

- Added safe Markdown formatting to sent and received Aurora messages, full Messages conversations, and open Social footer conversations.
- Supported headings, bold, italics, strikethrough, inline and fenced code, links, lists, blockquotes, and horizontal rules without interpreting raw HTML.
- actoraOS is now `0.2.506`.

## 0.2.505 - 2026-08-17

- Put an always-visible `edit` action directly on the latest message you sent to Aurora.
- Restored Aurora's status animation to its wordless, mysterious presentation.
- actoraOS is now `0.2.505`.

## 0.2.504 - 2026-08-17

- Added retry for failed Aurora replies and edit-and-resend for the latest message.
- Added per-conversation briefs, clearer automatic chat titles, live lookup status, and compact web source links.
- Corrected Aurora's awareness of the signed-in visitor's display name and access class.
- actoraOS is now `0.2.504`.

## 0.2.503 - 2026-08-17

- Fixed transcript text selection in Aurora so selecting text no longer jumps focus back to the composer.
- actoraOS is now `0.2.503`.

## 0.2.502 - 2026-08-17

- Removed the remaining Aurora label from full-page System message history.
- Corrected the visible actoraOS release number across the site.
- actoraOS is now `0.2.502`.

## 0.2.501 - 2026-08-17

- Matched Aurora's footer header controls to Social's sizing.
- Added chat switching and new-chat creation to footer Aurora for signed-in people.
- Presented system notifications as system messages without Aurora attribution.
- actoraOS is now `0.2.501`.

## 0.2.500 - 2026-08-17

- Restored Aurora answers that use the public documentation search tool.
- Made the Messages sidebar panels scroll correctly.
- Matched the footer Aurora and Social dialogs in size, palette, controls, and square panel styling.
- Made Aurora available from public profiles.
- actoraOS is now `0.2.500`.

## 0.2.499 - 2026-08-17

- Aligned Messages and the footer Social panel with Aurora's square, flat visual language.
- Clarified the footer Aurora expansion action as `open /aurora` and kept the typing field focused after sending.
- Fixed the administrator Aurora legacy-prompt history card so its preserved metadata remains readable.
- actoraOS is now `0.2.499`.

## 0.2.498 - 2026-08-17

- Renamed Chat to Aurora, made `/aurora/` the canonical full-page experience, and added a footer Aurora dock so the same assistant conversation can travel across the site.
- Refined the transcript with square directional message blocks, personal speaker labels, contextual chat editing, smoother stable navigation, and a composer whose activity indicator sits directly above the input.
- Added optional custom instructions while preserving Aurora's core identity, and reorganized the administrator prompt area around a single maintained Aurora personality with legacy role prompts retained as history.
- Added safe read-only site tools and cited web search, and expanded the public Aurora, accounts, site, Space, Lab, privacy, and terminal documentation used for repository-backed answers.
- actoraOS is now `0.2.498`.

## 0.2.497 - 2026-08-17

- Improved Chat readability with a more focused transcript measure, clearer turn rhythm, and restrained speaker distinction while preserving its monochrome, bubble-free presentation.
- Added an auto-growing multiline composer, a jump-to-latest control, compact quota/reset presentation, and per-Aurora-message Copy actions.
- Increased Chat touch targets on mobile and moved the existing Aurora activity indicator directly above the composer.
- actoraOS is now `0.2.497`.

## 0.2.496 - 2026-08-16

- Simplified Chat when only the fast model is available by hiding the redundant one-option model chooser. The chooser remains available when fast and smart are genuinely distinct choices.
- Standardized Chat header control heights across desktop and mobile, and kept the selected-chat row height and text size stable while the desktop sidebar expands or collapses.
- actoraOS is now `0.2.496`.

## 0.2.495 - 2026-08-16

- Added explicit saved-Chat capacity boundaries. When a thread or account reaches its storage ceiling, new messages are rejected without silently deleting or truncating existing history.
- Published the site's security-reporting contact at `/.well-known/security.txt` and tightened public cross-origin preflight metadata.
- Updated vulnerable transitive frontend packages to their patched releases; clean production and full dependency audits report no known vulnerabilities.
- actoraOS is now `0.2.495`.

## 0.2.494 - 2026-08-01

- Kept the distant Sun beacon and camera-facing outer corona behind opaque planets and moons, so bodies such as Uranus can naturally occult the Sun at every visual level of detail instead of the marker shining through them.
- Preserved the Sun layers' transparent, non-depth-writing presentation and left the Sun's physical size, light, luminosity, orbit, forces, and simulation dynamics unchanged.
- actoraOS is now `0.2.494`.

## 0.2.493 - 2026-08-01

- Expanded Saturn in Space to 25 represented moons by adding Atlas, Prometheus, Pandora, Aegaeon, Methone, Anthe, Pallene, Telesto, Calypso, Helene, Polydeuces, Kiviuq, and Siarnaq. The complete hierarchy supports selection, Track, individual sourced orbits, and an exact prior-70-body save lane.
- Used six Cassini/PDS plate models, four published measured-axis ellipsoids, and three conservative spheres according to the available evidence. Daphnis remains absent because its served ephemeris does not support the simulation's 2026 epoch.
- Added thirteen separate source-guided illustrative GPT Image 2 color surfaces. They remain color-only and are explicitly separate from each moon's geometry, gravity, spin, and orbit.
- Kept the Sun's compact pale-gold flare systems visibly continuous as they rotate across the photosphere, without restoring oversized loops or abrupt white flashes.
- actoraOS is now `0.2.493`.

## 0.2.492 - 2026-08-01

- Kept the Sun's activity continuous as prominences rotate across its face: their bright limb glow now fades into restrained dark absorption filaments over the photosphere instead of disappearing abruptly.
- Kept the Sun and other primary planets visible while tracking distant primary bodies such as Uranus or Neptune. Close tracking of moons and the personal spacecraft still uses a tighter local depth range.
- Moved `spawn your ship` into the left Game menu, simplified the panel label to `space`, removed the obsolete piloting note, and made coarse Objects-list wheel scrolling advance by about one row instead of skipping past nearby entries.
- actoraOS is now `0.2.492`.

## 0.2.491 - 2026-08-01

- Completed Pluto's known moon system in Space by adding Styx, Nix, Kerberos, and Hydra beside Charon. All five moons now appear in the object hierarchy with individual sourced orbits, selection, Track, and their distinct rotation behavior.
- Gave the four small moons deterministic New Horizons-constrained silhouettes, including Kerberos's two-lobed form. These are bounded reconstructions from published dimensions and resolved views, not claimed controlled global shape models or mapped topography.
- Added four separate source-guided illustrative GPT Image 2 color surfaces. They affect color only and remain explicitly separate from each moon's geometry, spin, gravity, and orbit.
- actoraOS is now `0.2.491`.

## 0.2.490 - 2026-08-01

- Replaced the Sun's overlapping gray petal-like outer corona with one continuous pale-gold radiance field and soft irregular rays that remain camera-facing instead of pinching around a deformed sphere.
- Kept bright prominence strands and their footpoints around the limb instead of drawing them across the photosphere, and removed the distracting surface microflare flash.
- Added a restrained constant-screen-size point-source beacon when the physically scaled Sun becomes sub-pixel at Uranus- and Neptune-scale views. The Sun's physical size, white light, luminosity, orbit, forces, and Solar System dynamics are unchanged.
- actoraOS is now `0.2.490`.

## 0.2.489 - 2026-07-31

- Reworked the Sun in Space with a new fine-grained ivory-gold photosphere, three restrained active-region clusters, and smooth view-dependent grading from the whole-system view through close Track. The generated surface is an original illustrative approximation, not a dated or calibrated solar observation.
- Replaced the former even halo and repeated flare geometry with an asymmetric chromosphere and corona, purposeful prominence arches, and sparse microflare activity. Their motion follows simulation time exactly and freezes while the simulation is paused; the conservative quality path keeps a reduced version of the same presentation.
- Kept the Sun's white illumination, luminosity, physical radius, orbit, forces, and all other Solar System dynamics unchanged.
- actoraOS is now `0.2.489`.

## 0.2.488 - 2026-07-31

- Refined Cordelia, Ophelia, Bianca, Cressida, Desdemona, Juliet, Portia, and Belinda with smooth elongated silhouettes based on published major/minor-axis measurements. Rosalind and Puck remain spherical where no comparable measured axis solution is available. This is a visual refinement only; their sizes, masses, gravity, orbits, and saves are unchanged.
- Added a separate dark, restrained color surface for each of Uranus's ten small inner moons. These source-guided GPT Image 2 visuals are clearly treated as illustrative color rather than measured global maps, terrain, or height data; Puck's broad cratered character also follows the available low-resolution Voyager view.
- actoraOS is now `0.2.488`.

## 0.2.487 - 2026-07-31

- Expanded Uranus in Space from five to fifteen moons by adding Cordelia, Ophelia, Bianca, Cressida, Desdemona, Juliet, Portia, Rosalind, Belinda, and Puck. Each has its own sourced orbit and physical scale plus selection and Track support.
- Kept the ten small unresolved moons visually honest as smooth source-radius bodies without invented surface maps or topography.
- actoraOS is now `0.2.487`.

## 0.2.486 - 2026-07-31

- Fixed the Milky Way and stars sometimes disappearing when Track was zoomed very close to small moons and other tiny objects. The sky now remains continuous across extreme camera depth ranges without changing the sky image, Track framing, body rotation, or orbital physics.
- actoraOS is now `0.2.486`.

## 0.2.485 - 2026-07-31

- Completed Neptune's known moon system in Space by adding Nereid, Hippocamp, Halimede, Sao, Laomedeia, S/2002 N 5, Psamathe, S/2021 N 1, and Neso. Neptune now has all 16 currently known moons in the object tree, with individual orbits, selection, and Track support.
- Gave every new moon its own evidence-led physical scale and irregular mesh. Nereid uses a near-bound procedural axis prior that follows the thermal analysis favoring a figure close to the published `a:c <= 1.3` ceiling; because the other small moons remain unresolved in observations, their distinct silhouettes are clearly treated as conservative size-constrained reconstructions rather than claimed measured topography.
- Added nine separate source-guided illustrative GPT Image 2 color textures with seamless object-space mapping and a realistic visual posture. They affect color only—the mesh remains the sole source of shape and relief.
- actoraOS is now `0.2.485`.

## 0.2.484 - 2026-07-30

- Restored the darker authored shadow sides on Saturn and the other bodies by keeping the spacecraft's presentation light confined to the spacecraft itself.
- Isolated the optional spacecraft from the planetary renderer: before spawning and after removing or resetting the ship, no ship light, render layer, camera tracking, or real-time lock remains active.
- actoraOS is now `0.2.484`.

## 0.2.483 - 2026-07-30

- Rebuilt the personal spacecraft interior so its cockpit controls, screens, guest seat, photographs, lights, furniture, bed, wet room, engineering hardware, doors, ceiling, and room boundaries align without the reported floating, clipping, or open-gap defects. The living table now folds downward into a floor-mounted cassette and stows its mug; the living room, observation area, and bedroom now have matching interior/exterior windows.
- Kept practical room lights on across the walkable interior, tightened overlapping interaction targets, and separated the solar-array control from the canopy-shutter control.
- Added seated third-person flight on `C`, direct solar-array control on `R` and the visible onboard button, and fast interplanetary cruise on `Shift` + `W`/`S`; `V` still switches only between onboard and free camera. Deployed arrays remain visible while piloting or tracking the ship and automatically stow before strong maneuvering.
- Fixed close tracked views so the natural Milky Way backdrop remains visible and Earth no longer flickers behind the tracked spacecraft.
- actoraOS is now `0.2.483`.

## 0.2.482 - 2026-07-30

- Aligned the Social dialog's `open /messages` link with its Close button.
- actoraOS is now `0.2.482`.

## 0.2.481 - 2026-07-30

- Made the terminal Help heading a continuing rail label instead of rendering `commands:` as a selectable-looking branch.
- actoraOS is now `0.2.481`.

## 0.2.480 - 2026-07-30

- Connected the homepage terminal's `commands:` heading to its Help tree, removing the empty-looking connector gap before the command list.
- actoraOS is now `0.2.480`.

## 0.2.479 - 2026-07-29

- Made the homepage terminal and Info copy control more reliable and accessible: cancellation and account-aware navigation now survive request races, IME input stays intact, the page picker keeps its selected row visible, reduced-motion and contrast preferences are respected, and copy feedback cannot be overwritten by an older attempt.
- Tightened Music across account changes, playback, queues, uploads, editors, and mobile layouts. Listening time now survives pause/resume, removed collections cannot return through the queue, metadata and album edits report their real saved result, playlist order has direct controls, and player panels, covers, repeated actions, helper text, and the shared footer are easier to reach and understand.
- Made Chat account- and session-safe. Historical conversations, drafts, prompt history, retries, quota timing, and delayed responses stay bound to the right account and chat, while transcript announcements, focus, headings, labels, model choices, long titles, and IME composition behave more clearly.
- Hardened Account and Profile recovery and identity changes. Delayed tabs cannot expose or mutate a replacement account, an exact same-session/request recovery-key rotation can be retried within a short bounded window after an ambiguous response, profile privacy clears immediately on identity changes, and lifecycle confirmations, passkey editing, join dates, focus, and authored-media descriptions are consistent.
- Improved Messages and footer Social for multiline writing, short screens, account changes, retry-safe sending, preserved drafts, request cancellation, live profile and Music changes, restriction expiry, unread state, operation feedback, focus restoration, and item-specific copy/safety actions.
- actoraOS is now `0.2.479`.

## 0.2.478 - 2026-07-29

- Shortened terminal page transitions from roughly three seconds to about one second for both direct `page <name>` commands and page-picker selections.
- actoraOS is now `0.2.478`.

## 0.2.477 - 2026-07-29

- Added a signed-in `profile` terminal command that verifies the current account and opens its canonical profile page.
- actoraOS is now `0.2.477`.

## 0.2.476 - 2026-07-29

- Fixed free-camera travel in Space after leaving Track. Mouse-wheel movement now keeps a useful system-scale speed in open space instead of collapsing to a tiny crawl.
- Approaching a body's surface now slows progressively for both centered and glancing paths, including very small objects, without weakening collision safety or slowing movement away.
- actoraOS is now `0.2.476`.

## 0.2.475 - 2026-07-25

- Rebuilt the personal spacecraft's first inspection model as a coherent inhabited ship. The exterior and interior now agree, rooms have fitted doors and real circulation, and the cockpit, controls, restraints, ladder, locker, furnishings, bedroom, wet room, equipment area, and solar machinery read as constructed objects instead of placeholder shapes.
- Replaced the open, mismatched glass front with one sealed tapered panoramic windshield, solid surrounding hull, and a four-leaf armored shutter. The bedroom and bathroom now have their missing enclosing walls, the shower tray and glass occupy the shower footprint, and the suit bay hardware no longer intersects the suit or locker.
- The cockpit now looks through the normal Space sky and live Solar System view, keeps flight information on the physical dashboard, shows the pilot's body and moving controls, uses practical lighting and shadows, and has no permanent shooter-style crosshair.
- Raised the physical flight display clear of the pilot's hands and short-screen navigation, refined the first-person walking body, and brightened the interior's ambient/practical balance so every room remains readable without flattening its material and shadow response.
- Mouse steering now behaves like a persistent virtual attitude stick: moving farther from center sustains a stronger turn, moving back recenters it, and the view responds smoothly without inheriting raw mouse shake.
- Solar wings now deploy through visible carriage, bearing, boom, hinge, and folding-leaf hardware, then track the Sun only when fully deployed. Their onboard and externally tracked poses use the same mechanism.
- Spacecraft motion and the orbital environment now advance from the same simulation clock, so slow frames cannot make the ship drift ahead of the bodies around it. Losing browser focus or flight-view ownership also releases held controls safely.
- actoraOS is now `0.2.475`.

## 0.2.474 - 2026-07-24

- Added the first playable personal spacecraft to Space. Spawn it near your current Solar System view, fly from an embodied cockpit at real-time scale, return to free camera, and select or Track the same ship from outside.
- The first model is a coherent exterior-and-interior inspection blockout with a walkable artificial-gravity layout, pilot hands and legs, physical flight instruments, pressure doors, a canopy shutter, folding sun-tracking solar arrays, a table, and storage.
- Flight includes gravity, coasting, deliberately slow damping, manual thrust/braking/translation/roll, solid-body collision warnings, and solar-array maneuvering interlocks. The ship is session-only while its shape and controls are being playtested; persistence, assists, third person, docking, and final art remain later passes.
- actoraOS is now `0.2.474`.

## 0.2.473 - 2026-07-24

- Fixed irregular mouse-wheel zoom amounts when holding right mouse to turn at the same time. Directional movement no longer interrupts the unfinished portion of a smooth wheel gesture.
- Simultaneous look and zoom now behave as one continuous camera action while retaining the same Track limits, collision safety, wheel response, middle-button drag, touch controls, and saves.
- actoraOS is now `0.2.473`.

## 0.2.472 - 2026-07-24

- Refined Space mouse-wheel zoom after real-use feedback: movement now accelerates gently and slows into its final distance instead of applying most of each notch immediately and easing only the remainder.
- Repeated scrolling continues one fluid motion, while reversing direction responds immediately. Middle-button drag, touch pinch, Track limits, free-flight collision safety, saves, and the existing visual fixes remain unchanged.
- actoraOS is now `0.2.472`.

## 0.2.471 - 2026-07-24

- Fixed the remaining large dark polygon gaps in Space when tracking a tiny object while zoomed out to its parent, including small-moon-to-Saturn and ISS-to-Earth views.
- The starfield now renders independently from scene depth while preserving its existing image, orientation, color, and quality settings. Track keeps a tighter local depth range without changing camera framing, zoom behavior, physics, trails, textures, or saves.
- actoraOS is now `0.2.471`.

## 0.2.470 - 2026-07-24

- Fixed Space trails turning into long straight spokes at very high time rates such as `2 month/s`; fast local orbits now refresh their curve before the moving object can pull the endpoint across a stale path.
- The desktop Objects panel now scrolls only its object list. The `objects` heading and collapse button stay in place, and the button no longer shifts when the list scrollbar appears or the panel is collapsed.
- Mouse-wheel zoom in Space now eases continuously across frames instead of jumping one full step per wheel event, while keeping the same Track limits and collision-safe free-flight movement.
- actoraOS is now `0.2.470`.

## 0.2.469 - 2026-07-23

- Fixed triangular visual glitches in Space when staying tracked on a tiny object while zooming out to its parent—for example, tracking ISS while viewing Earth or tracking a small moon while viewing Saturn.
- Close-up tracking and manual zoom remain unchanged; pulled-back views now keep stable depth across the planet, rings, trails, and nearby bodies.
- actoraOS is now `0.2.469`.

## 0.2.468 - 2026-07-23

- Space's physical rings now have restrained natural-color character: Saturn gains layered ivory, gold, rose, and cool-gray bands; Jupiter's rings read as warm dust; Uranus keeps dark inner rings with red and blue outer components; and Neptune's rings use a subtle cool dusty tint.
- Faint and physically narrow rings are easier to read in close views through a restrained, distance-aware contrast exposure and screen-scale antialiasing without adding an opacity or brightness floor. Tracking a ringed planet now frames its characteristic rings while leaving shadows, gaps, arcs, physics, manual zoom, and saves unchanged.
- actoraOS is now `0.2.468`.

## 0.2.467 - 2026-07-23

- Space now models localized eclipses from the Sun and all three Alpha Centauri stars. Planets, moons, and the ISS can enter umbra or penumbra behind another body while unaffected parts of the same surface remain lit; each star is blocked independently.
- Replaced the old decorative strips around Jupiter, Saturn, Uranus, and Neptune with 36 physical ring components. Their real radial structure, gaps, arcs, orientations, and optical depth now shape both the rings' appearance and the shadows exchanged with their host planets and nearby bodies, without artificial visibility floors.
- actoraOS is now `0.2.467`.

## 0.2.466 - 2026-07-23

- Space now replaces the smooth spherical surfaces of Tethys, Dione, and Rhea with source-derived Cassini shapes, completing the current realism pass across 24 corrected planets and moons.
- Existing texture files, orbits, physical sizes, gravity, Saturn-facing orientation, and saves remain unchanged. Mimas and Tethys now sample those maps at corrected named-landmark longitudes, while trails meet corrected bodies using the surface radius in the actual approach direction instead of leaving an oversized gap based on the longest axis.
- actoraOS is now `0.2.466`.

## 0.2.465 - 2026-07-23

- Replaced Enceladus's smooth spherical surface with its current source-derived global shape, preserving its real subtle relief without exaggeration.
- The existing Enceladus texture remains attached to the corrected geometry, and its orbit, physical size, gravity, Saturn-facing orientation, and saves are unchanged.
- actoraOS is now `0.2.465`.

## 0.2.464 - 2026-07-23

- Replaced the smooth spherical surfaces of Mimas and Proteus with source-derived global shapes from NASA's Planetary Data System.
- Their existing textures remain attached to the corrected geometry, and both moons keep their parent-facing tidal lock. Orbital behavior, physical sizes, gravity, and saves are unchanged.
- actoraOS is now `0.2.464`.

## 0.2.463 - 2026-07-23

- Corrected the silhouettes of 18 planets and moons using published principal-axis dimensions. Very small differences such as Earth's remain intentionally subtle, while Saturn and Neptune's elongated inner moons show their stronger real proportions.
- Existing textures, orbital behavior, body sizes, and saves are unchanged. Earth's cloud and night layers follow its corrected surface, tidally locked moons keep their long axes parent-facing, and giant-planet rings remain circular and equatorial.
- actoraOS is now `0.2.463`.

## 0.2.462 - 2026-07-23

- Added Metis, Adrastea, Amalthea, and Thebe to Space, completing Jupiter's four small inner moons and bringing the Solar System simulation to 47 selectable bodies.
- Amalthea and Thebe use source-derived irregular shapes; Metis and Adrastea use their published dimensions without invented topography. All four keep a stable Jupiter-facing orientation.
- Added individually tuned, NASA-reference-guided surface textures for all four moons. These are clearly documented visual approximations, not NASA maps or recovered surface geography.
- Existing 43-body, 40-body, and older 38-body saves retain their exact rosters; new sessions and resets use all 47 bodies. actoraOS is now `0.2.462`.

## 0.2.461 - 2026-07-23

- Added detailed Cassini-inspired surfaces to Pan, Janus, and Epimetheus in Space while preserving their real irregular shapes and Saturn-facing orientation.
- These new textures are clearly documented visual approximations, not exact global maps or recovered surface geography.
- actoraOS is now `0.2.461`.

## 0.2.460 - 2026-07-22

- Added Pan, Janus, and Epimetheus to Space as individually selectable Saturn moons, bringing the Solar System simulation to 43 bodies.
- Each moon uses its real Cassini-derived shape and stays oriented toward Saturn. They intentionally begin with neutral, texture-free surfaces because no trustworthy compatible global maps were found.
- Existing 40-body and older 38-body Solar saves keep their exact saved rosters; a reset or new session uses the expanded system.
- actoraOS is now `0.2.460`.

## 0.2.459 - 2026-07-22

- Added an illustrative Hyperion surface texture guided by NASA Cassini imagery while retaining its real irregular shape and non-predictive chaotic tumble. The texture is a visual approximation, not recovered or scientifically controlled geography.
- Made Phoebe's real NASA PDS relative-albedo geography easier to see without replacing or fabricating its source surface data.
- actoraOS is now `0.2.459`.

## 0.2.458 - 2026-07-22

- Added Phoebe's real NASA PDS relative-albedo surface map to Space while preserving its irregular shape and independent rotation.
- Kept Hyperion's surface neutral because no trustworthy global map exists in the same frame as its current shape; unrelated imagery is not presented as accurate geography.
- actoraOS is now `0.2.458`.

## 0.2.457 - 2026-07-22

- Added Hyperion and Phoebe to the Space Solar System simulation, bringing its selectable roster to 40 bodies.
- Both moons begin with source-derived irregular shapes and no surface textures. Hyperion uses a non-predictive chaotic-tumble visualization, while retrograde Phoebe rotates independently instead of staying locked to Saturn.
- Existing Solar saves keep their exact saved roster; resetting or starting fresh uses the expanded system.
- actoraOS is now `0.2.457`.

## 0.2.456 - 2026-07-22

- Restored crater detail to Phobos and Deimos while keeping their corrected, camera-independent rotation.
- Their surface maps now stay attached to each moon and render cleanly around the seams and poles without the former ribbons or spiral-like smears.
- actoraOS is now `0.2.456`.

## 0.2.455 - 2026-07-22

- Corrected the apparent camera-following rotation of Phobos and Deimos in Space. Their irregular surfaces now render cleanly without bright ribbons or spiral-like smears as the camera moves around them.
- The moons keep their existing parent-facing tidal lock and stable world orientation.
- actoraOS is now `0.2.455`.

## 0.2.454 - 2026-07-22

- Removed the Wall's separate Move button. On touch screens, tap to paint or erase with the selected tool and drag to pan the readable ASCII canvas without changing modes or leaving an accidental mark.
- actoraOS is now `0.2.454`.

## 0.2.453 - 2026-07-22

- The Wall's desktop tool panel can now be resized by dragging its edge, with keyboard controls, sensible limits, a double-click reset, and a remembered width.
- Added a remembered `last painted` color, a complete hue/saturation/brightness picker, keyboard drawing, and a directly editable one-character selector.
- Phone layouts now keep the ASCII readable and provide a clear Move tool for panning before returning to Paint or Erase. Drawing also stops cleanly when a pointer, mouse button, or browser focus is lost.
- Open Wall tabs now stay current on character/refund limits and undo/redo availability, stale history no longer blocks the next safe action, and failed guest writes cannot leave only part of a paint recorded.
- actoraOS is now `0.2.453`.

## 0.2.452 - 2026-07-22

- Liminal now opens with visible controls and has a complete, focused Pause, Options, and Controls experience instead of sparse unfinished tabs.
- Escape pauses and resumes keyboard movement reliably; a clear click restores mouse look when the browser releases it. Focus stays inside the paused menu, pointer-lock failures remain recoverable, and short screens no longer put controls behind the footer.
- Removed the fisheye effect entirely and made walking camera motion substantially gentler. Camera motion remains optional and defaults off when reduced motion is requested.
- actoraOS is now `0.2.452`.

## 0.2.451 - 2026-07-21

- The open `page` picker now stays the same height through single-result and empty filters. One remaining page stays selectable, exact pages remain visibly selected, no-result searches say `no matching page`, and an already-complete page name no longer traps Tab.
- Returning to the terminal in the same browser tab now restores Up/Down command recall together with the visible transcript. Reload still starts a clean terminal.
- actoraOS is now `0.2.451`.

## 0.2.450 - 2026-07-21

- Tightened the desktop `page` picker so its branch rows have the same compact, continuous rhythm as `help`, while touch layouts keep larger tap targets.
- actoraOS is now `0.2.450`.

## 0.2.449 - 2026-07-21

- Aligned the terminal activity rail so the stem above command results connects cleanly with every following branch, including `help` and `find` output.
- actoraOS is now `0.2.449`.

## 0.2.448 - 2026-07-21

- Corrected the homepage system card's right edge so all six text rows form one continuous border in the browser at desktop and mobile sizes.
- actoraOS is now `0.2.448`.

## 0.2.447 - 2026-07-21

- Corrected the homepage system card to the intended rounded 44-column text composition, with the cat, actoraOS name, version, and command guidance aligned consistently.
- The same card now appears at every viewport size and stays visible as the terminal activity rail scrolls.
- actoraOS is now `0.2.447`.

## 0.2.446 - 2026-07-21

- The homepage now opens with a literal ASCII system card containing the reactive cat, actoraOS version, and short `page`/`help` guidance. Commands and responses continue beneath it in an open text activity rail instead of a bordered composer or nested output boxes.
- A single clear completion now appears as dim inline ghost text. When several commands or page names match, a small unboxed rail keeps arrow-key selection, descriptions, Escape dismissal, and Tab acceptance without adding permanent status chrome.
- `page` is now the one navigation command: use it alone for a selectable six-page picker or type `page <name>` to go directly. The former `ls` and `cd` commands are gone, and `pages` is not an alias.
- Account and Messages remain visible in the picker with their sign-in requirement and still verify the current session before opening. The terminal adds no borrowed product logo, user/session banner, or permanent ready label.
- actoraOS is now `0.2.446`.

## 0.2.445 - 2026-07-21

- The homepage terminal now has a quiet, bordered command composer that makes the active prompt easier to find without turning the page into a fake terminal window.
- Autocomplete stays attached to the prompt and pairs each command or page with a short description, an active marker, and contextual keyboard hints. Follow-up and working states now identify themselves in the same place.
- Tab accepts a completion only while one is open, normal keyboard focus can otherwise leave the prompt, and reading or copying older output no longer gets pulled back to the newest line. The terminal also follows the mobile viewport and reduced-motion preference more carefully.
- actoraOS is now `0.2.445`.

## 0.2.444 - 2026-07-18

- Actora's Actions screen now keeps Social/Personal beside its title, removes repeated category/count copy, and uses compact queue controls. Profile section navigation is label-only, with personal facts shown once in the inspector and unfinished sections clearly unavailable.
- Character Creation now gives six- and seven-step paths the correct progress width, keeps Back and Start Game together on confirmation, and preserves the `Actora` name's casing. The title and loading screens also have a direct Lab exit.
- Life shows location once in the global context, Relationships removes repeated link facts, and History uses clean singular/plural copy, month-only rows beneath year groups, and readable pre–Year 1 labels instead of negative years. Choice options also have equal visual weight, and continuation actions preserve character-name casing.
- actoraOS is now `0.2.444`.

## 0.2.443 - 2026-07-18

- Actora's Relationships screen is now the one place for family and social details instead of repeating smaller versions in Life and Profile. Profile keeps six personal-information sections, while Life gives the story feed and controls more room.
- The game shell now says simply `Actora`, keeps the active section in its existing rail, and retains one clear `Exit to lab` action instead of repeating route breadcrumbs.
- The live feed remains the immediate view of a life as it unfolds, while History remains the full chronology. Local lives, relationship data, and simulation rules are unchanged.
- actoraOS is now `0.2.443`.

## 0.2.442 - 2026-07-18

- `/lab/actora` now looks and moves like part of actora.art: a quiet near-black life ledger with a persistent character rail, thin dividers, compact controls, and the live story placed ahead of dashboard-style summaries.
- The title and Character Creation are cleaner, every game section keeps a stable place, Profile and Relationships use compact side-by-side inspectors, and History reads as one chronological record. The shell also has a direct way back to Lab.
- Required choices now keep keyboard focus inside the interruption, Character Creation can return to the title, busy and time-budget states are clearer, relationship search accepts full names, and the page no longer gains a stray outer scrollbar on desktop. Local lives and simulation rules are unchanged.
- actoraOS is now `0.2.442`.

## 0.2.441 - 2026-07-18

- New lives in `/lab/actora` now run Actora's current `v0.58.0` Python simulation directly in the browser while keeping the existing button-and-card interface. Character creation, planned actions, time advancement, required choices, and continuing through a family line use the same game runtime as the source project.
- Existing local Actora lives and unfinished character drafts stay on their compatible legacy engine; this release does not guess at a conversion or overwrite them. New native lives have their own local save, integrity check, recovery copy, and protection against two tabs silently replacing each other's turns.
- Actora itself is still an unfinished game. This ports its current six-command foundation rather than presenting the wider terminal game as complete. Progress remains browser-local and is not attached to an actora.art account.
- actoraOS is now `0.2.441`.

## 0.2.440 - 2026-07-18

- Actora now opens on a proper title screen. Start with `Begin a Life`, or review the current local character and choose `Continue` when a saved life exists.
- `New Life` now asks for confirmation and identifies the life it will delete, whether opened from the title, active game, or the end of a life. Cancelling—or a browser storage error—leaves that life untouched.
- Profile now follows Actora's seven-card design, combining related identity, appearance, stats, attributes, mood, needs, and skill areas. Recent Records has been removed there because History already owns the chronology.
- actoraOS is now `0.2.440`.

## 0.2.439 - 2026-07-17

- Actora's Life screen now separates the playable overview from the live feed, keeps Advance month close at hand, and moves Skip time presets into a compact dialog that yields cleanly to required choices.
- The Actions screen now follows a clearer Social/Personal hierarchy while keeping choices, queued plans, time costs, and the monthly budget together. Relationships is one searchable people browser instead of several repeated sections, while people who are both family and friends retain both contexts.
- Death continuation now lets you review the finished life, browse available linked lives, inspect one, and explicitly confirm the handoff. Keyboard focus stays inside the flow, and a life with no available successor offers a clear new-game action. Existing local saves remain compatible. actoraOS is now `0.2.439`.
- The Lab list no longer mistakes ordinary uses of “space” or “orbits” for updates to the Space experiment.

## 0.2.438 - 2026-07-17

- Music cards can now be dragged or moved with the keyboard while editing your profile, and their X removes them from the profile without deleting the underlying song, album, or playlist.
- Every editable profile box now keeps the same move/X controls directly above the box being hovered or focused, instead of shifting those actions between the middle, edges, and badge-specific positions.
- Music changes still save immediately and remain separate from profile Save/Undo. actoraOS is now `0.2.438`.

## 0.2.437 - 2026-07-17

- While editing your profile, the `+` menu can now open your Music Library. Search Songs, Albums, or Playlists and use the plus/minus controls to update the profile without leaving it.
- Music choices still save immediately and stay separate from profile Save/Undo. Private playlists explain that they must be public first, and the existing eight-item limit remains.
- actoraOS is now `0.2.437`.

## 0.2.436 - 2026-07-16

- Profile Music cards now sit directly in the profile without a redundant `Music` heading or a doubled horizontal separator.
- actoraOS is now `0.2.436`.

## 0.2.435 - 2026-07-16

- Music now has a practical listening queue with `Play next` and `Add to queue`, plus private Continue listening and Recently played views that can be cleared at any time.
- Discover now includes a random album and bounded public Music suggestions from friends. Music also has keyboard controls for playback, seeking, volume, mute, search, and Queue, with `?` opening the shortcut guide.
- Adding songs now opens a private, unpublished review where titles, artists, albums, years, and artwork can be checked before publishing. Nothing becomes public until Publish; closing or cancelling confirms before discarding the review.
- Songs, albums, and public playlists can now be shared directly with a friend, with an optional note and safe Music cards across the footer Social dialog and `/messages/`. Removed or newly private Music remains recognizable as unavailable without an active link or artwork.
- actoraOS is now `0.2.435`.

## 0.2.434 - 2026-07-16

- Signed-in people can now add up to eight mixed songs, albums, and public playlists to a read-only Music section on their profile. Add or remove them directly from Music; new choices appear in the order they are added.
- Profile editing stays separate, so Save and Undo do not change Music choices. Deleted or unavailable items and playlists made private disappear from the live showcase.
- actoraOS is now `0.2.434`.

## 0.2.433 - 2026-07-16

- Fixed the Music playlist creator covering Add songs and other Library controls. The creator and Library now remain in one clean, scrollable flow even in shorter windows.
- actoraOS is now `0.2.433`.

## 0.2.432 - 2026-07-16

- Removed the duplicate Back/Forward arrows from the Music header. Music collections still follow a restorable history path through the persistent footer and the browser's own controls.
- actoraOS is now `0.2.432`.

## 0.2.431 - 2026-07-15

- Albums, playlists, and both All tracks filters now form a Back/Forward path inside Music before the browser leaves the page. Reloads and direct links reopen the same available collection, while Discover searches keep a reloadable URL.
- Added compact desktop Back/Forward controls to Music. Missing or unavailable collection links return quietly to Discover.
- actoraOS is now `0.2.431`.

## 0.2.430 - 2026-07-15

- The desktop Music Library can now be resized or collapsed into a remembered icon-only sidebar, giving the song list as much room as you prefer.
- Fixed Queue's Now playing song showing a chopped pill-shaped highlight and squeezing around its cover in short windows.
- actoraOS is now `0.2.430`.

## 0.2.429 - 2026-07-15

- Fixed the All tracks shortcut in the Music Library collapsing to half height and cutting off its cover icon on accounts with a dense Library.
- actoraOS is now `0.2.429`.

## 0.2.428 - 2026-07-15

- Music gives Browse and All tracks more room for actual songs with compact headers, a cleaner Library, stable one-row filters, and track columns that simplify before titles become cramped.
- Now playing, Queue, and Lyrics no longer squeeze All tracks on narrower desktop windows. Their panel opens over the content when needed and keeps one set of view controls in the bottom player.
- Long add-to-playlist lists stay bounded, and editing a song now opens in a focused sheet above the player with clearer fields, reliable close/Escape behavior, and visible save feedback.
- actoraOS is now `0.2.428`.

## 0.2.427 - 2026-07-15

- The All tracks view in Music now has a `Library` / `All Music` filter. Library keeps the personal collection-based view, while All Music shows every published song on the site.
- The selected filter controls the displayed songs, count, playback queue, shuffle, and add-to-playlist action, and Now Playing returns to the scope playback came from.
- actoraOS is now `0.2.427`.

## 0.2.426 - 2026-07-15

- Song menus in Music now stay compact. `Add to playlist` and `Add to album` open separate scrolling lists instead of making one enormous menu.
- Long song menus stay inside the window and above the bottom player, and the accidental giant hover bubble is gone.
- actoraOS is now `0.2.426`.

## 0.2.425 - 2026-07-15

- Music now separates public Discover from Your Library. Your Library contains albums and playlists you own or save, and All tracks reflects those choices instead of every song on the site.
- Everyone uses the same Add songs flow. Playlists start private and can be made public and discoverable; albums and songs remain public.
- Long collections have more room because their artwork/header scrolls away. Playlist creation no longer covers the Library, song covers are square, track numbers are gone, and owner moderation separates personal and community uploads.
- actoraOS is now `0.2.425`.

## 0.2.424 - 2026-07-15

- Music now has one familiar Library for playlists and albums, one search, clearer collection headers, and easier-to-scan track rows.
- Playback controls are centered above the seek bar. Now playing, Queue, and Lyrics open in one optional side panel, leaving more room for the library when they are closed.
- actoraOS is now `0.2.424`.

## 0.2.423 - 2026-07-15

- Chat, Social, Messages, the shared footer, and Info now preserve drafts and status more reliably, expose keyboard-complete menus and scroll regions, and improve labels, contrast, and copy feedback.
- Music now labels its management fields, gives menus and inserted panels a complete focus lifecycle, announces status, lazy-loads noncritical artwork, and removes private state promptly when the signed-in account changes.
- Actora's local character and game saves now survive storage failures, expose recovery for corrupt data, and prevent older tabs from silently replacing newer progress.
- Wall preference loading/saving is resilient to delayed or failed requests, dense controls are easier to target, and Wall/Liminal fallback text has stronger contrast. Liminal also recovers its renderer after WebGL context loss.
- actoraOS is now `0.2.423`.

## 0.2.422 - 2026-07-15

- The display name beside a DM avatar now opens that person's profile in both Social and `/messages/`.
- actoraOS is now `0.2.422`.

## 0.2.421 - 2026-07-15

- Social now opens to a square Friends launcher, uses `open messages/`, closes when you click outside it, and uses compact X and mute icons. A conversation shows the other person's avatar, which opens their profile; private-profile avatars remain private and use initials instead.
- `/messages/` now has the same clickable conversation avatar and icon-only mute control, a `+` beside search for new conversations, and icon controls for copying or reporting a message. Redundant heading copy has been removed.
- actoraOS is now `0.2.421`.

## 0.2.420 - 2026-07-15

- Actora now appears at the bottom of the Lab list.
- actoraOS is now `0.2.420`.

## 0.2.419 - 2026-07-15

- Actora now lives in the Lab at `/lab/actora`, and the Lab list links to it.
- Removed the separate Projects page and terminal destination. The former `/projects` routes are gone rather than redirected.
- actoraOS is now `0.2.419`.

## 0.2.418 - 2026-07-14

- Avatar uploads are now center-cropped into real square images before saving, so rectangular source photos cannot make a profile avatar rectangular.
- actoraOS is now `0.2.418`.

## 0.2.417 - 2026-07-14

- Profile avatars are larger while remaining sharp-cornered 1:1 squares. On wider screens the avatar now matches the identity stack from display name through `edit profile`; on narrow phones it sits above the details to preserve readable status text and page width.
- actoraOS is now `0.2.417`.

## 0.2.416 - 2026-07-14

- Profile headers no longer repeat the word `profile`, and avatars are square again in both normal and editing views.
- The box-drag point and its grab area are easier to use while remaining clear of badge content and resize corners. Style is now one tidy button with an aligned theme/accent popover.
- actoraOS is now `0.2.416`.

## 0.2.415 - 2026-07-14

- Account now says `view profile` and opens the ordinary `/u/:username` page. Editing starts only from the one stable `edit profile` button in the owner's saved profile header; old edit query strings no longer bypass that view.
- The ordinary owner view no longer announces “this is your profile.” Saved status is small identity text that stays clear of the joined date, the avatar remains a landscape rectangle, and editing keeps the move point and `×` centered and away from badge labels and resize corners.
- Profile media still appears without separate caption or alt-text forms, and profile scripts/styles now receive a new content-based asset address whenever either file changes so an older cached editor cannot remain stuck after a correction. actoraOS is now `0.2.415`.

## 0.2.413 - 2026-07-14

- Profile editing now has one normal shape: `edit profile` stays in the profile header, the separate visitor-preview/back-to-editing mode is gone, Save keeps the editor open, and Cancel returns to the ordinary profile. Long statuses sit between the handle and join date without covering either one, and saved/unsaved feedback is shown once.
- Profile boxes now show their tiny move, resize, and remove controls only when selected, hovered, or focused, while retaining comfortable touch targets and keyboard access. Badge editing opens from the badge itself, media boxes no longer carry separate caption/alt forms, and text selection offers normal/big/huge sizing alongside bold, italic, and color.
- Dragging or resizing into occupied space now nudges only the boxes in that collision chain out of the way. The dragged box keeps its destination, unrelated boxes and deliberate gaps stay put, cancelled gestures restore everything, and each rearrangement is one Undo/Redo step. The stacked phone editor keeps content actions usable but directs spatial arrangement to a wider screen instead of changing hidden desktop geometry. actoraOS is now `0.2.413`.

## 0.2.412 - 2026-07-14

- Profile text is now one directly editable rich-text box instead of separate Title, Text, and Link forms. Selecting words opens a small toolbar for bold, italic, size, and color, while typed HTTP(S) addresses become subtly blue links automatically.
- Badges are now loose individual objects that can be added from the same `+` menu as text, pictures/GIFs/videos, and space, then moved and resized around the profile. Assigned and locked badges stay visible, and old profile boxes migrate without losing their words or links.
- Made editing chrome quieter with a smaller drag point and `×`, one compact `make profile public` / `make profile private` action, and a status editor that follows its text. Undo/Redo, visitor preview, phone-friendly controls, safe media limits, and the no-likes/views/follower-counts boundary remain intact. actoraOS is now `0.2.412`.

## 0.2.411 - 2026-07-14

- Made direct profile editing more compact and more like shaping the page itself: avatar and status controls live on the profile header, theme/accent choices sit under Style, one `+` menu adds text, link, picture/GIF/video, or space boxes, and badge actions take less room.
- Profile boxes can now be resized from any edge or corner as well as moved in both directions. Pointer, touch, and keyboard interactions cancel more predictably, and Undo/Redo now stays consistent when starting a new edit or adding/removing uploaded media.
- Improved Account and profile reliability during refreshes, retries, sign-in changes, media uploads, conflicts, and lifecycle confirmation. Typed archive/deletion confirmation stays available after a temporary status error but cannot be submitted until current account status is verified, and known passkey/recovery information is kept when a refresh response cannot be trusted. actoraOS is now `0.2.411`.

## 0.2.410 - 2026-07-14

- Profile editing now happens directly on the owner's `/u/:username` page. Account is shorter and keeps identity, security, lifecycle, and the terminal-owned session exit, with one Profile link instead of a second editing form.
- Profiles now have a playful bounded canvas. Text, links, the badge shelf, pictures, GIFs, videos, and deliberate space can be added, moved horizontally or vertically, and resized from a corner. Owners get Save, Cancel, a switch to the visitor rendering, keyboard movement/resizing, and draft-scoped Undo/Redo; phones turn the same arrangement into a readable flow.
- Uploaded media is type/size/quota checked and follows public/private profile visibility. Assigned badges cannot be hidden, videos never autoplay, and profiles still have no posts, likes, views, follower/friend totals, rankings, or other popularity scores. actoraOS is now `0.2.410`.

## 0.2.409 - 2026-07-14

- Added a separate permanent account-deletion action at the bottom of Account lifecycle. It is deliberately distinct from reversible archive, requires the exact phrase `delete @username forever` plus approval from a linked passkey, and remains unavailable to owner and admin-capable accounts.
- Successful deletion immediately removes the account, every session and passkey, recovery/archive access, profile material, relationships and private safety choices, shared message threads for both participants, and ordinary authored feature data. Retained private reports clear current account links but may keep the historical username/display name and exact reported content captured at intake; operational audit records, capped admin change history, and backups may also remain under their separate retention. The deleted username is reserved for 90 days before it can be registered or adopted again.
- Owner deletion from the private admin surface now applies the same username reservation. Account deletion returns to the homepage terminal with a one-time non-secret signed-out notice. If the final response is lost, the notice says the result is uncertain and asks the person to try signing in once instead of repeating deletion. actoraOS is now `0.2.409`.

## 0.2.408 - 2026-07-14

- Added a separate readable Account lifecycle section and reversible archive flow. Archiving requires exact username confirmation plus approval from a linked passkey, signs out every session, cancels pending friend requests, and hides the profile and terminal username lookup without deleting the person's authored or retained state. Owner and admin-capable accounts remain protected.
- Archive preserves accepted friendships, retained messages and safety controls, profile material, and other authored feature state. Existing friends retain private history/report/block/mute/unblock/unfriend controls, while new messages, requests, and acceptances remain unavailable until restore.
- A later verified passkey login or recovery does not reactivate an archived account by itself. The homepage terminal asks for an explicit `restore` or `cancel`; recovery shows and clears the new one-time recovery key before offering restore. actoraOS is now `0.2.408`.

## 0.2.407 - 2026-07-14

- Added optional account recovery keys in Account Security. Creating or replacing one requires approval from a currently linked passkey, and the new key is shown only once with copy/download controls and a required saved acknowledgement. Replacing it invalidates the old key.
- Added a guest-only `recover` command to the homepage terminal. It collects the username and hidden recovery key separately, keeps the secret out of visible and recalled terminal history, and creates a new passkey plus a replacement recovery key on success.
- Recovery keeps existing passkeys. If an account is already at its passkey limit, the terminal explains which least-recently-used passkey would be replaced and requires an explicit confirmation before continuing. actoraOS is now `0.2.407`.

## 0.2.406 - 2026-07-14

- Added private reporting from signed-in non-self profiles and individual incoming messages in `/messages/`, with clear reasons, an optional note, and an optional single-step block. Cancelling sends nothing, failed submissions keep what was entered, and own messages, System notices, and the footer quick-reply layer do not show Report controls.
- Added a private owner review flow with reversible, time-bounded Social or profile-visibility actions. Message history remains private outside the exact reported message, and reports, moderation state, friend counts, likes, views, follower totals, rankings, and other popularity signals remain absent from public pages.
- People affected by a temporary Social restriction can still use safety and history controls, including decline, cancel, unfriend, mute, block, explicit unblock, message history/search/copy, and reporting. Profile visibility actions do not overwrite the person's chosen publication setting. actoraOS is now `0.2.406`.

## 0.2.405 - 2026-07-14

- Music track deletion now explains collection and media consequences before anything is removed, and cancelling the warning leaves the track untouched.
- Refined the private admin dashboard's interaction safety and navigation without exposing moderation details or adding public popularity metrics.

## 0.2.404 - 2026-07-14

- Added a dedicated private `/messages/` inbox for full conversation navigation, retained-message and conversation-participant search, earlier history, new conversations with friends, message copy, mute/unmute, explicit unblock, and friend-request actions. It uses a two-pane desktop layout and a one-conversation-at-a-time phone layout, and signed-out visitors return through the homepage terminal instead of getting a second sign-in interface.
- Kept the footer `social` dialog as the fast notification, recent-preview, System-action, and quick-reply layer, with an `open all messages` link into the full inbox. Profile actions, the footer, and Messages now share the same Social behavior, including accurate in-view unread acknowledgement and immediate clearing when a session ends.
- Reduced duplicate live Social connections across tabs while keeping account changes isolated, and kept private search bounded to visible retained conversations. Messages adds no report placeholder, public friend/follower counts, likes, views, rankings, or other popularity metrics. actoraOS is now `0.2.404`.

## 0.2.403 - 2026-07-14

- Added directional message mute for friends. Muting keeps the friendship, conversation, incoming messages, and unread state, but quiets that conversation in the footer notification total; the other person is not notified. Unmute is available from the same Social controls.
- Made blocking clearer and more private: it still ends friendship, prevents contact, and hides the retained conversation, while the other account sees only a neutral unavailable state. Each person can block independently, every blocker keeps an explicit unblock action, and unblocking never restores friendship.
- Fixed open conversations so a newest message is marked read only after it is actually in view, completed keyboard focus containment, Escape closing, and reliable return focus for the Social dialog at desktop and phone widths, and made ended sessions clear stale Social state immediately. actoraOS is now `0.2.403`.

## 0.2.402 - 2026-07-14

- Added `Things` to public profiles: people can choose the section heading and arrange up to eight free-form entries with a title, optional description, and optional link. Things can be projects, art, notes, collections, contributions, or anything else the person wants to share; entries do not impose project categories or `active`/`finished` statuses.
- Added keyboard-friendly add, remove, and move controls in Account, kept profile publication and unfinished drafts safe across immediate privacy/avatar changes, and removed empty Things, badge, and link sections from public profiles. Things do not add images, posts, likes, views, follower counts, rankings, or other public popularity metrics, and actoraOS is now `0.2.402`.

## 0.2.401 - 2026-07-14

- Rebuilt Account into clear Identity, Public profile, Security, and Session areas. The page now opens as a readable overview, while detailed profile, badge, and passkey editors stay one click away in keyboard-friendly sections.
- Improved Account on phones and keyboards with clearer field guidance, visible saved and unfinished state, reliable focus after dynamic actions, safer cross-tab draft preservation, refreshed passkey state, and leave protection for unfinished badge edits. Logout still happens only in the homepage terminal, and actoraOS is now `0.2.401`.

## 0.2.400 - 2026-07-13

- Made terminal-based sign-in easier to reach from Account, profile, Social, and `@guest` states. A requested Account or profile page is restored after successful login or registration, while cancelled sign-in stays in the terminal for an ordinary retry.
- Moved logout fully into the homepage terminal. Account now opens the terminal with `logout` ready for explicit confirmation instead of signing out directly, and actoraOS is now `0.2.400`.

## 0.2.399 - 2026-07-13

- Made profile visibility safer and clearer: publishing now saves exactly what is visible in the editor, making a profile private keeps unfinished edits intact, and uncertain network results no longer pretend a profile is private. Account now distinguishes saved and unsaved profile state and protects unfinished identity/profile edits when leaving.
- Improved Account on phones and keyboards with normal-height stacked fields, native form behavior, clearer focus and control names, visible passkey capacity and recovery constraints, keyboard passkey renaming, retryable session warnings, and an accessible public-profile status. Bumped actoraOS to `0.2.399`.

## 0.2.398 - 2026-07-13

- Standardized the site on the apex domain, removed duplicate compatibility pages from search indexing, corrected internal links, and made public profile URLs canonical and exact. Missing profiles now use a responsive site page, while accepted legacy profile links redirect cleanly.
- Made Account, passkey, profile, Social, Aurora, terminal, and footer state more dependable during slow requests, retries, tab resumes, and external login changes, preventing older responses from replacing newer user actions.
- Improved Music deletion and queue recovery, upload and playback timeouts, rejected-play handling, and keyboard menus. Unchanged generated playlists no longer refresh their cover cache versions after a backend restart. Wall now recovers from interrupted loading and reordered live updates, reports failed actions, saves the newest tool preference during navigation, and has a keyboard-accessible information dialog.
- Strengthened persisted-state recovery and multi-step updates across Wall, Aurora, Orbit saves, profiles, authentication, and administration, while improving validation and health reporting for damaged data.
- Added a static frontend diagnostic gate, corrected the issues it surfaced, fixed cancelled touch input in Particles, and bumped actoraOS to `0.2.398`.

## 0.2.397 - 2026-07-13

- Improved Social with cancellable friend requests, block and unblock controls, relationship-aware profile actions, timestamps, earlier-message loading, and more accurate unread state. The dialog now keeps the current conversation, draft, scroll position, and focus steady while live updates arrive, and guards against duplicate sends or stale refreshes.
- Made profile editing more dependable: avatar, visibility, identity, and badge updates no longer wipe unsaved profile fields, overlapping controls stay disabled while saving, assigned badges are clearly distinguished from editable ones, and invalid image/link/profile data is rejected more consistently.
- Made Music uploads, covers, playlists, and playback more resilient with clear storage and collection limits, safer media validation, better failure messages, orphan cleanup, and a fix for playback progress resetting during unrelated updates.
- Improved account and session consistency during slow requests, strengthened passkey handling, made account deletion clear all associated feature data together, and hardened Social, Aurora, Wall, Orbit, and Music changes against partial saves.
- Fixed footer forward-navigation state, terminal profile lookup failures, frame-rate-dependent homepage particles, and several keyboard, focus, landmark, and control-label issues across the site. Updated the frontend dependency set and bumped actoraOS to `0.2.397`.

## 0.2.396 - 2026-07-13

- Moved the Solar System Sun's warmth progression three times farther out, so its richer ivory-gold and yellow-orange character becomes visible from much broader views without changing its surface detail, prominences, brightness, or physical lighting.

## 0.2.395 - 2026-07-13

- Warmed the Solar System Sun after visual review found its system-scale view too white, and brought its richer ivory-gold and yellow-orange detail in sooner while preserving the existing surface contrast, prominences, and physical lighting.

## 0.2.394 - 2026-07-13

- Improved the Solar System Sun so it reads as warm white at system scale, shifts through ivory-gold at medium distance, and retains a detailed yellow-orange close view instead of staying heavily orange at every scale. Surface contrast and prominence activity remain intact.

## 0.2.393 - 2026-07-13

- Added a simple system choice before Space starts loading, so visitors can enter Solar System or Alpha Centauri directly without first loading the other system. Solar System remains the first and initially focused choice, and the in-game selector remains available.
- Improved the Proxima worlds' lighting so b and d retain readable dark-side surface detail through an ambient-only presentation adjustment that leaves their direct star lighting unchanged, while c now shows a clearer host-facing day side and terminator instead of receiving a flat tracked-view brightness lift.

## 0.2.392 - 2026-07-13

- Brightened Alpha Centauri's overall presentation to match the Solar System view and made B's secondary light easier to see on A b, while keeping B clearly subordinate to A and leaving the stars' physical brightness values unchanged.

## 0.2.391 - 2026-07-13

- Improved Alpha Centauri close-up lighting so faint Proxima c is readable while tracked and Alpha Centauri B is visible as a restrained second light on A b, without changing the stars' real brightness relationships.
- Gave the represented Alpha Centauri worlds more natural visual rotation: Proxima b and d use likely synchronous host-facing motion, while Proxima c and Alpha Centauri A b use plausible ice-giant and gas-giant spins and tilts.

## 0.2.390 - 2026-07-12

- Stabilized Space orbit trails, especially across Alpha Centauri's enormous scale, so paths no longer jitter, jump, detach, or briefly cross the body they follow as trail geometry refreshes.
- Improved Alpha Centauri's wide stellar paths by tracing the motion of each real subsystem and keeping borderline orbit inference stable instead of switching visual modes from frame to frame.

## 0.2.389 - 2026-07-12

- Corrected Alpha Centauri's planet lighting so each world's brightness and moving day/night boundary now follow its real host-star luminosity and distance. The faint companion-star contribution remains physically scaled, while Solar System lighting is unchanged.
- Removed artificial self-lighting from Proxima b and d, reduced the system's background fill, and made all three stars illuminate their worlds with more natural colors.

## 0.2.388 - 2026-07-12

- Added Alpha Centauri as Space's second selectable system, with its three stars and four represented worlds rendered through a source-informed seven-body simulation. Solar System remains the default.
- Added dedicated Alpha Centauri surface textures, multi-star lighting and trails, full loading coverage when changing systems, and saves that reopen the system they were created in.

## 0.2.387 - 2026-07-12

- Added a system selector to Space's desktop and mobile controls, with Solar System remaining the default and the interface ready to host future implemented systems.

## 0.2.386 - 2026-07-12

- Fixed Space trails flickering and snapping near the body they follow while retaining the reduced trail-rendering workload.

## 0.2.385 - 2026-07-12

- Restored Space's full 8K high-quality body and sky textures so close views retain their original surface detail. Low mode and the other performance improvements remain available.

## 0.2.384 - 2026-07-12

- Made Space lighter in memory and download size with a 4K high-detail texture tier and an active-only public asset set, while reducing paused-scene, trail, hierarchy, and distant-Sun rendering work.
- Improved Space camera collision behavior, loading and reduced-motion presentation, WebGL recovery choices, and phone control focus/state.
- Made signed-in Space saves clearer and more reliable across login changes, autosave clearing, concurrent tabs, unchanged autosaves, and storage failures.

## 0.2.383 - 2026-07-12

- Made Space startup resilient to failed or stalled visual assets and WebGL interruptions while keeping the loading screen in place until the scene is genuinely ready.
- Fixed Space quality changes, camera/trail behavior, body selection, asteroid-belt detail, keyboard/touch input, and phone menu/control access without resetting the current session.
- Hardened signed-in Space saves against timeouts, expired sessions, invalid state, and storage failures.

## 0.2.382 - 2026-07-12

- Added a live FPS readout below Space's quality control.

## 0.2.381 - 2026-07-12

- Reduced Space frame-time work in the simulation and display hierarchy without changing its visible physics behavior.

## 0.2.380 - 2026-07-12

- Standardized Space's astronomical distance readouts on AU, including selected-body coordinates and close-pass notices.

## 0.2.379 - 2026-07-12

- Tuned the Space Sun to a 35% brightness lift, keeping its surface detail and flare treatment intact.

## 0.2.378 - 2026-07-12

- Made the Space Sun 50% lighter while preserving its restored surface detail and fuller tapered flare treatment.

## 0.2.377 - 2026-07-12

- Restored the Space Sun's stronger surface detail and fuller flare coverage, while improving its prominences with tapered, varied plasma strands and hotter inner highlights.

## 0.2.376 - 2026-07-12

- Made the Space Sun more realistic with a warmer white-light surface, natural edge darkening, a finer red chromosphere, and fewer prominence loops clustered into active regions instead of surrounding the whole star.

## 0.2.375 - 2026-07-12

- Made the Space asteroid belt more realistic using a sampled NASA/JPL main-belt orbital profile, Jupiter resonance gaps, composition and lighting variation, and sparse close-range views instead of a dense movie-style rock field.

## 0.2.374 - 2026-07-12

- Reworked the Space asteroid belt into a more natural particulate field with subtle gaps, depth, varied specks, and smoother orbital motion while reducing its per-frame CPU work.

## 0.2.373 - 2026-07-11

- Fixed the Space left control panel and game menu layout after the Create and Missions cleanup.

## 0.2.372 - 2026-07-11

- Fixed Space failing to open after the Create and Missions cleanup by restoring its core render and simulation loop.

## 0.2.371 - 2026-07-11

- Smoothed the Space loading screen's final phase on slower connections.

## 0.2.370 - 2026-07-11

- Removed unused Create and Missions features from the Space lab game menu.

## 0.2.369 - 2026-07-11

- Smoothed the Space loading sequence so its stages and progress advance steadily while the real scene continues loading underneath.

## 0.2.368 - 2026-07-11

- Simplified the Space loading animation to three orbiting bodies with matching recent-path trails.

## 0.2.367 - 2026-07-11

- Corrected the Space loading orbital animation so bodies and their paths move together.

## 0.2.366 - 2026-07-11

- Redesigned the Space lab loading screen around a clearer orbital system display with real loading progress.

## 0.2.365 - 2026-07-11

- Space lab now finishes loading its scene textures before opening the simulation, avoiding texture-related lag after entry.

## 0.2.364 - 2026-07-11

- Reduced Space lab texture downloads by serving WebP versions of its color imagery while keeping lighting-detail maps intact.

## 0.2.363 - 2026-07-11

- Made the Space lab start faster and show clearer loading progress, while high-detail textures continue loading in the background.

## 0.2.362 - 2026-07-11

- Fixed the Space lab Objects panel collapse button so it actually hides the object list.

## 0.2.361 - 2026-07-10

- Fixed Space lab body creation controls, improved mobile control accessibility, and reduced the default Space texture load.

## 0.2.360 - 2026-07-05

- Improved music adding and management with a clearer signed-in upload control, owner-side song search, and an edit panel that stays near the top instead of being buried below long track lists.

## 0.2.359 - 2026-06-20

- Removed the abandoned YouTube URL import option from the music draft tools.

## 0.2.357 - 2026-06-17

- Fixed public playlist cover uploads still failing with HTTP 413 after image selection.

## 0.2.356 - 2026-06-17

- Fixed large music cover uploads that could fail with HTTP 413 even when the cover image itself was within the allowed size.

## 0.2.355 - 2026-06-17

- Fixed music playlist cover uploads so selected playlist art is saved and shown.

## 0.2.354 - 2026-06-17

- Fixed the music playlist cover button so selected cover images are reliably picked for upload.

## 0.2.353 - 2026-06-16

- Improved music cover uploads so large selected images are prepared before upload.

## 0.2.352 - 2026-06-16

- Fixed playlist cover changes so newly uploaded playlist art appears immediately.

## 0.2.351 - 2026-06-16

- Improved the desktop music player visualizer with a fuller waveform-style motion across the whole footer.

## 0.2.350 - 2026-06-16

- Improved the desktop music player waveform so the full-width visualizer moves more naturally across the whole player.

## 0.2.349 - 2026-06-16

- Fixed iPad music track rows so song titles stay visible.

## 0.2.348 - 2026-06-16

- Improved the mobile music library so playlists and albums work as clearer collapsed source pickers before showing tracks.

## 0.2.347 - 2026-06-16

- Improved iPhone background playback by keeping mobile Safari on native audio playback instead of the visualizer audio path.

## 0.2.346 - 2026-06-16

- Smoothed the signed-in music upload quota label near the 1 GB limit.

## 0.2.345 - 2026-06-16

- Fixed music row cover play buttons so the generic button height no longer stretches them.

## 0.2.344 - 2026-06-16

- Fixed music cover button boxes so row and now-playing covers are square.

## 0.2.343 - 2026-06-16

- Corrected music cover play buttons so the full cover stays visible instead of being cropped.

## 0.2.342 - 2026-06-16

- Fixed music row cover play buttons so album art remains square.

## 0.2.341 - 2026-06-16

- Fixed music album assignment so adding a user-uploaded track to an album keeps it in the all-tracks library and targets the exact album.
- Replaced the separate row play button with a cover-art play overlay.
- Reduced false playback warning toasts when audio is already playing.

## 0.2.340 - 2026-06-16

- Moved music status notifications to a top-right toast so they no longer affect the player layout.

## 0.2.339 - 2026-06-16

- Added hover highlighting to music track rows.

## 0.2.338 - 2026-06-16

- Moved music song actions into a right-click/action menu and added owner YouTube URL audio import to drafts.

## 0.2.337 - 2026-06-16

- Improved the signed-in music upload flow with drag-and-drop and a cleaner batch details step.

## 0.2.336 - 2026-06-16

- Added album, artist, year, and cover options for signed-in music uploads, with user-owned album grouping.

## 0.2.335 - 2026-06-16

- Let signed-in users delete music tracks they uploaded themselves.

## 0.2.334 - 2026-06-15

- Reduced the overall music page UI sizing so the player and library feel less zoomed in.

## 0.2.333 - 2026-06-15

- Matched music playlist row sizing to album rows so the library sidebar is more consistent.

## 0.2.332 - 2026-06-15

- Improved the phone music library with collapsible Playlists and Albums sections and roomier playlist rows.

## 0.2.331 - 2026-06-15

- Improved music lock-screen/background playback behavior on iPhone and iPad.

## 0.2.330 - 2026-06-15

- Added signed-in user music uploads with a 1GB quota and immediate shared-library publishing.

## 0.2.329 - 2026-06-15

- Fixed empty music Actions columns showing when no row actions are available.

## 0.2.328 - 2026-06-15

- Fixed invisible music action icons on iPad Safari.

## 0.2.327 - 2026-06-15

- Fixed music track actions being pushed out of view on iPad/tablet widths.

## 0.2.326 - 2026-06-15

- Hid the shared footer on phone-width music pages while keeping it on tablet and desktop.

## 0.2.325 - 2026-06-15

- Improved the music page on iPad and iPhone with a cleaner responsive layout and fixed compact player overlap.

## 0.2.324 - 2026-06-15

- Moved music library search and sort above the playlist list controls.

## 0.2.323 - 2026-06-15

- Added playlist renaming from editable playlist pages.

## 0.2.322 - 2026-06-15

- Added editable playlist covers, moved SoundCloud Files volumes into playlists, and fixed playlist track time alignment.

## 0.2.321 - 2026-06-15

- Fixed SoundCloud Files volume albums being merged across different artists.

## 0.2.320 - 2026-06-15

- Removed the experimental browser-local music folder/file mode.

## 0.2.319 - 2026-06-15

- Fixed music playback being blocked when browser visualizer setup fails.

## 0.2.318 - 2026-06-15

- Fixed music playback starts being blocked on some browsers after selecting a track.

## 0.2.317 - 2026-06-15

- Added direct local audio file selection to music local mode, alongside whole-folder selection.

## 0.2.316 - 2026-06-15

- Fixed a music state refresh issue that could make playlists disappear while navigating.

## 0.2.315 - 2026-06-15

- Fixed music status messages so they no longer shift the fixed player controls.

## 0.2.314 - 2026-06-15

- Added a remove-from-playlist action for music playlist track rows.

## 0.2.313 - 2026-06-15

- Made local folder music mode signed-in and browser-persistent when folder permission remains granted.

## 0.2.312 - 2026-06-15

- Added local folder mode for browser-only music playback without uploading audio files.

## 0.2.311 - 2026-06-15

- Changed the default music library sort to Artist.

## 0.2.310 - 2026-06-15

- Improved music album search for mixed-artist albums and cleaned Tyler/Bastard metadata.

## 0.2.309 - 2026-06-15

- Added a visible shuffle active state and fixed cramped album rows in the music rail.

## 0.2.308 - 2026-06-15

- Kept fresh music page loads on All tracks instead of auto-selecting the first album.

## 0.2.307 - 2026-06-15

- Made the now-playing title jump back to its album or playlist and tightened music table header alignment.

## 0.2.306 - 2026-06-15

- Restored the music player waveform as a full-width player background.

## 0.2.305 - 2026-06-15

- Added release-year import and year sorting for the music album library.

## 0.2.304 - 2026-06-15

- Added automatic lyric import for uploaded music when the audio file already contains embedded lyrics.

## 0.2.303 - 2026-06-15

- Moved music track search into the selected album/playlist header, added left-rail library search/sort, and added playlist drag reordering.

## 0.2.302 - 2026-06-15

- Fixed the music footer/player order, tightened the music page density, and made the left playlist/album rail more compact.

## 0.2.301 - 2026-06-15

- Restored the shared actora.art footer on the music page above the fixed music player.

## 0.2.300 - 2026-06-15

- Replaced the music playlist add dropdowns with compact in-page playlist menus.

## 0.2.299 - 2026-06-15

- Added real track durations to the music table and made playlist add controls available for every playlist the signed-in viewer can edit.

## 0.2.298 - 2026-06-15

- Fixed music track table column alignment and added a seek bar with elapsed/total time to the persistent player.

## 0.2.297 - 2026-06-15

- Fixed music album grouping so mixed-artist albums stay together instead of splitting into separate albums per track artist.

## 0.2.296 - 2026-06-15

- Added clearer music playlist add controls for selected track lists and individual tracks.
- Fixed confusing music page state where All tracks could still show the current album cover, Manage kept stale edit forms open, and the fixed player sat too tightly over page content.

## 0.2.295 - 2026-06-15

- Fixed the main music Shuffle action so it starts shuffled playback for the selected album, playlist, library, or search results.
- Fixed playlist creation so the plus button opens the create field instead of sitting disabled.

## 0.2.294 - 2026-06-15

- Fixed music shuffle so playback uses a real shuffled order, avoids immediate random repeats, and makes previous follow listening history.
- Stopped the player from silently looping albums/playlists when no repeat control exists, and replaced the fake volume bar with a working slider.

## 0.2.293 - 2026-06-15

- Fixed the collapsed lyrics rail on `/music` so it actually gives space back to the track list.

## 0.2.292 - 2026-06-15

- Tightened `/music` behavior by removing dead controls, stacking playlists and albums in one left rail, making lyrics collapsible, and improving batch album uploads with embedded metadata.

## 0.2.291 - 2026-06-15

- Tightened the `/music` layout density so the page shows more of the album and track list at once.

## 0.2.290 - 2026-06-15

- Reworked `/music` around a clearer playlist, album, track, lyrics, and bottom-player layout with icon controls.

## 0.2.289 - 2026-06-15

- Fixed music uploads for normal song-sized files and made upload status feedback clearer.

## 0.2.288 - 2026-06-15

- Added `/music`, a public music library and player with albums, playlists, lyrics access, visualizer, and a persistent bottom player.
- Added owner-managed uploads and drafts for publishing music to the public library.

## 0.2.287 - 2026-05-30

- Added locked `actoraOS v<joined-version> Beta` badges for beta-era accounts.
- Added profile status pills, profile theme presets, and custom accent colors.

## 0.2.284 - 2026-05-28

- Fixed public profile page caching so signed-in visitors' account footer state is never served with public cache headers.

## 0.2.283 - 2026-05-28

- Tightened profile image uploads so avatar and badge image data must match the declared PNG, JPEG, or WebP type.

## 0.2.282 - 2026-05-28

- Fixed social request notifications so accepting or declining a friend request does not make the handled request unread again.

## 0.2.281 - 2026-05-28

- Fixed social notifications so DMs from ended friendships no longer leave an unread badge with no visible thread.

## 0.2.280 - 2026-05-24

- Retired Dicky's public site surface and removed the hidden terminal shortcut.

## 0.2.279 - 2026-05-23

- Changed the terminal find command wording to "find a profile".

## 0.2.278 - 2026-05-23

- Rewrote the terminal `what?` response into a clearer usage flow.
- Shortened the terminal find command wording to "find a username".

## 0.2.277 - 2026-05-23

- Updated the homepage terminal so account commands match sign-in state: guests see register/login, and signed-in users see logout.
- Removed the unused `cat` and `whoareu` terminal commands.

## 0.2.276 - 2026-05-23

- Fixed live social updates jumping conversations back to the top.

## 0.2.275 - 2026-05-23

- Added live social updates so DMs and social notifications can arrive without refreshing the page.

## 0.2.274 - 2026-05-23

- Fixed iPhone Safari zooming the page when focusing the social message input.

## 0.2.273 - 2026-05-23

- Fixed the mobile footer so the construction notice and actoraOS link no longer cover the social button.

## 0.2.272 - 2026-05-23

- Fixed shared social message bubbles so incoming and outgoing messages both size to their text.

## 0.2.271 - 2026-05-23

- Made one-way System/Aurora message bubbles use a consistent readable width. Replaced by 0.2.272's shared text-sized bubble alignment.

## 0.2.270 - 2026-05-23

- Updated social notifications so opening an unread System or DM thread clears that thread's badge immediately, and System messages now show Aurora as their sender.

## 0.2.269 - 2026-05-23

- Added notification badges inside the social popup and kept the footer social label from shifting when the badge appears.

## 0.2.268 - 2026-05-23

- Fixed a footer social notification badge regression that could make the site stop responding.

## 0.2.267 - 2026-05-23

- Added a footer social notification count for new Sys notices and incoming DMs.

## 0.2.266 - 2026-05-23

- Fixed the footer `social` DM send button and removed the popup shadow.

## 0.2.265 - 2026-05-23

- Reworked the footer `social` popup into a compact support-chat-style inbox anchored above the shared footer instead of a docked panel.

## 0.2.264 - 2026-05-23

- Added social v0: exact username finding from the homepage terminal, profile friend requests, a footer `social` popup, Sys request notifications, and friends-only DMs.

## 0.2.263 - 2026-05-22

- Fixed `/lab/space` startup on iPad/tablet-sized touch devices by using a lighter initial graphics path.

## 0.2.262 - 2026-05-22

- Fixed the Wall toolbar so pending erases do not show as available characters before they are confirmed.

## 0.2.261 - 2026-05-22

- Let `/account` avatar upload limits span the top profile block instead of being squeezed under the avatar.

## 0.2.260 - 2026-05-22

- Moved `/account` avatar upload limits text into the avatar upload area.

## 0.2.259 - 2026-05-22

- Clarified `/account` profile saving so bio/links and badge saves are visibly separate.

## 0.2.258 - 2026-05-22

- Cleaned up `/account` profile layout spacing, avatar controls, and link/badge/passkey separation.

## 0.2.257 - 2026-05-22

- Fixed `/account` avatar uploads and made avatar image selection/clearing save immediately.

## 0.2.256 - 2026-05-22

- Added editable username/display name on `/account` and made public profiles show display name as the main heading with username as the handle.

## 0.2.255 - 2026-05-22

- Fixed /u/:username profile footers so signed-in visitors are identified immediately instead of first showing @guest, and tightened footer alignment on short profile pages.

## 0.2.254 - 2026-05-22

- Matched /u/:username profile pages to the site's normal footer styling and identity behavior.

## 0.2.253 - 2026-05-22

- Restored profile-page footer navigation, compacted badge editing on /account, removed badge descriptions, and improved profile image upload handling.

## 0.2.252 - 2026-05-22

- Cleaned up account profile settings, made profile visibility switch immediately, and removed text-based avatar/badge icons from public profiles.

## 0.2.251 - 2026-05-22

- Added opt-in public profiles at `/u/:username` with account-managed bios, links, avatars, and display-only badges.

## 0.2.250 - 2026-05-22

- Made the Space startup loader dots faster and easier to see.

## 0.2.249 - 2026-05-22

- Made the Space startup loader dot animation more reliable after page refreshes.

## 0.2.248 - 2026-05-21

- Reversed the Space startup loader orbit animation direction so the arc fade trails behind the bright edge.

## 0.2.247 - 2026-05-21

- Lowercased the Space startup loader label to `loading`.

## 0.2.246 - 2026-05-21

- Set Space's default simulation speed to `1 hour/s` and cleaned up the startup loader animation.

## 0.2.245 - 2026-05-21

- Smoothed the Space startup loader animation and replaced the visible asset counter with a simple animated `Loading...` label.

## 0.2.244 - 2026-05-21

- Replaced the plain Space startup loader with an animated orbital loading screen and a real asset counter tied to initial texture loading.

## 0.2.243 - 2026-05-21

- Added a real startup loading screen to `/lab/space` so the simulation waits to appear until its initial textures and first render are ready.

## 0.2.242 - 2026-05-21

- Upgraded Mimas and Tethys in `/lab/space` to source-guided 4K and 8K visual texture variants.

## 0.2.241 - 2026-05-21

- Upgraded Titan in `/lab/space` to source-guided 4K and 8K visual texture variants.

## 0.2.240 - 2026-05-21

- Upgraded Enceladus, Dione, Rhea, and Iapetus in `/lab/space` to source-guided 4K and 8K visual texture variants.

## 0.2.239 - 2026-05-20

- Made Dicky's Sound Forge site at `dicky.actora.art` publicly accessible.

## 0.2.238 - 2026-05-20

- Upgraded Ganymede and Callisto in `/lab/space` to source-guided 4K and 8K visual texture variants with cleaner globe continuity.

## 0.2.237 - 2026-05-20

- Upgraded Europa in `/lab/space` to repaired USGS/Voyager-Galileo-derived 4K and 8K texture variants with cleaner globe continuity.

## 0.2.236 - 2026-05-20

- Upgraded Io in `/lab/space` to repaired USGS/Galileo-derived 4K and 8K texture variants for cleaner close-up viewing.

## 0.2.235 - 2026-05-20

- Slowed Earth cloud drift in `/lab/space` so the cloud layer is only slightly faster than Earth's surface rotation.

## 0.2.234 - 2026-05-20

- Restored Earth cloud drift in `/lab/space` to the two-simulation-hour relative period.

## 0.2.233 - 2026-05-20

- Tuned Earth cloud drift in `/lab/space` to a five-simulation-hour relative period.

## 0.2.232 - 2026-05-20

- Made Earth cloud drift in `/lab/space` more noticeable at real-time speed while keeping it tied to simulation time.

## 0.2.231 - 2026-05-20

- Adjusted Earth cloud drift in `/lab/space` so cloud motion follows simulation time instead of the browser clock.

## 0.2.230 - 2026-05-20

- Added slow Earth cloud drift to `/lab/space`, giving the cloud layer gentle motion independent from the planet surface.

## 0.2.229 - 2026-05-20

- Fixed tidal-lock moon orientation: Phobos, Deimos, and other tidally locked moons no longer appear to rotate with the camera when tracking and orbiting them.

## 0.2.228 - 2026-05-19

- Removed an accidental hidden terminal alias.

## 0.2.227 - 2026-05-19

- Hid private utility shortcuts from the terminal help/autocomplete surface while keeping them runnable.

## 0.2.226 - 2026-05-19

- Added a `dicky` terminal command that opens Dicky's Sound Forge site.

## 0.2.225 - 2026-05-19

- Restored the `/lab/space` Asteroid belt row qualifier as `visual` instead of the longer `visual layer` copy.

## 0.2.224 - 2026-05-19

- Removed the visible `visual layer` subtitle from the `/lab/space` Asteroid belt row.

## 0.2.223 - 2026-05-19

- Removed the broad spherical Sun outer corona shells and anchored `/lab/space` prominence arcs into the surface.

## 0.2.222 - 2026-05-19

- Replaced the fixed-size `/lab/space` Sun fringe point haze with tighter world-scaled chromosphere fringe and plume shells.

## 0.2.221 - 2026-05-19

- Added a stronger fuzzy red-orange Sun edge fringe and denser limb haze around the `/lab/space` corona.

## 0.2.220 - 2026-05-19

- Added irregular near-surface Sun corona wisps and subtle plasma dust around the `/lab/space` prominence arcs.

## 0.2.219 - 2026-05-19

- Reduced the largest `/lab/space` Sun prominence arcs so the corona scale sits closer to the surface.

## 0.2.218 - 2026-05-19

- Reworked the `/lab/space` Sun corona into 3D plasma shells and prominence filaments instead of a flat glow sprite.

## 0.2.217 - 2026-05-19

- Switched `/lab/space` Sun rendering back to the SolarSystemScope texture with a brighter emissive shader pass.

## 0.2.216 - 2026-05-19

- Switched `/lab/space` Saturn, Uranus, and Neptune to SolarSystemScope texture sources.

## 0.2.215 - 2026-05-19

- Switched `/lab/space` Jupiter to SolarSystemScope high/low quality textures.

## 0.2.214 - 2026-05-19

- Switched `/lab/space` Mercury to SolarSystemScope high/low quality textures.

## 0.2.213 - 2026-05-19

- Made Venus' atmosphere in `/lab/space` rotate independently from the surface.

## 0.2.212 - 2026-05-19

- Added SolarSystemScope Venus surface and atmosphere textures to `/lab/space` quality modes.

## 0.2.211 - 2026-05-19

- Switched `/lab/space` Mars color rendering to SolarSystemScope 8K in `high` quality and 2K in `low` quality.

## 0.2.210 - 2026-05-19

- Moved the `/lab/space` simulation date into the `time` control header.

## 0.2.209 - 2026-05-19

- Right-aligned the `/lab/space` controls-panel readout values so `time` lines up with the other right-edge controls.

## 0.2.208 - 2026-05-19

- Moved the `/lab/space` object-names checkbox to the end of its row.

## 0.2.207 - 2026-05-19

- Restored the original Sun texture in `/lab/space` for both quality modes.

## 0.2.206 - 2026-05-19

- Tightened the `/lab/space` `quality` dropdown so it renders as a compact inline control.

## 0.2.205 - 2026-05-19

- Replaced the `/lab/space` optimization-mode checkbox with a `quality` dropdown offering `high` and `low`.

## 0.2.204 - 2026-05-19

- Added a `/lab/space` optimization mode control for switching primary body and sky textures between high-detail and lower-bandwidth variants.

## 0.2.203 - 2026-05-19

- Switched `/lab/space` Moon and Sun rendering to SolarSystemScope 8K texture assets.

## 0.2.202 - 2026-05-19

- Switched `/lab/space` Earth rendering to SolarSystemScope 8K day, night, normal, specular, and cloud textures.

## 0.2.201 - 2026-05-19

- Fixed `/lab/space` trail tails so they fade transparent instead of darkening into a black line over bright bodies.

## 0.2.200 - 2026-05-19

- Fixed short `/lab/space` trail settings so tiny close-orbit bodies such as Mars's moons and ISS keep visible trail arcs instead of disappearing.

## 0.2.199 - 2026-05-19

- Made `/lab/space` object-name labels collapse child objects into their leading body at distant views, reducing Moon/ISS and large moon-system label clutter until the camera is close enough.

## 0.2.198 - 2026-05-18

- Made `/lab/space` object-name labels follow moving bodies smoothly.

## 0.2.197 - 2026-05-18

- Removed a retired prototype from the live Lab.

## 0.2.196 - 2026-05-18

- Moved the Actora web shell to `/projects/actora` and removed it from the Lab list.

## 0.2.195 - 2026-05-18

- Regenerated favicon ICO assets and made favicon generation reproducible from frontend dependencies.

## 0.2.194 - 2026-05-18

- Improved Liminal, Wall, and Orbits lifecycle handling around pointer lock, saved Wall tool preferences, and late ISS model loads.

## 0.2.193 - 2026-05-18

- Improved terminal and account-page auth status handling so failed auth actions surface as errors instead of settling as successful UI states.

## 0.2.192 - 2026-05-18

- Improved Wall shortcut focus handling and blank-character validation, and avoided creating Wall budget records for invalid or no-op Wall actions.

## 0.2.191 - 2026-05-18

- Disabled footer forward navigation when the browser cannot confirm forward history, and tightened chat request validation before limit handling.

## 0.2.190 - 2026-05-18

- Fixed account-page logout failure handling so the page stays on the account screen and shows an error if logout does not complete.

## 0.2.189 - 2026-05-18

- Moved the `see whole system` explanation into the left controls, placed the camera button next to pause, and improved distant free-roam zoom scaling.

## 0.2.188 - 2026-05-18

- Improved `/lab/space` free-roam camera behavior near bodies and added a `see whole system` action that tracks the Sun from a whole-system distance.

## 0.2.187 - 2026-05-18

- Lowered `/lab/space` Earth's floating night-light overlay to just above the surface.

## 0.2.186 - 2026-05-18

- Lowered `/lab/space` Earth's floating night-light overlay another small step toward the surface.

## 0.2.185 - 2026-05-18

- Lowered `/lab/space` Earth's floating night-light overlay slightly toward the surface while keeping it separate from the surface material.

## 0.2.184 - 2026-05-18

- Restored `/lab/space` Earth night lights to the previous floating overlay above the surface and below the cloud layer.

## 0.2.183 - 2026-05-18

- Restored `/lab/space` Earth night lights to the older night-map source and removed the seam mask that caused a black line.

## 0.2.182 - 2026-05-18

- Tuned `/lab/space` close-up Earth night rendering so the nighttime texture seam is hidden and city lights read less blue.

## 0.2.181 - 2026-05-18

- Improved `/lab/space` close-up body rendering so Earth night lights sit on the surface under the cloud layer and spherical planets/moons have smoother silhouettes.

## 0.2.180 - 2026-05-18

- Reworked the `/lab/space` asteroid belt so distant views show a faint haze, closer views reveal dust, and the grains drift slowly around the Sun.

## 0.2.179 - 2026-05-18

- Tuned the `/lab/space` asteroid belt so it is dimmer from far away and stays faintly visible longer while zooming in.

## 0.2.178 - 2026-05-18

- Added a faint default-on asteroid belt dust layer to `/lab/space`, with a new Objects-panel toggle for hiding or showing it.

## 0.2.177 - 2026-05-16

- Fixed Aurora chat unarchive behavior so the chat you unarchive stays open instead of jumping to another active chat.

## 0.2.176 - 2026-05-16

- Corrected `/lab/space` ISS orientation so the station tracks its low-Earth orbit direction with a steadier Earth-relative attitude.

## 0.2.175 - 2026-05-16

- Inverted `/lab/space` one-finger mobile look so swiping feels like pulling the scene instead of pushing the camera.

## 0.2.174 - 2026-05-16

- Removed the redundant `change body` button from the `/lab/space` phone selected-body sheet.

## 0.2.173 - 2026-05-16

- Fixed `/lab/space` mobile touch handling so one-finger swipes rotate/look instead of zooming.

## 0.2.172 - 2026-05-16

- Reworked `/lab/space` phone controls into a compact top bar, bottom action rail, and one contextual bottom sheet instead of floating panels over the scene.

## 0.2.171 - 2026-05-16

- Moved the collapsed `/lab/space` mobile bodies bar out of the middle of the screen when no body is selected.

## 0.2.170 - 2026-05-16

- Reduced `/lab/space` mobile panel obstruction by opening phone-width views with compact controls and a smaller selected-body inspector.

## 0.2.169 - 2026-05-16

- Improved `/lab/space` Track navigation so selecting bodies from the whole-system view lands at a readable close distance instead of staying far away.

## 0.2.168 - 2026-05-16

- Darkened the ISS Earth-shadow view in `/lab/space` so it no longer looks sunlit while behind Earth.

## 0.2.167 - 2026-05-16

- Updated `/lab/space` so the ISS model follows its orbit frame and darkens when Earth blocks sunlight.

## 0.2.166 - 2026-05-16

- Swapped `/lab/space` to a small official NASA ISS model trial so the International Space Station can be judged live before later real-world orientation work.

## 0.2.165 - 2026-05-16

- Maintenance update for frontend dependencies and the site terminal help command.

## 0.2.164 - 2026-05-15

- Maintenance update for site hardening and reliability.

## 0.2.163 - 2026-05-14

- Smoothed `/lab/space` close Track motion at low and mid time rates so ISS/Earth views advance every rendered frame instead of jumping by one-minute chunks, and removed the close-pass timestep warning from the normal player panel.
- Fixed the `/lab/space` smoke check's mobile reload/touch-camera coverage so the guardrail is reliable again.

## 0.2.162 - 2026-05-14

- Updated `/lab/world-of-war` with versioned higher-resolution generated map assets and same-source reference borders so close zoom has less texture pixelation and less visible border/land mismatch.

## 0.2.161 - 2026-05-14

- Cleaned `/lab/world-of-war` into a quieter map-surface checkpoint: removed debug/status chrome and footer overlay, reduced city dots to a sparse reference set, filtered Baikonur-style lease markers from overlays, and kept the static globe ready for future dynamic gameplay layers.

## 0.2.160 - 2026-05-14

- Restored `/lab/world-of-war` with a real-data Natural Earth globe shell: 1:10m-derived country/coast/admin outlines, generated land texture, small zoom-gated labels/city dots, and deeper globe inspection controls before gameplay work.

## 0.2.159 - 2026-05-14

- Removed the `/lab/world-of-war` globe-shell checkpoint from the live Lab after visual review; the experiment is returning to map-data/design review before another public prototype.

## 0.2.158 - 2026-05-14

- Added the first `/lab/world-of-war` globe-shell checkpoint: a clean-room proof-of-feel for a future real-Earth territory-control experiment with rotate/zoom globe interaction, hand-authored approximate Europe theater lines, city/capital markers, and clear scope notes before conquest systems.

## 0.2.157 - 2026-05-12

- Updated `/lab/actora` action queue behavior so local saves normalize queued actions more like the prototype, Hang out blocks duplicate/dead targets, and queued actions resolve only in the first advanced month.
- Added source-shaped personal action records and tightened Hang out/social decay link syncing for active, dead, and drifted social relationships.

## 0.2.156 - 2026-05-12

- Updated `/lab/actora` so local saves persist a source-shaped event log backing History and Live feed while keeping existing browser saves compatible.

## 0.2.155 - 2026-05-12

- Reworked `/lab/actora` Profile into a compact source-backed card dashboard with drillable details, honest Mood/Needs/Skills placeholders, Relationships tab handoff, and filtered recent records.

## 0.2.154 - 2026-05-12

- Improved `/lab/actora` History and Relationships browsing with year headers/year jump, source-style relationship filters/search, and cleaner player-facing recent record summaries.

## 0.2.153 - 2026-05-12

- Added source-shaped relationship inspect detail to `/lab/actora` for linked family/social/dead lives, including status, dates, core stats, and recent records.

## 0.2.152 - 2026-05-12

- Expanded `/lab/actora` Profile, Relationships, and History tabs so death/continuation state remains visible after handoff.

## 0.2.151 - 2026-05-12

- Expanded `/lab/actora` death/continuation state with source-shaped continuity candidate fields plus death overlay life summary and recent records.

## 0.2.150 - 2026-05-12

- Added source-shaped social grief effects to `/lab/actora`: active friend deaths can now lower happiness and create grief events/records.

## 0.2.149 - 2026-05-12

- Added first-pass death and continuation handling to `/lab/actora`: actors can become dead through old-age mortality, death records are written, and dead focused lives block further advancement.
- Added a continuation overlay for choosing a living linked actor and continuing with a `New Life` marker.

## 0.2.148 - 2026-05-12

- Added custom skip-month input to `/lab/actora`, matching the prototype's numeric custom skip path alongside presets.
- Custom skip accepts up to four digits, rejects `0`, and advances through the normal month-by-month local simulation path.

## 0.2.147 - 2026-05-12

- Updated `/lab/actora` Hang out and monthly social decay so social relationship changes sync into normalized world links instead of only local relationship rows.
- Hang out now writes source-shaped spend-time event records; drift marks social world links as former when closeness reaches zero.

## 0.2.146 - 2026-05-12

- Updated `/lab/actora` meeting choices so introduced NPCs are source-shaped actors with culture-aware names, source age/stat rules, actor records, and social links.
- Added parity/smoke coverage for meeting-generated NPCs.

## 0.2.145 - 2026-05-12

- Added source-backed monthly family birth simulation to `/lab/actora`; eligible families can now welcome later younger siblings during month advancement.
- Later sibling births create real generated child actors, family links, birth records, and a sibling-only player-facing event when relevant.

## 0.2.144 - 2026-05-12

- Added source-shaped startup older siblings to `/lab/actora`; eligible new lives can now include real sibling family actors and family links.
- Sibling-gated monthly events can now become eligible when startup sibling links exist.

## 0.2.143 - 2026-05-12

- Updated `/lab/actora` monthly events to use the full current source-backed human event table, including age/stage, trait, and family-role gates.
- Parent family events can now arise from startup mother/father links while sibling events remain blocked until older siblings exist.

## 0.2.142 - 2026-05-12

- Changed `/lab/actora` actions and monthly events to use source-shaped outcome objects, matching the Actora prototype event contract more closely.
- Kept existing local saves compatible while preparing the local loop for fuller event and relationship consequences.

## 0.2.141 - 2026-05-12

- Added source-shaped startup family scaffolding to `/lab/actora`: new local lives now create mother/father family roles separately from social relationship tiers.
- Moved browser save keys forward for the updated local game-state shape.

## 0.2.140 - 2026-05-12

- Corrected `/lab/actora` local game startup timing so new lives begin on the prototype Year 1 / Month 1 timeline at age 0 / Infant.
- Moved browser save keys forward so older local saves with the previous date model do not load into the corrected timeline.

## 0.2.139 - 2026-05-12

- Expanded `/lab/actora` character creation geography to the current Actora prototype set: 12 countries and 43 cities.
- Added source-backed parity checks for the ongoing Actora web port so future work is measured against the Python prototype instead of partial manual copies.

## 0.2.138 - 2026-05-11

- Removed gender-identity copy from `/lab/actora` character creation entirely; creation now shows only the actual creation identity fields while lifecycle identity choices remain in play.

## 0.2.137 - 2026-05-11

- Corrected `/lab/actora` creation so gender identity is not chosen during character creation; new local lives begin at birth and preserve the teen identity popup flow.

## 0.2.136 - 2026-05-11

- Updated `/lab/actora` character creation so its questionnaire uses the full prototype question set and closer prototype stat/trait behavior before play starts.

## 0.2.135 - 2026-05-11

- Made Character Creation the required `/lab/actora` entry flow before play, with identity, location, appearance, questionnaire/manual creation modes, review, and adult game-state creation instead of starting as a random child.

## 0.2.134 - 2026-05-11

- Expanded `/lab/actora` with a richer local-only prototype loop: human identity, appearance, location, canonical stats/attributes, trait sleep modifiers, month-by-month advancement, pending choices, meeting-generated social links, Hang out actions, relationship state, and fuller profile/history surfaces.

## 0.2.133 - 2026-05-11

- Switched `/lab/actora` to a dark desktop-friendly game surface while keeping the local interactive life loop.

## 0.2.132 - 2026-05-11

- Replaced the static `/lab/actora` mock with a local interactive life loop: saved local state, primary stats, event history, action queue, month advancement, skip-time presets, and Life/Actions/Profile/Relationships/History tabs.

## 0.2.131 - 2026-05-11

- Simplified `/lab/actora` toward a calmer BitLife-like life screen with fewer panels, lighter visuals, clearer controls, and less visual noise.

## 0.2.130 - 2026-05-11

- Cleaned `/lab/actora` dashboard mock copy so it uses canonical placeholder surfaces instead of invented stats, lore, relationship scores, tone labels, or cryptic controls.

## 0.2.129 - 2026-05-11

- Redesigned `/lab/actora` from a scrollable web shell into a fixed-viewport game dashboard with a compact run header, current-life card, action cards, actor state, relation/history surfaces, bottom tabs, and month controls.

## 0.2.128 - 2026-05-11

- Added the first static `/lab/actora` game-mode shell with start/save-lite controls, actor HUD, time controls, action cards, queue, event feed, city context, and Profile/Relationships/History navigation cards.
- Added `/lab/actora` to the Lab list.

## 0.2.127 - 2026-05-10

- Fixed `/lab/space` ISS C Track centering so the camera targets the rendered station.

## 0.2.126 - 2026-05-10

- Swapped `/lab/space` ISS rendering to NASA 3D Resources ISS (C) High Res source for testing before optimization.

## 0.2.125 - 2026-05-10

- Fixed `/lab/space` Track zoom for tiny realistic-scale objects such as ISS.

## 0.2.124 - 2026-05-10

- Restored realistic ISS visual scaling in `/lab/space`; it no longer uses artificial render inflation.

## 0.2.123 - 2026-05-10

- Fixed the ISS visual scale in `/lab/space` so it no longer renders absurdly larger than major bodies.

## 0.2.122 - 2026-05-10

- Shortened the `/lab/space` display name for the International Space Station to `ISS` so it fits better in the mobile inspector.

## 0.2.121 - 2026-05-09

- Added the International Space Station to `/lab/space` as an Earth-orbiting spacecraft with a lightweight NASA 3D Resources model.

## 0.2.120 - 2026-05-09

- Added baseline mobile touch camera controls to `/lab/space`: one-finger drag looks around, pinch zooms, and two-finger vertical drag follows the existing dolly behavior.

## 0.2.119 - 2026-05-09

- Fixed a phone-width `/lab/space` layout bug where selecting a body made the selected-body inspector overlap the bodies panel.

## 0.2.118 - 2026-05-09

- Fixed `/lab/space` body visibility while tracking so hiding and then unhiding a tracked body restores Track instead of leaving the body feeling lost.

## 0.2.117 - 2026-05-09

- Matched the `/lab/space` bodies panel width to the selected-body inspector for a more consistent right-side layout.

## 0.2.116 - 2026-05-09

- Cleaned `/lab/space` time/menu copy so time rates switch to hours at 60 minutes, the time readout drops `TDB`, and the game menu removes redundant helper text.

## 0.2.115 - 2026-05-09

- Polished `/lab/space` panel controls so hint/menu/collapse ordering, hamburger selection, pause width, spawn toggle centering, and save-slot action buttons feel cleaner.

## 0.2.114 - 2026-05-09

- Stabilized the `/lab/space` time-rate readout so it shows requested speed first with the effective speed in parentheses when needed, and changed Space/chat hint buttons to `?` for consistency with Wall.

## 0.2.113 - 2026-05-09

- Changed `/lab/space` time controls from raw `Nx` multipliers to human labels like `real time`, `1 min/s`, and `1.2 year/s`, with an approximate effective rate shown when the browser cannot keep up.

## 0.2.112 - 2026-05-09

- Refreshed `/lab/space` documentation and added a browser smoke check covering the game menu, Space pause, stale Focus/edit wording, in-panel menu behavior, and body-relative Track switching.

## 0.2.111 - 2026-05-09

- Fixed the lab page Space card update text so it reflects recent `/lab/space` changes instead of stale `/lab/orbits` notes.

## 0.2.110 - 2026-05-09

- Changed `/lab/space` Track switching to preserve body-relative visual framing when moving from one tracked body to another.

## 0.2.109 - 2026-05-09

- Reorganized the `/lab/space` game menu into clear Game, Create, and Saves sections; renamed reset to reset simulation; and added Spacebar pause to hints.

## 0.2.108 - 2026-05-09

- Fixed the `/lab/space` hamburger menu UX so the save/load menu opens in the left panel flow and hides the main controls instead of overlaying the sliders.

## 0.2.107 - 2026-05-09

- Reworked the `/lab/space` hamburger into a native details menu so save/load, exit, and spawn controls reliably expand from the menu button.

## 0.2.106 - 2026-05-09

- Made the `/lab/space` selected-body inspector more compact with inline title/action controls and tighter readout rows.

## 0.2.105 - 2026-05-09

- Tightened `/lab/space` selected-body inspector sizing, moved exit and spawn-body controls into the hamburger menu, and added Spacebar play/pause.

## 0.2.104 - 2026-05-09

- Fixed `/lab/space` responsive panel sizing so controls and sliders remain clickable on narrower screens.

## 0.2.103 - 2026-05-09

- Added `/lab/space` as the user-facing space sandbox route, moved selected-body camera controls to Track-only, simplified the visible readouts, and added signed-in autosave plus three manual save slots.

## 0.2.101 - 2026-05-09

- Gave `/lab/orbits` orbit trails a small gap before each body so trails no longer run into the body center.

## 0.2.100 - 2026-05-09

- Removed the `/lab/orbits` future-path prediction prototype to reduce prototype weight and keep spawning/editing performance simpler.

## 0.2.99 - 2026-05-09

- Changed the `/lab/orbits` bodies list default so the Sun starts expanded while other systems start collapsed.

## 0.2.98 - 2026-05-09

- Moved `/lab/orbits` control hints from the scene footer into a `hints` tab on the left control panel.

## 0.2.97 - 2026-05-09

- Pulled Earth night-lights brightness back slightly in `/lab/orbits` after the first SolarSystemScope night-map tuning.

## 0.2.96 - 2026-05-08

- Brightened Earth night lights in `/lab/orbits` for the current SolarSystemScope Earth texture set.

## 0.2.95 - 2026-05-08

- Lowered Uranus ring opacity in `/lab/orbits` to `0.20`.

## 0.2.94 - 2026-05-08

- Lowered Uranus ring opacity in `/lab/orbits` to keep it visible but more realistic/subordinate.

## 0.2.93 - 2026-05-08

- Slightly dimmed Uranus rings in `/lab/orbits` while preserving the crisp source-derived texture.

## 0.2.92 - 2026-05-08

- Corrected Saturn/Uranus ring radial texture direction and rebuilt Jupiter rings with sharper source-pattern quality in `/lab/orbits`.

## 0.2.91 - 2026-05-08

- Replaced Uranus and Neptune ring strips in `/lab/orbits` with sharper source-quality ring texture assets.

## 0.2.90 - 2026-05-08

- Retuned Uranus and Neptune rings in `/lab/orbits` using Saturn's ring texture style as the visual anchor.

## 0.2.89 - 2026-05-08

- Reworked Jupiter, Uranus, and Neptune rings in `/lab/orbits` for a more consistent visible ring-asset style below Saturn's prominence.

## 0.2.88 - 2026-05-08

- Replaced Jupiter's procedural ring overlay with source-guided textured ring assets in `/lab/orbits` while preserving its faint dusty character.

## 0.2.87 - 2026-05-08

- Added a moon axis realism pass in `/lab/orbits`, aligning represented parent-facing moons to their current parent-relative orbit normals.

## 0.2.86 - 2026-05-08

- Added source-backed near-side yaw calibration for Europa, Ganymede, Callisto, and Titan in `/lab/orbits`.

## 0.2.85 - 2026-05-08

- Completed the first `/lab/orbits` moon tidal-lock audit pass by adding Neptune's inner moons to the parent-facing visual orientation set.

## 0.2.84 - 2026-05-08

- Extended calibrated tidal-lock visual behavior to the current default `/lab/orbits` moon systems.

## 0.2.83 - 2026-05-08

- Added first calibrated tidal-lock visual behavior for the Moon and Charon in `/lab/orbits`.

## 0.2.82 - 2026-05-08

- Added an adaptive `/lab/orbits` skybox fallback so lower-end contexts can use the 2K Stars + Milky Way texture while capable systems keep the 8K sky.

## 0.2.81 - 2026-05-08

- Tried the SolarSystemScope Stars + Milky Way 8K texture as the `/lab/orbits` sky background.

## 0.2.80 - 2026-05-08

- Removed retired `/lab/orbits` skybox bitmap assets after the procedural sky replaced them.

## 0.2.79 - 2026-05-08

- Added the first `/lab/orbits` visual obliquity calibration set and moved spin onto the dedicated spinning-surface layer.

## 0.2.78 - 2026-05-08

- Refactored `/lab/orbits` body visuals into separate orientation, spinning-surface, and ring layers for safer future tilt/texture calibration.

## 0.2.77 - 2026-05-08

- Aligned `/lab/orbits` ringed planet texture orientation with the visible ring planes.

## 0.2.76 - 2026-05-08

- Added visible `/lab/orbits` body spin without changing the restored ring/tilt baseline.

## 0.2.75 - 2026-05-08

- Rolled back the `/lab/orbits` orientation pass while it is redesigned.

## 0.2.73 - 2026-05-08

- Fixed `/lab/orbits` procedural sky stars drawing through planets.

## 0.2.72 - 2026-05-08

- Retuned the `/lab/orbits` procedural Milky Way-style star band to look less uniform and less like a straight line.

## 0.2.71 - 2026-05-08

- Replaced the blurry `/lab/orbits` bitmap skybox with a crisp procedural starfield and denser Milky Way-style star band.

## 0.2.70 - 2026-05-08

- Added a crisp star layer over the `/lab/orbits` generated skybox to reduce the blurry-backdrop feel.

## 0.2.69 - 2026-05-08

- Replaced the `/lab/orbits` skybox with a more readable generated Stars + Milky Way candidate.

## 0.2.68 - 2026-05-08

- Swapped `/lab/orbits` Earth to a 2K SolarSystemScope texture set for comparison.

## 0.2.67 - 2026-05-08

- Added a subtle Stars + Milky Way background to `/lab/orbits`.

## 0.2.66 - 2026-05-08

- Added irregular mesh geometry for Phobos and Deimos in `/lab/orbits`.

## 0.2.65 - 2026-05-08

- Added generated, source-guided texture maps for Neptune's small moons in `/lab/orbits`.

## 0.2.64 - 2026-05-08

- Added generated, source-guided texture maps for Uranus's main moons in `/lab/orbits`.

## 0.2.63 - 2026-05-08

- Added generated, source-guided texture maps for Mimas and Tethys in `/lab/orbits`.

## 0.2.62 - 2026-05-08

- Cache-busted the generated Triton and Charon texture files so browsers fetch the fixed maps instead of immutable cached older assets.

## 0.2.61 - 2026-05-08

- Replaced Triton and Charon placeholder maps with cleaner generated seamless texture maps.

## 0.2.60 - 2026-05-08

- Replaced broken Triton and Charon source-mosaic sphere maps with cleaner source-informed placeholder maps.

## 0.2.59 - 2026-05-08

- Added `/lab/orbits` texture maps for Triton and Charon.

## 0.2.58 - 2026-05-08

- Added `/lab/orbits` texture maps for Enceladus, Dione, Rhea, Iapetus, and Titan.

## 0.2.57 - 2026-05-08

- Added `/lab/orbits` texture maps for Io, Europa, Ganymede, and Callisto.

## 0.2.56 - 2026-05-08

- Increased `/lab/orbits` Jupiter ring visibility while keeping the rings faint and non-Saturn-like.

## 0.2.55 - 2026-05-08

- Refined `/lab/orbits` Jupiter and Neptune prototype rings so they follow their source ring structures more closely while staying faint and non-Saturn-like.

## 0.2.54 - 2026-05-08

- Improved `/lab/orbits` trail rendering to reduce close Track jitter while preserving full-system trails, attached body trails, and existing planet/ring visuals.

## 0.2.53 - 2026-05-08

- Rolled back the `/lab/orbits` 0.2.52 visual patch to restore Jupiter/Neptune ring overlays and attached trail behavior while the trail fix is redesigned.

## 0.2.51 - 2026-05-08

- Added prototype procedural rings for Jupiter and Neptune in `/lab/orbits`.

## 0.2.50 - 2026-05-08

- Made `/lab/orbits` Uranus rings easier to see.

## 0.2.49 - 2026-05-08

- Added pass-1 `/lab/orbits` textures for Jupiter, Saturn, Uranus, Neptune, and Pluto, including simple Saturn/Uranus rings.

## 0.2.48 - 2026-05-08

- Added pass-1 `/lab/orbits` textures for Mars, Phobos, and Deimos.

## 0.2.47 - 2026-05-08

- Added pass-1 `/lab/orbits` textures for Mercury and Venus.

## 0.2.46 - 2026-05-08

- Preserved more visible source-texture detail on the `/lab/orbits` Sun surface.

## 0.2.45 - 2026-05-08

- Improved `/lab/orbits` Sun surface detail so more of the source texture remains visible.

## 0.2.44 - 2026-05-08

- Made the `/lab/orbits` Sun corona visible again as a wider pale-gold halo.

## 0.2.43 - 2026-05-08

- Tuned `/lab/orbits` Sun glow to be less saturated orange.

## 0.2.42 - 2026-05-08

- Improved `/lab/orbits` Sun rendering with stronger surface contrast and a better corona/glow treatment.

## 0.2.41 - 2026-05-08

- Added pass-1 `/lab/orbits` Sun texture rendering with a subtle glow.

## 0.2.40 - 2026-05-08

- Improved `/lab/orbits` Earth/Moon lighting so textured bodies have a clearer dark side.

## 0.2.39 - 2026-05-07

- Added pass-1 `/lab/orbits` textures for Earth and Moon, including Earth clouds and dark-side city lights.

## 0.2.38 - 2026-05-07

- Made `/lab/orbits` raw edit fields easier to type into and nudge with keyboard arrows.

## 0.2.37 - 2026-05-07

- Improved `/lab/orbits` trail performance without changing trail quality by reusing stable trail geometry buffers.

## 0.2.36 - 2026-05-07

- Improved `/lab/orbits` performance without lowering visual quality by reducing panel/readout re-render work during playback.

## 0.2.35 - 2026-05-07

- Restored `/lab/orbits` render quality by removing the adaptive render-scale downgrade added in `0.2.34`.

## 0.2.34 - 2026-05-07

- Reduced `/lab/orbits` render load on high-DPR devices with a conservative render-scale cap/adaptive downgrade, and added the current render scale to the compact performance readout.

## 0.2.33 - 2026-05-07

- Added a compact `/lab/orbits` performance readout with FPS, body/gravity-pair count, physics substeps, clamp status, and grouping timing for low-end-device tuning.

## 0.2.32 - 2026-05-07

- Removed the baseline asteroid set and non-Pluto dwarf planets from `/lab/orbits` to improve performance on lower-end devices while keeping Pluto and Charon.

## 0.2.31 - 2026-05-07

- Removed the pending Aurora label from the chat transcript while the status rail is thinking.

## 0.2.30 - 2026-05-07

- Removed duplicate `...` thinking indicators from Aurora chat while the status rail is active.

## 0.2.29 - 2026-05-07

- Made the Aurora typing rail stop shortly after keyboard input stops, even when draft text remains.

## 0.2.28 - 2026-05-07

- Reworked the Aurora chat status band into a thinner pulse-rail design across idle, typing, thinking, and error states.

## 0.2.27 - 2026-05-07

- Fixed the Aurora chat status band to visibly fill the full desktop typing width.

## 0.2.26 - 2026-05-07

- Extended the Aurora chat status band so it spans the full typing bar on desktop.

## 0.2.25 - 2026-05-07

- Moved the Aurora visual into a subtle two-line status band below the chat typing bar.

## 0.2.24 - 2026-05-07

- Added a subtle animated Aurora band while chat replies are loading.

## 0.2.23 - 2026-05-07

- Smoothed terminal cat reaction timing so shocked, coda, meow, and success faces linger instead of snapping away.

## 0.2.22 - 2026-05-07

- Smoothed terminal `working...` feedback so delayed command output does not replace it too abruptly.

## 0.2.21 - 2026-05-07

- Added a shocked terminal cat reaction for two hidden insult easter eggs.

## 0.2.20 - 2026-05-07

- Reworked the hidden `coda` terminal command into rotating tiny signal-transmission text.

## 0.2.19 - 2026-05-07

- Tuned terminal command feedback: hidden easter eggs respond faster, `meow` replies immediately, normal delayed commands show working dots, and `coda` gets a cat reaction.

## 0.2.18 - 2026-05-07

- Added a first-use chat hint for guests and signed-in users, while keeping it available from the `hint` control afterward.

## 0.2.17 - 2026-05-07

- Hardened small browser API and storage edge cases in terminal history, Wall info state, and the particles canvas.

## 0.2.16 - 2026-05-07

- Hardened small frontend lifecycle and local-storage edge cases across the footer, terminal, and Wall.

## 0.2.15 - 2026-05-07

- Made the `/info` Discord copy feedback stay stable across rapid repeat clicks.

## 0.2.14 - 2026-05-07

- Made the `meow` terminal reply appear sooner after its cat animation starts.

## 0.2.13 - 2026-05-07

- Added special terminal cat animations for `clear` and `meow`.

## 0.2.12 - 2026-05-07

- Added subtle blinking/looping eye animation to the homepage terminal cat states.

## 0.2.11 - 2026-05-07

- Stabilized terminal autocomplete height so filtering suggestions does not jump the scroll position.

## 0.2.10 - 2026-05-07

- Made terminal autocomplete keep the full suggestion list in view below the prompt while typing.

## 0.2.9 - 2026-05-07

- Moved the homepage construction note to the footer and simplified terminal autocomplete panel scrolling.

## 0.2.8 - 2026-05-07

- Rebalanced the `/info` contact and recent changes columns so the changelog has more room.

## 0.2.7 - 2026-05-07

- Made terminal navigation messages appear immediately and animate their trailing dots during the page-load delay.

## 0.2.6 - 2026-05-07

- Tuned terminal cat delays so normal commands return quickly, easter eggs pause briefly, and page navigation shows the loading state longer.

## 0.2.5 - 2026-05-07

- Added terminal cat states with short command delays so responses can show working, success, and error moods.

## 0.2.4 - 2026-05-07

- Simplified homepage terminal help copy for `login` and `register`.

## 0.2.3 - 2026-05-07

- Added the homepage terminal cat pet beside the prompt.

## 0.2.2 - 2026-05-07

- Hid `coda` and `moon` from terminal help/autocomplete while keeping them runnable as easter eggs.

## 0.2.1 - 2026-05-07

- Added `coda` and `moon` homepage terminal commands.

## 0.2.0 - 2026-05-07

- Marked the completed visual overhaul checkpoint for `/info`, `/lab`, and `/projects`.

## 0.1.251 - 2026-05-06

- Added breathing room between the `/info` Discord username and copy button.

## 0.1.250 - 2026-05-06

- Adjusted the `/info` Discord copy row so the username sits with the copy button.

## 0.1.249 - 2026-05-06

- Adjusted the `/info` Discord username copy row so the username sits with its label instead of centered.

## 0.1.248 - 2026-05-06

- Added five recent public changelog items to `/info` beside the contact card.

## 0.1.247 - 2026-05-06

- Simplified the `/info` GitHub preview card and compacted the Discord copy contact.

## 0.1.246 - 2026-05-06

- Updated the public README and replaced the `/info` GitHub link with a richer site repository preview card.

## 0.1.245 - 2026-05-06

- Updated the `/lab` and `/projects` list pages with compact rows that show their latest public update metadata.

## 0.1.244 - 2026-05-06

- Replaced the `/info` header raster with the approved SVG trace of the selected artwork.

## 0.1.243 - 2026-05-06

- Updated Coda and Vale's `/info` credit descriptions.

## 0.1.242 - 2026-05-06

- Updated `/info` credits for Coda and Vale as OpenClaw AI agents.

## 0.1.241 - 2026-05-06

- Updated Coda's `/info` credit to mention the OpenClaw AI assistant role.

## 0.1.240 - 2026-05-06

- Added Coda to the `/info` credits.

## 0.1.239 - 2026-05-06

- Added the selected dark contour artwork between the `/info` contact links and credits, using a clean single-design crop.

## 0.1.236 - 2026-05-06

- Replaced the browser-tab favicon with a cleaner transparent `A` mark derived from the approved full-scale logo direction.

## 0.1.235 - 2026-05-06

- Replaced the browser-tab favicon with a transparent pixel-style `A` mark so it reads better at 16px without a background tile.

## 0.1.234 - 2026-05-06

- Made the browser-tab favicon visibly readable at tab size.

## 0.1.233 - 2026-05-06

- Made the homepage tab-title gap animation easier to see in browser tabs.

## 0.1.232 - 2026-05-06

- Added the approved actora.art brand mark across favicons, app icons, link previews, and the homepage tab-title gap animation.

## 0.1.231 - 2026-05-05

- Added a soft cat-meow sound to the terminal `meow` easter egg.

## 0.1.230 - 2026-05-05

- Removed the terminal `cat readme` pseudo-file so `cat` suggestions only show real page targets.

## 0.1.229 - 2026-05-05

- Fixed terminal autocomplete typing lag while suggestions are open.

## 0.1.228 - 2026-05-05

- Made the terminal autocomplete panel size to its suggestions instead of stretching across the terminal.

## 0.1.227 - 2026-05-05

- Changed terminal completions to open automatically while typing, with arrow-key selection and Tab accepting the active completion while Enter still submits the typed command.

## 0.1.226 - 2026-05-05

- Changed terminal Tab completions into a small scrollable panel under the prompt.

## 0.1.225 - 2026-05-05

- Replaced the homepage terminal startup line with cleaner command-hint copy.

## 0.1.224 - 2026-05-05

- Polished the homepage terminal with clearer startup/help copy, command and page typo suggestions, and shell-like Tab completion.

## 0.1.223 - 2026-05-04

- Removed the stale `/lab/orbits` Home camera button now that Focus and Track cover the useful navigation controls.

## 0.1.222 - 2026-05-04

- Moved the `/lab/orbits` exit control to the left side of the main controls panel header so it is no longer grouped beside the collapse button.

## 0.1.221 - 2026-05-04

- Redesigned `/lab/orbits` bodies panel into cleaner single-line tree rows with compact expand and visibility controls, moved system hide/show into the selected-body inspector, and made panel/section collapse controls visually consistent.

## 0.1.220 - 2026-05-04

- Improved `/lab/orbits` body-panel readability with clearer button styling and secondary hide controls, and made orbit trails follow the current displayed/dominant parent for edited systems such as Pallas around Earth.

## 0.1.219 - 2026-05-04

- Fixed `/lab/orbits` lag from the new bodies tree by caching current-system hierarchy work and avoiding repeated dominance calculations during rendering/trails.

## 0.1.218 - 2026-05-04

- Cleaned up `/lab/orbits` body controls: factual asteroid labels, a collapsible current-system bodies tree, separate body/system visibility hiding that keeps gravity active, better same-system Track zoom, a collapsible main controls panel, and no spatial dots for now.

## 0.1.217 - 2026-05-04

- Changed `/lab/orbits` visible body-type labels from bare `small` to `small body`.

## 0.1.216 - 2026-05-04

- Added the first `/lab/orbits` create-body checkpoint: players can spawn a small body, moon, or planet around a chosen reference with gravity-aware validation, generated names, readable distance notes, and live N-body insertion.

## 0.1.215 - 2026-05-04

- Renamed the `/lab/orbits` selected-body `advanced edit` button back to plain `edit` while keeping the paused, stable editing behavior.

## 0.1.214 - 2026-05-04

- Fixed `/lab/orbits` advanced edit fields so opening advanced edit pauses time and mass/position/velocity values stay editable while typing instead of snapping back to the live readout.

## 0.1.213 - 2026-05-04

- Made `/lab/orbits` set-orbit distances easier to understand by showing the AU value as km/million-km text, explaining that 1 AU is the Earth-Sun distance, and showing the local trusted distance limit when available.

## 0.1.212 - 2026-05-04

- Fixed `/lab/orbits` set-orbit behavior so broad planet-centered orbit requests that live gravity would tear away now warn/disable instead of pretending they will hold, while Sun, Moon/Earth, and compact giant-planet moon orbit starts remain available.

## 0.1.211 - 2026-05-04

- Reworded `/lab/orbits` selected-body editing to player-facing `set orbit` and `advanced edit` controls, and tightened the orbit setter so it avoids self-orbit choices and too-small starting distances.

## 0.1.210 - 2026-05-04

- Added a first `/lab/orbits` orbit-intent editor: selected bodies can choose a temporary reference body, distance, direction, and optional child carrying, then apply a circular state-vector edit while gravity remains all-to-all.

## 0.1.209 - 2026-05-04

- Renamed `/lab/orbits` selected-body editing to `raw edit`, clarified that parent/reference labels do not constrain all-to-all gravity, and added optional child carrying for parent position/velocity raw edits.

## 0.1.208 - 2026-05-04

- Moved `/lab/orbits` selected-body edit fields behind an explicit inspector edit toggle so the default body readout stays cleaner.

## 0.1.207 - 2026-05-03

- Fixed `/lab/orbits` selected-body mass units so the Sun uses Solar masses (`Msol`) while planets, moons, dwarf planets, and small bodies use Earth masses (`Mearth`).

## 0.1.206 - 2026-05-03

- Standardized selected-body mass display and editing in `/lab/orbits` to Earth masses (`Mearth`) instead of mixing Earth masses and raw kilograms.

## 0.1.205 - 2026-05-03

- Removed the step/trust rows from `/lab/orbits` so the default panel stays focused on controls, time, and actionable warnings.

## 0.1.204 - 2026-05-03

- Added Eris, Haumea, and Makemake to `/lab/orbits` as sourced Solar System dwarf planets with body-list relationships and Sun-relative trails/focus behavior.

## 0.1.203 - 2026-05-03

- Added Ceres, Pallas, Vesta, and Hygiea to `/lab/orbits` as sourced Solar System bodies with body-list relationships and Sun-relative trails/focus behavior.

## 0.1.202 - 2026-05-03

- Removed the overly technical model row from `/lab/orbits` and rewrote the source note in plainer language.

## 0.1.201 - 2026-05-03

- Added a compact simulation trust readout to `/lab/orbits` showing the seeded/editable model, fixed-step status, and nominal/caution/clamped state without surfacing the full internal diagnostics panel.

## 0.1.200 - 2026-05-03

- Added Neptune moons — Triton, Naiad, Thalassa, Despina, Galatea, Larissa, and Proteus — to `/lab/orbits` as sourced Solar System bodies with nested body-list relationships and Neptune-relative trails/focus behavior.

## 0.1.199 - 2026-05-03

- Changed `/lab/orbits` default time scale to `5,000x` so the scene is moving visibly on first load.

## 0.1.198 - 2026-05-03

- Renamed `/lab/orbits` Follow to Track/Untrack so the action better matches its freecam tracking behavior.

## 0.1.197 - 2026-05-03

- Fixed `/lab/orbits` Follow close zoom for tiny overview-scale bodies so tracked moons can be approached much more closely.

## 0.1.196 - 2026-05-03

- Changed `/lab/orbits` Follow zoom to allow the same close-range body-relative zoom freedom as Focus while staying in freecam tracking mode.

## 0.1.195 - 2026-05-03

- Reworked `/lab/orbits` Follow as freecam tracking: it centers and tracks the selected body from the current camera distance/direction without using Focus/local framing.

## 0.1.194 - 2026-05-03

- Rolled `/lab/orbits` Follow start-position conversion back after it made the transition worse.

## 0.1.192 - 2026-05-03

- Changed `/lab/orbits` Follow to smoothly move into the selected body's tracking position instead of snapping there instantly.

## 0.1.191 - 2026-05-03

- Changed `/lab/orbits` orbit trails to default to `0.3` and use numeric trail-length labels.
- Added a Follow action that locks onto the selected body from the current camera distance/direction instead of zoom-framing it.

## 0.1.190 - 2026-05-03

- Rolled `/lab/orbits` focused-view context trail layer back after it placed full-system trail context into the focused local view instead of preserving correct distant context.

## 0.1.188 - 2026-05-03

- Rolled `/lab/orbits` trail fading back after the previous visibility adjustment did not resolve the distant focused-view trail patchiness.

## 0.1.187 - 2026-05-03

- Adjusted `/lab/orbits` orbit trail fading so distant trails keep more visible continuity while inspecting focused local views.

## 0.1.186 - 2026-05-03

- Rolled `/lab/orbits` trail rendering back to the last less-broken baseline after the wide-line trail experiments made distant focused-view trails look worse.

## 0.1.185 - 2026-05-03

- Fixed `/lab/orbits` distant orbit trails still looking dashed by rendering connected wide trail chunks instead of isolated mini-segments.

## 0.1.184 - 2026-05-03

- Improved `/lab/orbits` orbit trails so focused local views use thicker screen-space trails, reducing broken-looking distant trail artifacts without hiding context.

## 0.1.183 - 2026-05-03

- Changed `/lab/orbits` Focus transitions to preserve the current viewing direction instead of snapping to a different angle while zooming in.

## 0.1.182 - 2026-05-03

- Added Uranus's headline moons — Miranda, Ariel, Umbriel, Titania, and Oberon — to `/lab/orbits` as sourced Solar System bodies with nested body-list relationships and Uranus-relative trails/focus behavior.

## 0.1.181 - 2026-05-03

- Raised `/lab/orbits` high-speed physics frame budget and frame-paced live advance so `10,000,000x` remains an editable Newtonian simulation while avoiding false clamp warnings on normal frames.

## 0.1.180 - 2026-05-03

- Added Saturn's headline moons — Titan, Rhea, Iapetus, Dione, Tethys, Enceladus, and Mimas — to `/lab/orbits` as sourced Solar System bodies with nested body-list relationships and Saturn-relative trails/focus behavior.

## 0.1.179 - 2026-05-02

- Removed the stray divider above the centered `/info` Credits section.

## 0.1.178 - 2026-05-02

- Added a centered Credits section to `/info`, crediting computment as owner/creator of actora.art and X00D-1001 for contributing to Aurora, the site chat bot.

## 0.1.177 - 2026-05-02

- Added Jupiter's Galilean moons — Io, Europa, Ganymede, and Callisto — to `/lab/orbits` as sourced Solar System bodies with nested body-list relationships and Jupiter-relative trails/focus behavior.

## 0.1.176 - 2026-05-02

- Fixed `/lab/orbits` future paths so they refresh after playback and stay aligned while inspecting focused/local systems.
- Hardened `/lab/orbits` controls and accessibility state for sliders, body selection, the bodies panel, pointer-cancel handling, and numeric edit fields.
- Corrected public `/lab/orbits` experiment wording now that detailed diagnostics are internal guardrails rather than default visible UI.

## 0.1.175 - 2026-05-02

- Fixed focused-body orbit trails so the selected body's own trail remains attached to the body while other trails still avoid drawing through it.

## 0.1.174 - 2026-05-02

- Fixed Pluto's stabilized orbit trail so it stays visually anchored to Pluto instead of starting from the Pluto-system barycenter.

## 0.1.173 - 2026-05-02

- Restored full orbit-trail context while focused in `/lab/orbits`, while preventing trails from drawing through the focused body.
- Labeled Pluto as a dwarf planet in the body panel.

## 0.1.172 - 2026-05-02

- Improved `/lab/orbits` free-camera zoom movement so it keeps moving through space instead of bottoming out at a minimum zoom scalar.
- Made focused orbit trails less cluttered by showing only the focused body's local trail when appropriate, and made spatial dots follow the free camera as a navigation aid.

## 0.1.171 - 2026-05-02

- Fixed focused `/lab/orbits` trail rendering so unrelated Solar-System-scale trails no longer cut across local moon/planet views.

## 0.1.170 - 2026-05-02

- Changed `/lab/orbits` time to show the simulated Solar System date/time from the source epoch.
- Smoothed Pluto's orbit trail now that Charon is included, so the trail follows the Pluto-system path around the Sun instead of jittering from Pluto/Charon wobble.

## 0.1.169 - 2026-05-02

- Added Phobos, Deimos, Pluto, and Charon to `/lab/orbits` as sourced Solar System bodies with nested body-list relationships.
- Changed the future-path control to start and reset as `off`, so prediction lines stay hidden until visitors raise the slider.

## 0.1.168 - 2026-05-02

- Added a Home camera action on `/lab/orbits` so visitors can return to the Solar System overview without resetting the simulation.
- Changed orbit trails to a length slider and made long future-path forecasts less laggy while dragging.

## 0.1.167 - 2026-05-02

- Widened `/lab/orbits` focused-camera zoom-out so focus lock no longer stops at the old close inspection ceiling.

## 0.1.166 - 2026-05-02

- Softened `/lab/orbits` orbit trails so the trailing end fades out instead of ending as a visibly clipped arc.

## 0.1.165 - 2026-05-02

- Removed the empty selected-body inspector placeholder on `/lab/orbits`; the inspector now appears only after selecting a body.

## 0.1.164 - 2026-05-02

- Improved `/lab/orbits` free-camera wheel and middle-drag zoom so unfocused flight can move smoothly across close and wide Solar System scales without switching into an invisible orbit target.

## 0.1.163 - 2026-05-02

- Tightened `/lab/orbits` around the Solar System baseline: the public UI now presents Solar System only, displays the ecliptic plane horizontally, and keeps optional spatial dots off by default.
- Made Focus toggle back to free camera mode for the focused selected body, smoothed focused orbit/zoom feel, and allowed much wider focused zoom-out.
- Reduced the live simulation timestep for smoother local-body motion while keeping the Solar System source posture explicit.

## 0.1.162 - 2026-05-02

- Updated `/lab/orbits` Solar System starts to use named NASA/JPL Horizons DE441 vectors for epoch `2026-May-02 00:00 TDB`, followed by the lab's simplified live gravity simulation.
- Improved focused camera zoom so wheel and middle-drag movement stays quick at distance while allowing finer close inspection of bodies.
- Split the bodies list into its own hierarchy panel, nested the Moon under Earth, and removed the selected-body scene halo.

## 0.1.161 - 2026-05-02

- Changed `/lab/orbits` body rendering to use true relative radii in the active view, with focus-locked local scaling so Earth/Moon can be inspected without inflating the whole Solar System overview.

## 0.1.160 - 2026-05-02

- Changed `/lab/orbits` Focus into a persistent body-following camera lock and made focused looking/zooming orbit around the focused body without breaking on drag or empty-space clicks.

## 0.1.159 - 2026-05-02

- Reworked `/lab/orbits` orbit trails into period-aware parent-relative orbit traces with off/short/full/long modes and softer age-darkened paths.

## 0.1.158 - 2026-05-02

- Fixed `/lab/orbits` right-drag vertical look direction so looking up/down follows normal mouse-look expectations.

## 0.1.157 - 2026-05-02

- Tightened `/lab/orbits` camera feel and UI wording: right-drag look now moves the expected way, camera actions frame the selected body itself, selection feedback is lighter, the step button is gone, the body list can collapse, and future-path/readout wording is less cluttered.

## 0.1.156 - 2026-05-02

- Reworked `/lab/orbits` navigation around mouse-first space movement, an integrated body list, explicit camera actions, default-off labels, parent-relative trails, and a less cluttered control panel.

## 0.1.155 - 2026-05-02

- Made `/lab/orbits` bodies less oversized, kept Solar System distances linear, and added empty-space click to clear body selection.

## 0.1.154 - 2026-05-02

- Fixed `/lab/orbits` prediction controls so longer future horizons visibly extend while paused.
- Changed `/lab/orbits` selection feedback to use a visual halo instead of enlarging the selected body, and suppressed right-click browser menus on the simulation surface.

## 0.1.153 - 2026-05-02

- Added `/lab/orbits`, an early universe-sandbox orbital mechanics prototype with live gravity simulation, presets, camera controls, trails, prediction controls, and diagnostics.

## 0.1.152 - 2026-05-01

- Fixed Wall erase bursts so rapid guest erasing keeps the character budget in sync.

## 0.1.151 - 2026-05-01

- Tightened the private prompt-history layout so snapshot actions sit together.

## 0.1.150 - 2026-05-01

- Stopped private admin pages from auto-refreshing while people are reading, opening details, or editing prompts.

## 0.1.149 - 2026-05-01

- Fixed private admin refresh behavior so collaborator-admin prompt and people panels keep rendering when one admin data read fails.

## 0.1.148 - 2026-04-30

- Refined private Aurora prompt tooling while keeping public visitor behavior unchanged.

## 0.1.147 - 2026-04-30

- Refined private admin boundaries while keeping public visitor behavior unchanged.

## 0.1.146 - 2026-04-30

- Refined private Aurora prompt tooling so account-aware chat context can be managed more directly.

## 0.1.145 - 2026-04-30

- Added private admin tooling for tuning Aurora's account-aware chat context without changing public documentation.

## 0.1.144 - 2026-04-30

- Updated Aurora's account-aware chat context so account access details stay private unless they are relevant to the signed-in user's own access.

## 0.1.143 - 2026-04-30

- Removed the public access-level page; account capability context is now handled privately by Aurora instead of documented publicly.

## 0.1.142 - 2026-04-30

- Tightened access-level wording so public docs explain guest, signed-in, and trusted access without exposing private owner/admin role details.

## 0.1.141 - 2026-04-30

- Added a public access-level note so Aurora can answer normal questions about guest, signed-in, and trusted access without treating them as secrets.

## 0.1.140 - 2026-04-30

- Fixed Aurora's signed-in account context so configured owner accounts are labeled correctly.

## 0.1.139 - 2026-04-30

- Made Aurora lean harder into imagination-led creative freedom for harmless play.

## 0.1.138 - 2026-04-30

- Made Aurora more willing to stay playful and in-character for harmless bits, roleplay, performance, and impossible-action prompts.

## 0.1.137 - 2026-04-30

- Aligned public Liminal docs with the current concrete test-chamber direction.
- Added direct Resume actions inside Liminal's Settings and Help panels so returning to mouse-look no longer requires backing out to the main options menu first.

## 0.1.136 - 2026-04-29

- Made Escape close Liminal's main options menu without relying on a focused Resume button.

## 0.1.135 - 2026-04-29

- Made Liminal's Escape menu close again with Escape while mouse-look is still captured.

## 0.1.134 - 2026-04-29

- Stopped Liminal from repeatedly trying and failing to relock mouse-look from the options-menu Escape key.

## 0.1.133 - 2026-04-29

- Made Liminal's options-menu Escape resume try to return directly to mouse-look instead of dropping into an unlocked play state.

## 0.1.132 - 2026-04-29

- Polished Liminal settings tabs and mouse-look failure guidance.

## 0.1.131 - 2026-04-29

- Fixed Liminal mouse-look failure feedback after closing the options menu.

## 0.1.130 - 2026-04-29

- Made `/clear` reset Aurora chat without an extra confirmation prompt.

## 0.1.129 - 2026-04-29

- Added `/clear` in Aurora's chat input.
- Added up/down input recall to Aurora chat and the homepage terminal.

## 0.1.128 - 2026-04-29

- Fixed an empty chat page feeling like it had extra scroll space.

## 0.1.127 - 2026-04-29

- Improved Aurora's ability to keep track of longer same-chat conversations.

## 0.1.126 - 2026-04-29

- Updated trusted-account chat and Wall allowances.
- Limited the smart chat model to trusted signed-in accounts.
- Raised the chat input limit to 4096 characters.

## 0.1.125 - 2026-04-29

- Changed this repository into a sanitized public documentation surface.
- Moved implementation source out of the public repo.
- Simplified public docs so they describe visitor-facing behavior instead of implementation details.

## 0.1.124 - 2026-04-29

- Polished account, chat, and public documentation behavior.

## 0.1.123 - 2026-04-29

- Aurora now acknowledges the site's rainbow/light-show chat effect when visitors mention seeing it.

## 0.1.122 - 2026-04-29

- Restored whole-message rainbow rendering for Aurora replies that naturally include Pride trigger words.
- Kept extra animated letter-split styling on matching trigger words.

## 0.1.121 - 2026-04-29

- Fixed Pride trigger words staying visible while animated in chat replies.

## 0.1.120 - 2026-04-29

- Tuned Aurora's personality so queer/Pride identity stays contextual and easter-egg-like instead of taking over ordinary replies.

## 0.1.119 - 2026-04-29

- Changed the Pride chat effect so explicit trigger words get the goofy animated letter treatment.

## 0.1.118 - 2026-04-29

- Added a small contextual queer/Pride identity layer to Aurora.

## 0.1.117 - 2026-04-29

- Added the first Aurora rainbow/Pride visual treatment in chat replies.

## 0.1.116 - 2026-04-28

- Improved Aurora's ability to answer factual public actora.art questions from public docs.

## 0.1.115 - 2026-04-28

- Added public-doc grounding support for Aurora.

## Earlier releases

Earlier public release notes were compacted as part of the repository sanitization pass. The live site is the source of current visitor-facing behavior.
