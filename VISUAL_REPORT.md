# Visual report: instructions for the AI

**For the person.** Put this file anywhere in a project and say:

> Read VISUAL_REPORT.md and make a visual report of *(a feature, a plan file, the whole program)*.

You get a report you can open with a double click. It shows each action, what was expected, and proof of what really
happened, so you don't have to click through the program yourself. Then send notes by number ("9.3: this should be
sorted by time"), and the next version shows only what changed. Everything below is for the AI.

---

## 1. The goal

The user must be able to judge whether the software does what they want **by reading alone**: no running, clicking,
switching accounts or looking in folders. This is not a test log. It replaces the user's own manual check. Keep the
project's automated tests too.

Reports like this converge: every round has fewer mistakes than the one before. These rules are why. Keep all of them.

1. **Real.** Every picture, output and tree comes from the real program, run by a script. Never write or fix one by hand.
2. **Action, then effect.** Each step is one thing a person does, followed by the state right after it. Pictures and
   commands stand in for what the user would click and type.
3. **Follow it to the other side.** If a customer orders, also show what the admin sees, the email that was sent, the
   file that was written. Saving the user that switch between pages, accounts and folders is the main point.
4. **The expectation comes first.** Write what should happen from the spec, before the run. Then compare everything:
   what didn't happen is an error, and so is a change nobody expected.
5. **Say where to look.** Mark the place on a picture, color what changed in a tree, fold what didn't.
6. **Setup is text.** Database edits, moved clocks and prepared files are one written line each, never a picture or a step.
7. **Look at it yourself first.** Check every picture against its caption before the user sees it.
8. **Fixed numbers.** Test 9 is test 9 in every version, so "9.3" always means the same thing.
9. **Later versions show only what changed**, and say why. Nobody rereads forty tests to find three.
10. **Point out what's debatable.** Behavior that follows the rules but may surprise the user gets a `[!]` with one
    clear question. This is where most of the useful notes come from.

## 2. Choose how to show the state

Read the project first: the spec or plan, how it starts, its tests, its sample data. Then decide what the user would
look at to know that an action worked. That is the state to show after each step.

| The program | Show after each step | Panel |
|---|---|---|
| Web app, or a desktop app with web pages inside | A screenshot from each person's view, with marks | `image` |
| Command-line tool that works on files | The command, its output, and an ASCII tree of each folder involved | `command`, `treePanel` |
| Tool that edits text or config files | The changed lines | `diffPanel` |
| API, backend job, queue, bot | The request and answer, and the rows that changed | `command`, `tablePanel` |
| Game, simulation, native window | A screenshot, plus the few numbers that matter | `image`, `tablePanel` |
| Library | The call and its result, as a short table or tree | `command`, `tablePanel` |

Mix them when it helps: a screenshot with the database rows under it, or a command with an email picture.

- Show **meaning, not raw data**. After a file name put its first line, its version or where it came from
  (`[COMMON 1.1.0]`, `[by hand]`), never a hash. Use names people know, not ids.
- Show only the 1 to 3 places that matter. Fold or leave out what didn't change.

Then choose the layout:

- **`gallery`**: independent features. Every test starts from the same fresh state, and the user goes through it one
  picture at a time with Next and Previous. The default for anything with screens.
- **`timeline`**: the state builds up, and the order matters (install, update, change by hand, undo). One long page, and
  every step continues from the one before. The default for command-line tools and folders.

**When to ask.** For a web app, or a tool that works on files, use the defaults above and start. Otherwise the choice
of what to show decides whether the report is any good, so first send the user **one** short message and wait:

1. what you'll show after each step, with one real step drawn out as an example (an ASCII sketch is enough);
2. the list of tests you plan, one line each;
3. at most three questions, each with your suggested answer.

If nobody can answer, use your suggestions and list them in the final message.

## 3. List the tests

- One test per behavior in the spec. Go through the spec line by line, so that nothing is skipped silently.
- After the normal case, look for what breaks: refused input, cancelling, doing it twice, the wrong order, something
  missing or damaged, someone without permission, a change made outside the program, the last one and the empty one.
- Follow one thing through its whole life: added, changed, removed, added again.
- 2 to 10 steps per test, usually about 5. Split longer ones. (Timelines: 3 to 15 steps per chapter.)
- Group the tests in sections that follow the spec. 40 tests with 200 pictures is still readable.
- The title says the behavior ("An offer below the minimum is refused"), not the function or the button.

## 4. Set up

**A throwaway copy of the program.** Its own database, ports and folders, made for the report and removed afterwards.
Never the copy the user is working with, and never production: tests reset the data. Use sample data and invented
people. No real personal data and no secrets, because they would end up in pictures. If the user has real sign-in,
payment or email services, use local stand-ins, and say so.

**The kit.** Three tested files are at the end of this document. Don't retype them. Extract them with this command
(PowerShell or bash, Node 22 or later), giving the path of this file and the folder where the project keeps its
development tools:

```
node -e 'const fs=require(`fs`),[,md,out]=process.argv;fs.mkdirSync(out,{recursive:true});for(const [,name,,code] of fs.readFileSync(md,`utf8`).matchAll(/<!-- file: (\S+) -->\r?\n(\x60{3})\w*\r?\n([^]*?)\r?\n\2(?=\r?\n|$)/g)){const to=out+`/`+name;if(fs.existsSync(to))console.log(`kept `+to);else{fs.writeFileSync(to,code+`\n`);console.log(`wrote `+to)}}' VISUAL_REPORT.md dev/report
```

| File | What it does |
|---|---|
| `viewer.html` | The report's page: sidebar, Next and Previous, marks, trees, tables, asterisks |
| `report.mjs` | Runs the tests, compares, writes the page, handles versions; trees, diffs, tables, commands |
| `browser.mjs` | Drives an installed Chrome or Edge: clicks, types, takes marked pictures |

The kit has no packages to install. You may adapt it to the project, but keep the page's behavior. If Node isn't
available, or the program can only be driven from another language, write the same JSON from there (section 9) and put it
into `viewer.html`.

**Output.** `reports/` (or where the project keeps such things), in `.gitignore`: it can always be made again. The
scripts are committed. Add a short command such as `npm run report` if the project has a place for one.

## 5. Write the tests

One script per report, like the examples in section 8. Start with **two** tests, run them, look at the page, and only
then write the rest.

**Captions**
- Plain words, present tense, one or two short sentences: who does what, and what to notice.
  "45 beats 40, so Dana is first in line right away."
- Name buttons exactly as they are on the screen, in quotes.
- `before`: the screen with the action marked on it. `after`: what it did, often with the next action on the same
  picture. `result`: the last one, usually seen by the other side.
- **Everything a caption claims must be visible in that picture.** If it's further down the page, take another picture.
- If the user may ask "why?", answer it in the caption.

**Pictures**
- `focus` is where to look, and it is also a check: put the expected text in it (`'.state "45$, approved"'`), and the
  test stops when it isn't there. Mark the smallest area that proves the point, usually one or two per picture.
- Marks are measured from the real element and drawn by the page over the picture. Never draw them into the picture.
- 1280x720, WebP, only the visible part of the page. That's about 35 KB each, so 200 pictures are about 7 MB.
- Every picture must come out the same on every run: fixed language, theme and window size, animations off, cookie
  banner already answered.

**Commands and folders**
- Give the exact changes each step should make (`'+ notes/bread.txt; ~ list.txt'`), and the text and exit code of the output.
- Changes made outside the program are steps too, shown as "By hand".
- Hide absolute paths (`hide`), and use small invented files whose content says what they are.

**Time.** Don't wait for real time to pass. Move the dates in the data, and say so in `setup`.

**When the program is wrong**, let the step stay red and show what really happens. Never change an expectation just to
make it green. Don't fix the program unless the user asked for that: report it.

## 6. Check it before you show it

Don't skip any of these.

1. **Prove that it can fail.** For folders and files, run with `--plant`: every step that compares changes must turn red
   (it writes to `planted/`; delete that afterwards). For pages, put a wrong text in one `focus`, see the test stop, and
   put it back.
2. **Look at every picture** next to its caption. Is the claim visible? Is the mark on the right thing? Does anything
   cover it? For trees, read every step: is each change explained?
3. When a caption and a picture disagree, find out whether the test or the program is wrong. This finds real bugs.
4. **Open the finished page** in a browser through `file://`. Press Next to the end, use a few sidebar links, and check
   that no picture is missing.
5. Compare the tests with the spec again. What isn't covered goes in your message.
6. Remove the throwaway copy, scratch folders and browser profiles.

## 7. Give it to the user, and the next version

The message, short:
- the path of the HTML file, and the result (how many tests, how many not as expected);
- what is broken or surprising, by number;
- the `[!]` steps to judge, each with its question;
- what could not be shown, and what was a stand-in.

The user answers with notes by number. Then:

1. Go through **every** note. Answer the questions. If notes contradict each other or the spec, ask before you code.
   Otherwise choose the sensible reading, and say what you chose.
2. Change the program, then its automated tests, then the report's tests.
3. Make the next version. Never write over a version the user has read.
   - **Gallery:** only new and changed tests: `--version=2 --only=a,b --removed=c`. Write what changed on each one
     (`changes: { 2: '...' }`). The older report gets a red asterisk on those tests by itself.
   - **Timeline:** all of it runs again, because each step needs the ones before it. Tag every step that is new or
     has another result with `isNew: 'Your note 2.4: ...'`. Add new steps at the end of a chapter, so the numbers stay.
     Remove `isNew` and `judge` tags that were settled.
4. Check it again as in section 6, and list each note with what was done about it and the step that shows it.

If you can save memories or project instructions, save where the report's script is and the rules of this section.

## 8. Examples

A web app, as a gallery. Two people, one action followed to the other side:

```js
import path from 'node:path';
import { launch, openPage } from './browser.mjs';
import { runReport, tablePanel } from './report.mjs';

const ORIGIN = 'http://localhost:4100'; // the throwaway copy of the app, never one somebody uses
const reset = (orders) => fetch(`${ORIGIN}/reset`, { method: 'POST', body: JSON.stringify(orders) });
const orders = async () => (await fetch(`${ORIGIN}/orders.json`)).json();

let browser;
await runReport({
  name: 'shop',
  out: path.resolve(import.meta.dirname, 'reports'),
  title: 'Shop: orders',
  about: 'Yellow: where to look. The arrow and the text cursor: what was pressed and typed. The arrow keys work too.',
  roles: { customer: '#1c6b4a', admin: '#5b3fa6' },
  sections: [{ id: 'orders', title: 'Orders' }],
  prepare: async () => { browser = await launch(); },
  finish: () => browser.close(),
  async open(test, add) {
    await reset([]);
    const pages = [];
    const as = async (who, role, storage) => {
      pages.push(await openPage(browser, { who, role, add, origin: ORIGIN, storage, topBar: 60 }));
      return pages.at(-1);
    };
    return { pages, customer: () => as('Customer: Dana', 'customer', { token: 'dana' }), admin: () => as('Admin', 'admin', { token: 'admin' }) };
  },
  failed: (t, err) => t?.pages.at(-1)?.failed(err),
  close: async (t) => { for (const page of t?.pages ?? []) await page.close(); },
  tests: [
    {
      id: 'approve-order',
      section: 'orders',
      title: 'An order waits for the admin',
      checks: 'An order starts as “waiting”. The customer sees the admin’s answer on the item’s page.',
      changes: { 2: 'The admin sees the price too.' },
      setup: ['Dana has one older order, of 30$.'],
      async run(t) {
        await reset([{ id: 1, item: 'Blue lamp', price: 30, state: 'waiting' }]);
        const before = await orders();
        const dana = await t.customer();
        await dana.open('/item/12');
        await dana.before('Dana types 45 and presses “Order”.', { focus: 'form', type: { 'label=Your price': 45 }, click: 'button "Order"' });
        await dana.after('Her order is waiting.', { focus: '.state "45$, waiting"' });
        const admin = await t.admin();
        await admin.open('/admin/orders?tab=open');
        await admin.after('The admin sees it last in the list, and presses “Approve”.', { focus: '.orders li "45$, waiting"', click: '.orders li "45$" >> button', judge: 'The newest order is last. Should it be first?' });
        await dana.open('/item/12');
        await dana.result('Dana sees that it was approved. The older order still waits.', { focus: '.state "45$, approved"', panels: [tablePanel('orders (database)', 'id', before, await orders())] });
      },
    },
  ],
});
```

A command-line tool, as a timeline. The `step` helper compares the folder with what was expected:

```js
import fs from 'node:fs';
import path from 'node:path';
import { byHand, changesOf, command, diffPanel, expectChanges, filesOnly, runReport, snapFolder, treePanel } from './report.mjs';

const TARGET = path.resolve(import.meta.dirname, 'scratch/target'); // made by this script, git-ignored
const TOOL = path.resolve(import.meta.dirname, 'app/tool.mjs');
fs.rmSync(TARGET, { recursive: true, force: true });
fs.mkdirSync(TARGET, { recursive: true });

let last = snapFolder(TARGET);
const describe = (name, bytes) => (name.endsWith('.bin') ? `${bytes.length} B` : `"${bytes.toString().split('\n')[0]}"`);

// One step: what is expected, what is run, and exactly which files may change.
function step(add, title, say, { run = [], hand, target = '', ...expected }, more = {}) {
  const panels = [];
  const fails = [];
  if (hand) { hand.do(); panels.push(byHand(hand.what)); }
  if (run.length) {
    const r = command(process.execPath, [TOOL, ...run], { shown: `notes ${run.join(' ')}`, cwd: TARGET, hide: { [TARGET]: 'target' }, ...expected });
    panels.push(r.panel);
    fails.push(...r.fails);
  }
  const now = snapFolder(TARGET);
  const changes = filesOnly(changesOf(last, now), last, now);
  fails.push(...expectChanges('target', changes, target));
  panels.push(treePanel('target', last, now, { describe, open: true }));
  if (changes['list.txt'] === '~') panels.push(diffPanel('target/list.txt, inside', String(last['list.txt']), String(now['list.txt'])));
  add({ title, say, fails, panels, ...more });
  last = now;
}

await runReport({
  name: 'notes', layout: 'timeline', out: path.resolve(import.meta.dirname, 'reports'),
  title: 'notes: one long run', about: 'Every step continues from the one before.',
  sections: [{ id: 'all', title: 'The life of a note' }],
  tests: [
    { id: 'add', section: 'all', title: 'Adding', async run({ add }) {
      step(add, 'Add a note', 'The note and the list are created.', { run: ['add', 'milk'], says: 'added milk', target: '+ notes/milk.txt; + list.txt' });
      step(add, 'Add it again', 'Refused, and nothing changes.', { run: ['add', 'milk'], code: 1, says: 'already' }, { judge: 'It is refused even if the text is different.' });
      step(add, 'Add another', 'Only the list changes, and the new note is there.', { run: ['add', 'bread'], target: '+ notes/bread.txt; ~ list.txt' }, { isNew: 'Your note 1.2: the list is sorted.' });
    } },
    { id: 'delete', section: 'all', title: 'Deleting', async run({ add }) {
      step(add, 'Edit one by hand', 'Only that file changes.', { hand: { what: 'Overwrite notes/milk.txt', do: () => fs.writeFileSync(path.join(TARGET, 'notes/milk.txt'), 'oat milk\n') }, target: '~ notes/milk.txt' });
      step(add, 'Delete a note', 'The note is gone from the folder and the list.', { run: ['delete', 'milk'], target: '- notes/milk.txt; ~ list.txt' });
    } },
  ],
});
```

What `browser.mjs` can do on a page: `open`, `click`, `type`, `waitFor(place, { gone })`, `evaluate(js)`, `pickFiles`, and
the pictures `before`, `after` and `result(caption, { focus, type, click, rightClick, judge, isNew, panels })`. Actions
outside those three are done without a picture. Use them to get to the interesting place.

For a program that isn't a web page, take the pictures any way that works, and add them yourself:
`add({ who, where, phase, say, panels: [{ type: 'image', format: 'png', data: bytes, width, height, focus: [{ x, y, w, h }], cursors: [{ kind: 'click', x, y }] }] })`.

## 9. The data

`<name>.json` holds the same data as the page. It's what to write when another language runs the tests: put it in
`viewer.html` instead of `/*REPORT*/ null`, with every `<` written as `\u003c`.

```
report  title, about, layout, version, madeAt, images (folder), roles { role: color }, sections [{ id, title }], tests, removed [{ id, number, title }]
test    id, number, section, title, checks, setup [text], steps, fail, was (earlier version that had it), changes (text), changedIn (later version)
step    title, who, role, where (URL, screen or folder), phase, say, judge, isNew, fails [text], panels
panel   { type: 'image', file, width, height, focus [{ x, y, w, h }], cursors [{ kind, x, y }] }
        { type: 'command', kind, cmd, out, code }
        { type: 'lines', title, summary, open, lines [{ mark: '+' | '-' | '~', pre, text, note }] }
        { type: 'table', title, summary, open, columns, rows [{ mark, cells [text, or [old, new]] }] }
```

---

## The kit

Extract these with the command in section 4.

<!-- file: viewer.html -->
```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Visual report</title>
<!-- report.mjs puts the report's data in the script below, so the page opens with a double click (file://). -->
<style>
  :root { color-scheme: light; --bg: #f5f4f1; --card: #fff; --text: #22252b; --muted: #5d6470; --line: #d8d9dd; --accent: #1f5fae; --red: #b71c1c; --green: #1b6b33; --add: #d9f5df; --del: #ffdcdc; --mod: #fff3bf; }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--bg); color: var(--text); font: 15px/1.5 system-ui, 'Segoe UI', sans-serif; display: grid; grid-template-columns: 20rem minmax(0, 1fr); height: 100vh; }
  aside { overflow-y: auto; border-right: 1px solid var(--line); background: var(--card); padding: 1rem .75rem; font-size: .9rem; }
  aside h1 { font-size: 1.1rem; margin: 0 .5rem .25rem; }
  aside > p { margin: 0 .5rem .6rem; color: var(--muted); }
  aside h2 { font-size: .85rem; margin: 1rem .5rem .25rem; color: var(--muted); }
  aside ul { list-style: none; margin: 0; padding: 0; }
  aside a { display: flex; gap: .5rem; padding: .25rem .5rem; border-radius: 6px; color: inherit; text-decoration: none; line-height: 1.35; }
  aside a > span:first-child { min-width: 1.6rem; color: var(--muted); font-variant-numeric: tabular-nums; }
  aside a:hover { background: var(--bg); }
  aside a[aria-current] { background: var(--accent); color: #fff; }
  aside a[aria-current] :is(span, .star) { color: inherit; }
  aside a.bad { box-shadow: inset 4px 0 var(--red); }
  aside details { margin: .4rem .5rem; } summary { cursor: pointer; }
  .star { color: var(--red); font-weight: 800; }
  .tag { color: #fff; background: #1557c0; padding: 0 .3rem; border-radius: 3px; font: 700 12px/1.4 Consolas, monospace; white-space: nowrap; }
  .tag.new { background: #1b7f3b; }
  main { overflow-y: auto; padding: 1rem 1.5rem 2rem; }
  main > * { max-width: 1500px; margin-inline: auto; }
  main h2 { margin-block: 0 .15rem; font-size: 1.35rem; line-height: 1.3; }
  .timeline main h2 { margin-top: 2rem; }
  h3 { margin: 0; font-size: 1.05rem; }
  main p { margin-block: 0 .5rem; }
  .setup { font-size: .9rem; color: var(--muted); margin-block: 0 .5rem; }
  .setup ul { margin: .15rem 0 0; padding-left: 1.2rem; }
  .note { border-left: 4px solid; padding: .4rem .7rem; margin-block: .4rem; background: #eef4ff; border-color: #1557c0; }
  .note.new { background: #eefaf1; border-color: #1b7f3b; }
  .note.changes { background: none; border-color: var(--red); }
  ul.fails { padding-left: 1.6rem; }
  .note.fails { background: #fff0f0; border-color: var(--red); color: var(--red); }
  .bar { display: flex; align-items: center; gap: .6rem; margin-block: .5rem; flex-wrap: wrap; }
  button { font: inherit; font-weight: 600; padding: .45rem 1rem; border-radius: 8px; border: 0; background: var(--accent); color: #fff; cursor: pointer; }
  button:disabled { opacity: .4; cursor: default; }
  :focus-visible { outline: 3px solid #e08a00; outline-offset: 2px; }
  .count { font-variant-numeric: tabular-nums; min-width: 6.5rem; text-align: center; }
  .bar label { margin-left: auto; font-size: .9rem; }
  .step { border: 1px solid var(--line); border-radius: 10px; background: var(--card); overflow: hidden; }
  .step.bad { border: 2px solid var(--red); }
  .timeline .step { margin-bottom: 1.1rem; scroll-margin-top: .75rem; }
  /* A picture is as big as fits on the screen under the text above it. */
  .gallery .step.has-image { width: min(100%, max(30rem, calc((100vh - 21rem) * var(--ratio)))); }
  .head { display: flex; align-items: center; gap: .6rem; padding: .4rem .75rem; border-bottom: 1px solid var(--line); flex-wrap: wrap; }
  .verdict { margin-left: auto; font-size: .82rem; font-weight: 600; color: var(--green); }
  .bad .verdict { color: var(--red); }
  .who { color: #fff; border-radius: 99px; padding: .05rem .65rem; font-size: .82rem; font-weight: 600; background: #4a5568; }
  .head code { font: 14px/1.5 ui-monospace, Consolas, monospace; color: var(--muted); overflow-wrap: anywhere; min-width: 0; }
  .head code small { font-size: .85em; }
  .head code b { color: var(--text); }
  .say { padding: .6rem .9rem; margin: 0; font-size: 1.05rem; }
  .gallery .say { min-height: 4.4rem; border-top: 1px solid var(--line); }
  .phase { font-weight: 700; color: var(--accent); }
  .notes { padding: 0 .9rem; }
  .shot { position: relative; overflow: hidden; background: #fff; }
  .timeline .shot { max-width: 1000px; }
  .shot img { width: 100%; height: 100%; display: block; }
  /* Half see-through yellow; multiplied, so dark text under it stays dark. */
  .focus { position: absolute; background: rgb(255 226 0 / .5); mix-blend-mode: multiply; outline: 2px solid #c79a00; border-radius: 4px; }
  .cursor { position: absolute; width: 0; height: 0; }
  .cursor svg { position: absolute; overflow: visible; filter: drop-shadow(0 1px 2px rgb(0 0 0 / .6)); }
  .cursor b { position: absolute; left: 17px; top: 17px; background: #b00020; color: #fff; font-size: 12px; line-height: 1; padding: 4px 7px; border-radius: 99px; white-space: nowrap; }
  .plain :is(.focus, .cursor) { display: none; }
  .panels { display: flex; flex-wrap: wrap; gap: .75rem; padding: .25rem .9rem .9rem; align-items: flex-start; }
  .panels > * { min-width: 0; }
  .command { flex: 1 1 100%; }
  pre, .command code { font: 13px/1.4 Consolas, 'DejaVu Sans Mono', monospace; }
  pre { margin: 0; overflow-x: auto; }
  .command span { display: inline-block; min-width: 5rem; font-size: .8rem; color: var(--muted); }
  .command code { font-weight: 700; white-space: pre-wrap; overflow-wrap: anywhere; }
  .command pre { margin-top: .25rem; padding: .4rem .7rem; background: #263040; color: #e9edf3; border-radius: 6px; }
  .command pre i { color: #ffd38a; font-style: normal; }
  .box { border: 1px solid var(--line); border-radius: 6px; padding: .5rem .75rem; flex: 1 1 27rem; }
  .box:not([open]) { flex: 0 1 auto; }
  .box summary { font-size: .85rem; color: var(--muted); } .box summary b { color: var(--text); }
  .box pre, .box .scroll { margin-top: .4rem; }
  .scroll { overflow-x: auto; }
  pre i { color: var(--muted); font-style: normal; }
  .add { background: var(--add); } .del { background: var(--del); } .mod { background: var(--mod); }
  table { border-collapse: collapse; font-size: .88rem; } th, td { border: 1px solid var(--line); padding: .2rem .5rem; text-align: left; vertical-align: top; }
  td s { color: var(--muted); }
  @media (max-width: 800px) { body { display: block; height: auto; } aside { max-height: 40vh; border-bottom: 1px solid var(--line); } main { padding: .75rem; } .gallery .step.has-image { width: 100%; } }
</style>
</head>
<body>
<aside>
  <h1 id="title"></h1>
  <p id="about"></p>
  <nav aria-label="Tests" id="toc"></nav>
</aside>
<main id="main"></main>
<script>
const REPORT = /*REPORT*/ null;

const $ = (id) => document.getElementById(id);
function h(tag, props = {}, ...children) {
  const el = Object.assign(document.createElement(tag), props);
  el.append(...children.flat().filter((c) => c !== null && c !== undefined && c !== ''));
  return el;
}

const timeline = REPORT.layout === 'timeline';
const { tests } = REPORT;
const steps = tests.flatMap((test) => test.steps.map((step, s) => ({ test, step, s, number: `${test.number}.${s + 1}` })));
const badStep = (step) => step.fails?.length > 0;
const badTest = (test) => Boolean(test.fail) || test.steps.some(badStep);
document.body.className = timeline ? 'timeline' : 'gallery';
document.title = REPORT.title;

// ---- The sidebar ----

// Red and bold: changed in a later version (an old report); new, or changed since an earlier version (a later report).
function mark(test) {
  if (test.changedIn) return ` * changed in v${test.changedIn}`;
  if (REPORT.version === 1 || (timeline && !test.changes && test.was)) return '';
  return test.was ? ' * changed' : ' * NEW';
}
const star = (test) => (mark(test) ? h('b', { className: 'star' }, mark(test)) : '');
const tags = (step) => [step.judge ? h('b', { className: 'tag' }, '[!]') : '', step.isNew ? h('b', { className: 'tag new' }, '[+]') : ''];
const address = (test, s) => `#${test.id}/${s + 1}`;

$('title').textContent = REPORT.title;
const bad = tests.filter(badTest).length;
$('about').append(
  `Version ${REPORT.version} · ${new Date(REPORT.madeAt).toLocaleString()} · ${tests.length} tests, ${steps.length} steps. `,
  bad ? h('b', { className: 'star' }, `${bad} NOT as expected. `) : 'All as expected. ',
  REPORT.about ?? '',
);
if (REPORT.version > 1 && !timeline) $('about').append(h('br'), 'Only what is new or changed since the earlier versions is here. Tests keep their numbers.');
for (const [kind, tag, title] of [['judge', '[!]', 'for you to judge'], ['isNew', '[+]', 'new or different']]) {
  const own = steps.filter(({ step }) => step[kind]);
  if (own.length) $('toc').append(h('details', { open: kind === 'judge' }, h('summary', {}, h('b', { className: `tag ${kind === 'isNew' ? 'new' : ''}` }, tag), ` ${own.length} ${title}`), h('ul', {}, own.map((x) => h('li', {}, h('a', { href: address(x.test, x.s) }, h('span', {}, x.number), h('span', {}, x.step.title || x.test.title)))))));
}
for (const section of REPORT.sections) {
  const own = tests.filter((test) => test.section === section.id);
  if (!own.length) continue;
  $('toc').append(h('h2', {}, section.title), h('ul', {}, own.flatMap((test) => [
    h('li', {}, h('a', { href: address(test, 0), className: `test ${badTest(test) ? 'bad' : ''}` }, h('span', {}, `${test.number}`), h('span', {}, `${test.title} (${test.steps.length})`, star(test), ' ', timeline ? '' : [...new Set(test.steps.flatMap((s) => [s.judge && 'judge', s.isNew && 'new']))].filter(Boolean).map((k) => h('b', { className: `tag ${k}` }, k === 'new' ? '[+]' : '[!]'))))),
    ...(timeline ? test.steps.map((step, s) => h('li', {}, h('a', { href: address(test, s), className: badStep(step) ? 'bad' : '' }, h('span', {}, `${test.number}.${s + 1}`), h('span', {}, ...tags(step), ' ', step.title || step.say)))) : []),
  ])));
}
if (REPORT.removed.length) $('toc').append(h('h2', {}, 'Removed in this version'), h('ul', {}, REPORT.removed.map((x) => h('li', {}, h('a', {}, h('span', {}, `${x.number}`), h('s', {}, x.title))))));

// ---- One step ----

// The start of an address is always the same: dim. The end is what tells pages apart: bold.
function where(text) {
  let start = '', end = text;
  if (/^https?:/.test(text)) {
    const { origin, pathname, search, hash } = new URL(text);
    const parts = pathname.split('/');
    end = parts.pop() + search + hash;
    // An id says little without the word before it.
    if (parts.length > 1 && /^([0-9a-f-]{16,}|\d+)/.test(end)) end = `${parts.pop()}/${end}`;
    start = `${origin}${parts.join('/')}/`;
  }
  return h('code', {}, h('small', {}, start), h('b', {}, end));
}

const ARROW = '<svg width="26" height="26" viewBox="0 0 24 24"><path d="M0 0v18.5l4.9-4.3 3 6.9 3.7-1.6-3-6.8h6.5z" fill="#111" stroke="#fff" stroke-width="1.6"/></svg>';
const CARET = '<svg width="14" height="28" viewBox="0 0 14 28" style="left:-7px;top:-14px"><path d="M2 2h4l1 1 1-1h4M7 3v22M2 26h4l1-1 1 1h4" fill="none" stroke="#fff" stroke-width="5"/><path d="M2 2h4l1 1 1-1h4M7 3v22M2 26h4l1-1 1 1h4" fill="none" stroke="#111" stroke-width="2"/></svg>';
let plain = false;
const CLASS = { '+': 'add', '-': 'del', '~': 'mod' };
const box = (p, content) => h('details', { className: 'box', open: p.open !== false }, h('summary', {}, h('b', {}, p.title), p.summary ? ` · ${p.summary}` : ''), content);

const PANELS = {
  image(p, step) {
    const percent = (n, of) => `${(n / of) * 100}%`;
    const el = h('div', { className: `shot${plain ? ' plain' : ''}` }, h('img', { src: `${REPORT.images}/${p.file}`, alt: step.say, loading: timeline ? 'lazy' : 'eager' }));
    el.style.aspectRatio = `${p.width} / ${p.height}`;
    for (const f of p.focus ?? []) {
      const mark = h('div', { className: 'focus' });
      Object.assign(mark.style, { left: percent(f.x, p.width), top: percent(f.y, p.height), width: percent(f.w, p.width), height: percent(f.h, p.height) });
      el.append(mark);
    }
    (p.cursors ?? []).forEach(({ kind, x, y }, i, all) => {
      const mark = h('div', { className: 'cursor', innerHTML: kind === 'type' ? CARET : ARROW });
      Object.assign(mark.style, { left: percent(x, p.width), top: percent(y, p.height) });
      mark.append(h('b', {}, `${all.length > 1 ? `${i + 1}. ` : ''}${kind}`));
      el.append(mark);
    });
    return el;
  },
  command: (p) => h('div', { className: 'command' }, h('span', {}, p.kind ?? 'Command'), h('code', {}, p.cmd), p.out || p.code !== undefined ? h('pre', {}, p.out || '(no output)', p.code ? h('i', {}, `\nexit code ${p.code}`) : '') : ''),
  // A folder tree, a diff, a log, JSON: lines, each maybe marked + - ~.
  lines: (p) => box(p, h('pre', {}, p.lines.flatMap((l, i) => [i ? '\n' : '', h('span', { className: CLASS[l.mark] ?? '' }, p.marks === false ? '' : `${l.mark || ' '} `, l.pre ?? '', l.mark === '-' && l.pre ? h('s', {}, l.text) : l.text, l.note ? h('i', {}, `  ${l.note}`) : '')]))),
  // Rows of anything: a database table, a queue, a cart. A cell is text, or [old, new].
  table(p) {
    const cell = (c) => (Array.isArray(c) ? h('td', {}, h('s', {}, c[0]), ' → ', h('b', {}, c[1])) : h('td', {}, c));
    const row = (r) => h('tr', { className: CLASS[r.mark] ?? '' }, h('td', {}, r.mark), r.cells.map(cell));
    return box(p, h('div', { className: 'scroll' }, h('table', {}, h('tr', {}, h('th'), p.columns.map((c) => h('th', {}, c))), p.rows.map(row))));
  },
};

function drawStep({ test, step, s, number }) {
  const image = step.panels.filter((p) => p.type === 'image');
  const rest = step.panels.filter((p) => p.type !== 'image');
  const pictures = image.map((p) => PANELS.image(p, step));
  const say = h('p', { className: 'say' }, step.phase ? h('span', { className: 'phase' }, `${step.phase}: `) : '', step.say);
  const who = step.who ? h('span', { className: 'who' }, step.who) : '';
  if (who && REPORT.roles?.[step.role]) who.style.background = REPORT.roles[step.role];
  const el = h('section', { id: timeline ? `${test.id}/${s + 1}` : '', className: `step ${badStep(step) ? 'bad' : ''} ${image.length ? 'has-image' : ''}` },
    h('div', { className: 'head' }, timeline ? h('h3', {}, `${number} `, ...tags(step), ` ${step.title ?? ''}`) : '', who, step.where ? where(step.where) : '', h('span', { className: 'verdict' }, badStep(step) ? 'NOT as expected' : 'as expected')),
    timeline ? say : pictures,
    timeline ? pictures : say,
    h('div', { className: 'notes' },
      step.judge ? h('p', { className: 'note' }, h('b', { className: 'tag' }, '[!]'), h('b', {}, ' Please judge: '), step.judge) : '',
      step.isNew ? h('p', { className: 'note new' }, h('b', { className: 'tag new' }, '[+]'), h('b', {}, ' New or different: '), step.isNew) : '',
      badStep(step) ? h('ul', { className: 'note fails' }, step.fails.map((f) => h('li', {}, f))) : ''),
    rest.length ? h('div', { className: 'panels' }, rest.map((p) => PANELS[p.type](p))) : '');
  if (image.length) el.style.setProperty('--ratio', image[0].width / image[0].height);
  return el;
}

const heading = (test) => [
  h('h2', {}, `${test.number}. ${test.title}`, star(test)),
  test.changes ? h('p', { className: 'note changes' }, h('b', { className: 'star' }, '* What changed: '), test.changes, test.was ? ` (Before: version ${test.was}.)` : '') : '',
  test.checks ? h('p', {}, test.checks) : '',
  test.fail ? h('p', { className: 'note fails' }, h('b', {}, 'The test stopped: '), test.fail) : '',
  test.setup?.length ? h('div', { className: 'setup' }, 'Prepared off screen, before the first step:', h('ul', {}, test.setup.map((line) => h('li', {}, line)))) : '',
].filter(Boolean);

// ---- One step at a time (gallery), or everything on one long page (timeline) ----

function current(hash) {
  for (const a of $('toc').querySelectorAll('ul a')) {
    if (a.hash && a.hash === hash) {
      a.setAttribute('aria-current', 'true');
      a.scrollIntoView({ block: 'nearest' });
    } else a.removeAttribute('aria-current');
  }
}

let at = 0;
function show(i, focusOn) {
  if (!steps[i]) return;
  at = i;
  const { test, s } = steps[i];
  if (s === 0) $('main').scrollTop = 0;
  history.replaceState(null, '', address(test, s));
  const last = i === steps.length - 1;
  const go = (d) => (e) => show(at + d, e.currentTarget.id);
  $('main').replaceChildren(...heading(test),
    h('div', { className: 'bar' },
      h('button', { id: 'previous', type: 'button', disabled: i === 0, onclick: go(-1) }, '‹ Previous'),
      h('span', { className: 'count' }, `Step ${s + 1} of ${test.steps.length}`),
      h('button', { id: 'next', type: 'button', disabled: last, onclick: go(1) }, s === test.steps.length - 1 && !last ? 'Next test ›' : 'Next ›'),
      h('label', {}, h('input', { type: 'checkbox', checked: !plain, onchange: (e) => { plain = !e.target.checked; for (const x of document.querySelectorAll('.shot')) x.classList.toggle('plain', plain); } }), ' Show the marks')),
    drawStep(steps[i]));
  current(address(test, 0));
  if (focusOn) $(focusOn).focus();
  for (const p of steps[i + 1]?.step.panels ?? []) if (p.type === 'image') new Image().src = `${REPORT.images}/${p.file}`;
}
function fromAddress() {
  const [id, n = '1'] = decodeURIComponent(location.hash.slice(1)).split('/');
  const found = steps.findIndex((x) => x.test.id === id && x.s === Number(n) - 1);
  if (!timeline) return show(Math.max(0, found));
  current(location.hash);
  if (found >= 0) document.getElementById(`${id}/${n}`).scrollIntoView();
}

if (timeline) {
  $('main').append(...tests.flatMap((test) => [...heading(test), ...steps.filter((x) => x.test === test).map(drawStep)]));
} else {
  addEventListener('keydown', (e) => {
    if (e.key === 'ArrowRight') show(at + 1);
    if (e.key === 'ArrowLeft') show(at - 1);
  });
}
addEventListener('hashchange', fromAddress);
fromAddress();
</script>
</body>
</html>
```

<!-- file: report.mjs -->
```js
// Runs the tests of a visual report and writes it: <name>.html (open with a double click), <name>.json and
// <name>-images/. Later versions are <name>-v2.html and so on. Node 22 or later, no packages.
//
//   node my-report.mjs                                     every test (version 1, or any version of a timeline)
//   node my-report.mjs --only=a,b                          only these; the rest of the report stays as it is
//   node my-report.mjs --version=2 --only=a,b --removed=c  a later version of a gallery: only what changed
//   node my-report.mjs --version=2 --texts                 no new run: only titles, descriptions and the page itself
//   --plant                                                breaks every expectation given to expectChanges, to prove it can fail
import { spawnSync } from 'node:child_process';
import fs from 'node:fs';
import path from 'node:path';
import { parseArgs } from 'node:util';

const { values: args } = parseArgs({ options: { version: { type: 'string', default: '1' }, only: { type: 'string' }, removed: { type: 'string' }, texts: { type: 'boolean' }, plant: { type: 'boolean' } } });
const list = (s) => (s ? s.split(',') : []);

// config:
//   name, out (folder), title, about, layout: 'gallery' (tests are independent) or 'timeline' (each step continues the last)
//   roles: { guest: '#1c6b4a' }     the color of each person's badge
//   sections: [{ id, title }]
//   tests: [{ id, section, title, checks, setup: ['...'], changes: { 2: 'what changed in version 2' }, run(t) }]
//   prepare()                       once, before the first test
//   open(test, add)                 before each test: resets the state (gallery), returns t, what run(t) gets
//   failed(t, error)                a test stopped: add a last picture here
//   close(t), finish()              after each test, and at the end
// add(step): { title, who, role, where, phase, say, judge, isNew, fails: [], panels: [] }
//   where: a URL, or any text saying which screen or folder this is.  An image panel comes with `data`, its bytes.
export async function runReport(config) {
  const { out, name, tests, sections } = config;
  const version = Number(args.version);
  const timeline = config.layout === 'timeline';
  const nameOf = (v) => (v === 1 ? name : `${name}-v${v}`);
  const jsonFile = (v) => path.join(out, `${nameOf(v)}.json`);
  const read = (v) => (fs.existsSync(jsonFile(v)) ? JSON.parse(fs.readFileSync(jsonFile(v), 'utf8')) : null);
  const only = list(args.only);
  const unknown = only.filter((id) => !tests.some((test) => test.id === id));
  if (unknown.length) throw new Error(`no test ${unknown.join(', ')}`);
  if (timeline && only.length) throw new Error('a timeline runs whole: each step needs the ones before it');
  if (!timeline && version > 1 && !only.length && !args.texts && !args.removed) throw new Error('a later version has only what changed: --only=<tests>, --removed=<tests>');
  if (args.plant) config.out = path.join(out, 'planted'); // never over the real report

  const earlier = [];
  for (let v = version - 1; v > 0; v--) if (read(v)) earlier.push(read(v)); // the latest first
  const old = read(version);
  const images = `${nameOf(version)}-images`;
  const report = { title: config.title, about: config.about, layout: config.layout ?? 'gallery', roles: config.roles, version, sections, images, madeAt: new Date().toISOString(), tests: old?.tests ?? [], removed: old?.removed ?? [] };

  // ---- Run ----

  const wanted = args.texts ? [] : tests.filter((test) => (only.length ? only.includes(test.id) : version === 1 || timeline));
  if (wanted.length === tests.length) report.tests = [];
  const folder = path.join(config.out, images);
  fs.mkdirSync(config.out, { recursive: true });
  if (wanted.length) await config.prepare?.();
  try {
    for (const test of wanted) {
      const steps = [];
      const files = [];
      const add = (step) => {
        const panels = (step.panels ?? []).map(({ data, ...panel }) => {
          if (panel.type !== 'image') return panel;
          files.push([`${test.id}-${files.length + 1}.${panel.format ?? 'webp'}`, data]);
          return { ...panel, file: files.at(-1)[0] };
        });
        steps.push({ ...step, fails: step.fails ?? [], panels });
      };
      // Not in the try: with the app down, the whole run stops and the report stays as it was.
      const t = await config.open?.(test, add) ?? { add };
      let fail;
      try {
        await test.run(t);
      } catch (err) {
        fail = err.message;
        await Promise.resolve(config.failed?.(t, err)).catch(() => {});
      } finally {
        await config.close?.(t);
      }
      if (!steps.length) add({ say: 'The test stopped before its first step.', fails: [fail ?? 'no steps'] });
      if (files.length) fs.mkdirSync(folder, { recursive: true });
      if (fs.existsSync(folder)) for (const file of fs.readdirSync(folder)) if (file.replace(/-\d+\.\w+$/, '') === test.id) fs.rmSync(path.join(folder, file));
      for (const [file, data] of files) fs.writeFileSync(path.join(folder, file), data);
      const changedIn = old?.tests.find((x) => x.id === test.id)?.changedIn;
      report.tests = [...report.tests.filter((x) => x.id !== test.id), { id: test.id, steps, ...(fail && { fail }), ...(changedIn && { changedIn }) }];
      const wrong = steps.flatMap((s, i) => s.fails.map((f) => `step ${i + 1}: ${f}`));
      if (fail && !wrong.some((f) => f.includes(fail))) wrong.push(fail);
      console.log(`${wrong.length ? 'FAIL' : 'ok  '} ${test.id} (${steps.length})${wrong.map((f) => `\n       - ${f}`).join('')}`);
    }
  } finally {
    if (wanted.length) await config.finish?.();
  }

  // ---- Texts, numbers and what earlier versions had ----

  // A test keeps its number for good, so a note about "test 9" means the same test in every version.
  const numbers = new Map();
  for (const r of [...earlier, ...(old && (version > 1 || only.length || args.texts) ? [old] : [])]) for (const x of [...r.tests, ...r.removed]) numbers.set(x.id, x.number);
  const order = tests.map((test) => test.id);
  report.tests = report.tests.filter((x) => order.includes(x.id)).sort((a, b) => order.indexOf(a.id) - order.indexOf(b.id));
  for (const x of report.tests) {
    const { section, title, checks, setup = [], changes } = tests.find((test) => test.id === x.id);
    if (!numbers.has(x.id)) numbers.set(x.id, Math.max(0, ...numbers.values()) + 1);
    const was = earlier.find((r) => r.tests.some((y) => y.id === x.id))?.version;
    Object.assign(x, { number: numbers.get(x.id), section, title, checks, setup, changes: changes?.[version], was });
    if (was && !x.changes && !timeline) console.log(`! say what changed in ${x.id}: changes: { ${version}: '...' }`);
  }
  for (const id of list(args.removed)) {
    const last = earlier.flatMap((r) => r.tests).find((x) => x.id === id);
    if (!last) throw new Error(`no earlier version has ${id}`);
    if (!report.removed.some((x) => x.id === id)) report.removed.push({ id, number: last.number, title: last.title });
  }

  const write = (r) => {
    fs.writeFileSync(path.join(config.out, `${nameOf(r.version)}.json`), `${JSON.stringify(r, null, 1)}\n`);
    const viewer = fs.readFileSync(path.join(import.meta.dirname, 'viewer.html'), 'utf8');
    fs.writeFileSync(path.join(config.out, `${nameOf(r.version)}.html`), viewer.replace('/*REPORT*/ null', () => JSON.stringify(r).replaceAll('<', '\\u003c')));
  };
  write(report);

  // An asterisk in the last earlier report that has a test this version changes.
  const changed = [...report.tests.filter((x) => !timeline || x.changes), ...report.removed].map((x) => x.id);
  if (!args.plant) {
    for (const r of earlier) {
      const before = JSON.stringify(r);
      for (const x of r.tests) {
        const isLast = !earlier.some((later) => later.version > r.version && later.tests.some((y) => y.id === x.id));
        if (isLast && changed.includes(x.id)) x.changedIn = version;
        else if (x.changedIn === version) delete x.changedIn;
      }
      if (JSON.stringify(r) !== before) write(r);
    }
  }
  const bad = report.tests.filter((x) => x.fail || x.steps.some((s) => s.fails.length)).length;
  console.log(`${report.tests.length} tests, ${report.tests.reduce((n, x) => n + x.steps.length, 0)} steps, ${bad} not as expected: ${path.join(config.out, `${nameOf(version)}.html`)}`);
  process.exitCode = bad ? 1 : 0;
}

// ---- State that isn't a screen ----

// A command really run, as a panel. expect: { code: 0, says: ['text the output must have'] }. hide: { 'C:/real/path': 'target' }
export function command(file, argv, { shown, input, cwd, env, code = 0, says = [], hide = {}, timeout = 60_000 } = {}) {
  const r = spawnSync(file, argv, { input, cwd, env: { ...process.env, ...env }, encoding: 'utf8', timeout });
  if (r.error) throw r.error;
  const tidy = (s) => Object.entries(hide).reduce((all, [from, to]) => all.replaceAll(from, to).replaceAll(from.replaceAll('\\', '/'), to), s);
  const text = tidy(r.stdout + r.stderr).replaceAll('\r\n', '\n').trimEnd();
  const fails = r.status === code ? [] : [`exit code ${r.status}, expected ${code}`];
  for (const s of [says].flat()) if (!text.includes(s)) fails.push(`the output should contain: ${s}`);
  return { fails, panel: { type: 'command', cmd: tidy(shown ?? [path.basename(file), ...argv.map((a) => (/\s/.test(a) ? `"${a}"` : a))].join(' ')), out: text, code: r.status } };
}
export const byHand = (what) => ({ type: 'command', kind: 'By hand', cmd: what });

// { 'bin/a.txt': bytes, 'bin': null (a folder) }
export function snapFolder(dir, skip = () => false) {
  const all = {};
  if (!fs.existsSync(dir)) return all;
  for (const e of fs.readdirSync(dir, { recursive: true, withFileTypes: true })) {
    const full = path.join(e.parentPath, e.name);
    const name = path.relative(dir, full).replaceAll('\\', '/');
    if (!skip(name)) all[name] = e.isDirectory() ? null : fs.readFileSync(full);
  }
  return all;
}

// { name: '+' | '-' | '~' }, for snapshots of anything: values are bytes, or plain data.
export function changesOf(before, now) {
  const same = (a, b) => (Buffer.isBuffer(a) && Buffer.isBuffer(b) ? a.equals(b) : JSON.stringify(a) === JSON.stringify(b));
  const out = {};
  for (const k of new Set([...Object.keys(before), ...Object.keys(now)])) {
    if (!(k in before)) out[k] = '+';
    else if (!(k in now)) out[k] = '-';
    else if (!same(before[k], now[k])) out[k] = '~';
  }
  return out;
}

// wanted: '+ bin/a.txt; ~ b.yaml', written before the run. What didn't happen fails, and so does what nobody expected.
export function expectChanges(what, changes, wanted) {
  const want = new Set(wanted.split(';').map((s) => s.trim().replace(/\s+/g, ' ')).filter(Boolean));
  if (args.plant) want.add('+ planted, must be reported as missing');
  const got = new Set(Object.entries(changes).map(([k, m]) => `${m} ${k}`));
  return [
    ...[...want].filter((x) => !got.has(x)).map((x) => `${what}: expected, but didn't happen: ${x}`),
    ...[...got].filter((x) => !want.has(x)).map((x) => `${what}: happened, but wasn't expected: ${x}`),
  ];
}
// Only the files of a folder's changes, without the folders they are in.
export const filesOnly = (changes, before, now) => Object.fromEntries(Object.entries(changes).filter(([k]) => (k in now ? now[k] : before[k]) !== null));

function summary(marks) {
  const n = (m) => marks.filter((x) => x === m).length;
  return [['+', 'added'], ['-', 'deleted'], ['~', 'changed']].filter(([m]) => n(m)).map(([m, w]) => `${n(m)} ${w}`).join(', ') || 'no change';
}

// The folder as an ASCII tree, with what changed in it. describe(name, bytes): a short text after a file's name: what
// it means to the reader (its first line, its version, who made it), never a hash.
export function treePanel(title, before, now, { describe = (_, bytes) => `${bytes.length} B`, open } = {}) {
  const changes = changesOf(before, now);
  const every = { ...before, ...now };
  const lines = [{ text: `${title}/` }];
  const parent = (p) => p.slice(0, Math.max(0, p.lastIndexOf('/')));
  (function walk(folder, indent) {
    const inside = Object.keys(every).filter((p) => p !== '' && parent(p) === folder).sort((a, b) => (every[a] !== null) - (every[b] !== null) || a.localeCompare(b));
    inside.forEach((p, i) => {
      const last = i === inside.length - 1;
      const isFolder = every[p] === null;
      let note = isFolder ? '' : describe(p, every[p]);
      if (changes[p] === '~' && before[p]) {
        const was = describe(p, before[p]);
        note += was === note ? '  (content changed)' : `  (was ${was})`;
      }
      lines.push({ mark: changes[p], pre: `${indent}${last ? '└── ' : '├── '}`, text: p.split('/').at(-1) + (isFolder ? '/' : ''), note });
      if (isFolder) walk(p, `${indent}${last ? '    ' : '│   '}`);
    });
  })('', '');
  if (lines.length === 1) lines.push({ text: '(empty)' });
  const files = Object.values(filesOnly(changes, before, now));
  return { type: 'lines', title, summary: summary(files), open: open ?? Object.keys(changes).length > 0, lines };
}

// What changed inside a text: a config file, JSON, a log. Only the changed lines and `around` lines near them.
export function diffPanel(title, before, now, { around = 2, open } = {}) {
  const a = before ? before.split(/\r?\n/) : [];
  const b = now ? now.split(/\r?\n/) : [];
  const same = Array.from({ length: a.length + 1 }, () => new Uint32Array(b.length + 1));
  for (let i = a.length - 1; i >= 0; i--) for (let j = b.length - 1; j >= 0; j--) same[i][j] = a[i] === b[j] ? same[i + 1][j + 1] + 1 : Math.max(same[i + 1][j], same[i][j + 1]);
  const all = [];
  for (let i = 0, j = 0; i < a.length || j < b.length; ) {
    if (i < a.length && j < b.length && a[i] === b[j]) all.push({ text: a[i++] }), j++;
    else if (i < a.length && (j === b.length || same[i + 1][j] >= same[i][j + 1])) all.push({ mark: '-', text: a[i++] });
    else all.push({ mark: '+', text: b[j++] });
  }
  const near = all.map((_, i) => all.slice(Math.max(0, i - around), i + around + 1).some((l) => l.mark));
  const lines = all.flatMap((l, i) => (near[i] ? [l] : near[i - 1] || i === 0 ? [{ text: '...' }] : []));
  return { type: 'lines', title, summary: summary(all.map((l) => l.mark)), open, lines };
}

// Rows of a database table, a queue or a cart, compared by their key column.
export function tablePanel(title, key, before, now, { columns, open } = {}) {
  const byKey = (rows) => Object.fromEntries(rows.map((r) => [String(r[key]), r]));
  const [a, b] = [byKey(before), byKey(now)];
  const changes = changesOf(a, b);
  const cols = columns ?? Object.keys(now[0] ?? before[0] ?? { [key]: '' });
  const text = (v) => (v === null || v === undefined ? '' : typeof v === 'object' ? JSON.stringify(v) : String(v));
  // In the order they have now, then the deleted ones.
  const rows = [...now, ...before.filter((r) => !(String(r[key]) in b))].map((r) => {
    const k = String(r[key]);
    return { mark: changes[k], cells: cols.map((c) => (changes[k] === '~' && text(a[k][c]) !== text(b[k][c]) ? [text(a[k][c]), text(b[k][c])] : text(r[c]))) };
  });
  return { type: 'table', title, summary: summary(Object.values(changes)), open, columns: cols, rows };
}
```

<!-- file: browser.mjs -->
```js
// A headless Chrome or Edge for report.mjs, over the DevTools protocol: no packages, Node 22 or later.
//
// A place on a page is a string: CSS, then optionally "text" it must contain; `label=Text` is the field with that
// label; `A >> B` looks for B inside A. Only what's visible counts, and the first match wins.
//   '.orders li "Blue lamp" >> button "Approve"'
import { spawn, spawnSync } from 'node:child_process';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';

const CHROMES = [
  process.env.CHROME,
  'C:/Program Files/Google/Chrome/Application/chrome.exe',
  'C:/Program Files (x86)/Google/Chrome/Application/chrome.exe',
  'C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe',
  'C:/Program Files/Microsoft/Edge/Application/msedge.exe',
  '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome',
  '/usr/bin/google-chrome',
  '/usr/bin/chromium',
  '/usr/bin/chromium-browser',
];
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

// Always await close(): it deletes the browser's profile folder.
export async function launch() {
  const executable = CHROMES.find((p) => p && fs.existsSync(p));
  if (!executable) throw new Error('no Chrome or Edge found: set CHROME to its path');
  const profile = fs.mkdtempSync(path.join(os.tmpdir(), 'visual-report-'));
  const chrome = spawn(executable, ['--headless=new', '--remote-debugging-port=0', `--user-data-dir=${profile}`, '--no-first-run', '--no-default-browser-check', '--hide-scrollbars', '--lang=en-US', 'about:blank']);
  const exited = new Promise((resolve) => chrome.once('exit', resolve));
  const pending = new Map();
  const listeners = new Map();
  let nextId = 0;
  let ws;
  const send = (method, params = {}, sessionId) =>
    new Promise((resolve, reject) => {
      const id = ++nextId;
      pending.set(id, { method, resolve, reject });
      ws.send(JSON.stringify({ id, method, params, sessionId }));
    });
  let closing;
  const close = () => (closing ??= quit());
  async function quit() {
    if (ws) send('Browser.close').catch(() => {});
    const timer = setTimeout(() => {
      if (process.platform === 'win32') spawnSync('taskkill', ['/PID', String(chrome.pid), '/T', '/F'], { stdio: 'ignore' });
      else chrome.kill('SIGKILL');
    }, 5000);
    await exited;
    clearTimeout(timer);
    await fs.promises.rm(profile, { recursive: true, force: true, maxRetries: 10, retryDelay: 200 });
  }
  process.once('SIGINT', () => close().then(() => process.exit(130)));
  const url = await new Promise((resolve, reject) => {
    let out = '';
    chrome.stderr.on('data', (d) => {
      out += d;
      const found = /DevTools listening on (ws:\/\/\S+)/.exec(out);
      if (found) resolve(found[1]);
    });
    chrome.once('exit', () => reject(new Error(`the browser exited:\n${out}`)));
  });
  ws = new WebSocket(url);
  ws.onmessage = (e) => {
    const msg = JSON.parse(e.data);
    if (!msg.id) return listeners.get(`${msg.sessionId} ${msg.method}`)?.(msg.params);
    const { method, resolve, reject } = pending.get(msg.id);
    pending.delete(msg.id);
    if (msg.error) reject(new Error(`${method}: ${msg.error.message}`));
    else resolve(msg.result);
  };
  await new Promise((resolve, reject) => {
    ws.onopen = resolve;
    ws.onerror = () => reject(new Error(`could not connect to ${url}`));
  });
  return { send, close, on: (sessionId, method, listener) => listeners.set(`${sessionId} ${method}`, listener) };
}

// Runs in the page.
const LOCATE = `(spec) => {
  const clean = (s) => s.replace(/\\s+/g, ' ').trim();
  const visible = (el) => el.getClientRects().length > 0 && getComputedStyle(el).visibility !== 'hidden';
  let at = document;
  for (const part of spec.split(' >> ')) {
    if (part.startsWith('label=')) {
      const label = [...at.querySelectorAll('label')].find((l) => visible(l) && clean(l.textContent).startsWith(part.slice(6)));
      at = label && (label.htmlFor ? document.getElementById(label.htmlFor) : label.querySelector('input, select, textarea'));
    } else {
      const [, css, text] = /^(.*?)(?:\\s*"(.*)")?$/.exec(part);
      at = [...at.querySelectorAll(css)].find((el) => visible(el) && (!text || clean(el.textContent).includes(text)));
    }
    if (!at) return null;
  }
  return at;
}`;
// Loaded, pictures too, and nothing on the page moved for a moment (or 3 seconds passed: a clock never stops).
const QUIET = `new Promise((done) => {
  let timer;
  const ready = () => document.readyState === 'complete' && [...document.images].every((i) => i.complete || i.loading === 'lazy');
  const wait = () => { clearTimeout(timer); timer = setTimeout(() => (ready() ? done(true) : wait()), 150); };
  new MutationObserver(wait).observe(document, { subtree: true, childList: true, attributes: true, characterData: true });
  setTimeout(() => done(true), 3000);
  wait();
})`;

// One person's own browser window (own cookies and storage).
//   who, role: the name and color of the badge.  add: from the report's open(test, add).  origin: before every path.
//   storage: { key: value } for localStorage: a signed-in session, the theme, an answered cookie banner.
//   cookies: [{ name, value, url }].  topBar: the height of a bar that stays on top of the page.
export async function openPage(browser, { who, role, add, origin = '', storage = {}, cookies = [], width = 1280, height = 720, topBar = 0 }) {
  const { browserContextId } = await browser.send('Target.createBrowserContext');
  const { targetId } = await browser.send('Target.createTarget', { url: 'about:blank', browserContextId });
  const { sessionId } = await browser.send('Target.attachToTarget', { targetId, flatten: true });
  const send = (method, params) => browser.send(method, params, sessionId);
  await send('Page.enable');
  await send('Emulation.setDeviceMetricsOverride', { width, height, deviceScaleFactor: 1, mobile: false });
  await send('Emulation.setEmulatedMedia', { features: [{ name: 'prefers-reduced-motion', value: 'reduce' }, { name: 'prefers-color-scheme', value: 'light' }] });
  if (cookies.length) await send('Network.setCookies', { cookies });
  await send('Page.addScriptToEvaluateOnNewDocument', { source: `if (location.origin === ${JSON.stringify(origin)}) for (const [k, v] of Object.entries(${JSON.stringify(storage)})) localStorage.setItem(k, v);` });

  async function evaluate(expression) {
    const { result, exceptionDetails } = await send('Runtime.evaluate', { expression, awaitPromise: true, returnByValue: true, userGesture: true });
    if (exceptionDetails) throw new Error(exceptionDetails.exception?.description ?? exceptionDetails.text);
    return result.value;
  }
  // body: JS that uses \`el\`, the place.
  const on = (spec, body) => evaluate(`(async () => { const el = (${LOCATE})(${JSON.stringify(spec)}); ${body} })()`);

  async function waitFor(spec, { gone = false, seconds = 10 } = {}) {
    for (const end = Date.now() + seconds * 1000; Date.now() < end; await sleep(100)) {
      if ((await on(spec, 'return Boolean(el)').catch(() => gone)) !== gone) return;
    }
    throw new Error(`${who}: ${gone ? 'still there' : 'not found'}: ${spec}`);
  }
  async function settle() {
    await sleep(120);
    for (let i = 0; i < 20 && !(await evaluate(QUIET).catch(() => false)); i++) await sleep(100); // fails while moving to another page
  }
  async function open(url) {
    const { errorText } = await send('Page.navigate', { url: /^\w+:/.test(url) ? url : origin + url });
    if (errorText) throw new Error(`${url}: ${errorText}`);
    await settle();
  }
  const rect = (spec) => on(spec, 'const r = el.getBoundingClientRect(); return { x: r.x, y: r.y, w: r.width, h: r.height }');

  async function click(spec, button = 'left') {
    await waitFor(spec);
    await on(spec, `el.scrollIntoView({ block: 'center', behavior: 'instant' })`);
    const { x, y, w, h } = await rect(spec);
    for (const type of ['mouseMoved', 'mousePressed', 'mouseReleased']) await send('Input.dispatchMouseEvent', { type, x: x + w / 2, y: y + h / 2, button: type === 'mouseMoved' ? 'none' : button, clickCount: 1 });
    await settle();
  }

  // A value into a box, or an option (by its text) in a list. Date boxes take the value as it is.
  async function type(spec, value) {
    await waitFor(spec);
    const kind = await on(spec, 'el.focus(); return el.type');
    const fire = `for (const e of ['input', 'change']) el.dispatchEvent(new Event(e, { bubbles: true }));`;
    if (kind === 'select-one') {
      const found = await on(spec, `const o = [...el.options].find((o) => o.text.includes(${JSON.stringify(value)})); if (o) { el.value = o.value; ${fire} } return Boolean(o)`);
      if (!found) throw new Error(`no option ${value} in ${spec}`);
    } else if (/date|time|month|week|color|range/.test(kind ?? '')) {
      await on(spec, `el.value = ${JSON.stringify(value)}; ${fire}`);
    } else {
      await on(spec, `el.select ? el.select() : getSelection().selectAllChildren(el)`);
      if (value === '') for (const type of ['keyDown', 'keyUp']) await send('Input.dispatchKeyEvent', { type, key: 'Delete', code: 'Delete', windowsVirtualKeyCode: 46 });
      else await send('Input.insertText', { text: String(value) });
    }
  }

  // The next click opens a file picker: these files are picked.
  async function pickFiles(files) {
    await send('Page.setInterceptFileChooserDialog', { enabled: true });
    browser.on(sessionId, 'Page.fileChooserOpened', ({ backendNodeId }) => send('DOM.setFileInputFiles', { files, backendNodeId }));
  }

  const picture = async (focus = [], cursors = []) => {
    const { data } = await send('Page.captureScreenshot', { format: 'webp', quality: 82 });
    return { type: 'image', width, height, focus, cursors, data: Buffer.from(data, 'base64') };
  };

  // One step of the report. type: { place: value } is typed first and marked; focus: the places to look at;
  // click or rightClick: marked, and really pressed once the picture is taken. The rest (judge, isNew) goes to the step.
  async function shot(phase, say, { focus = [], type: typed = {}, click: left, rightClick, panels = [], ...more } = {}) {
    const pressed = left ?? rightClick;
    const places = [focus].flat();
    for (const [spec, value] of Object.entries(typed)) await type(spec, value);
    const all = [...places, ...Object.keys(typed), ...(pressed ? [pressed] : [])];
    for (const spec of all) await waitFor(spec);
    // Everything marked on the screen at once: the middle of it all in the middle of the screen.
    if (all.length) await on(all[0], `
      const els = ${JSON.stringify(all)}.map(${LOCATE});
      const scrolls = (e) => e && e !== document.body && e !== document.documentElement && (/auto|scroll/.test(getComputedStyle(e).overflowY) && e.scrollHeight > e.clientHeight || scrolls(e.parentElement));
      if (scrolls(el.parentElement)) els.forEach((e) => e.scrollIntoView({ block: 'nearest', behavior: 'instant' }));
      const boxes = els.map((e) => e.getBoundingClientRect());
      const top = Math.min(...boxes.map((b) => b.top)), bottom = Math.max(...boxes.map((b) => b.bottom));
      const room = innerHeight - ${topBar};
      if (top < ${topBar} || bottom > innerHeight) scrollBy({ top: bottom - top > room - 40 ? top - ${topBar} - 20 : (top + bottom) / 2 - ${topBar} - room / 2, behavior: 'instant' });`);
    await settle();
    // Where it is in the picture. A mark on something the picture doesn't show is an error, not a report.
    const seen = async (spec) => {
      const { x, y, w, h } = await rect(spec);
      const left = Math.max(0, x), top = Math.max(0, y), right = Math.min(width, x + w), bottom = Math.min(height, y + h);
      if (right - left < Math.min(w, width) / 2 || bottom - top < Math.min(h, height) / 2) throw new Error(`${who}: not on the screen, take another picture for it: ${spec}`);
      const covered = await on(spec, `const at = document.elementFromPoint(${(left + right) / 2}, ${(top + bottom) / 2}); return !(at && (el.contains(at) || at.contains(el)))`);
      if (covered) throw new Error(`${who}: something covers it: ${spec}`);
      return { left, top, right, bottom };
    };
    const boxes = [];
    for (const spec of places) {
      const b = await seen(spec);
      const [x, y] = [Math.max(0, Math.round(b.left - 4)), Math.max(0, Math.round(b.top - 4))];
      boxes.push({ x, y, w: Math.min(width, Math.round(b.right + 4)) - x, h: Math.min(height, Math.round(b.bottom + 4)) - y });
    }
    const cursors = [];
    for (const [kind, spec] of [...Object.keys(typed).map((s) => ['type', s]), ...(pressed ? [[left ? 'click' : 'right-click', pressed]] : [])]) {
      const b = await seen(spec);
      cursors.push({ kind, x: Math.round((b.left + b.right) / 2), y: Math.round((b.top + b.bottom) / 2) });
    }
    add({ who, role, phase, say, where: await evaluate('location.href'), ...more, panels: [await picture(boxes, cursors), ...panels] });
    if (pressed) await click(pressed, left ? 'left' : 'right');
  }

  return {
    open, click, type, waitFor, evaluate, pickFiles,
    before: (say, marks) => shot('Before', say, marks),
    after: (say, marks) => shot('After', say, marks),
    result: (say, marks) => shot('Result', say, marks),
    // What the screen shows when a test stopped, as a red step.
    failed: async (err) => add({ who, role, phase: 'Stopped', say: 'The screen when the test stopped.', where: await evaluate('location.href'), fails: [err.message], panels: [await picture()] }),
    close: () => browser.send('Target.disposeBrowserContext', { browserContextId }),
  };
}
```
