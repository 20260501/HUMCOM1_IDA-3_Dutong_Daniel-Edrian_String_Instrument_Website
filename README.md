# HANDOFF: [STRINGVERSE]

**How to use this file**

1. Replace every [bracketed text] with your own answer.
2. Delete the "Tip" lines when you are done.
3. Keep this file inside your project root folder (next to index.html).

## 1. Student Information

- **Name:** [Dutong, Daniel Edrian]
- **Course & Section:** [ HUMCOM1 - IDA 3]
- **Root Folder Name:** [ Dutong - HUMCOM1_IDA3_Dutong_Daniel Edrian]
- **Date of Week 1 Check:** [Month Day, Year]
- **No-Switch Policy:** [X] I understand that my theme is LOCKED after the Week 1 check and I cannot change it later.

## 2. UX Project Proposal

### 2.1 User Problem

*What real problem will your website help solve? Who has this problem?*

Many beginners find it hard to start learning a string instrument because information about instruments, lessons, sounds, and buying advice is scattered across many websites. Stringverse helps by putting instrument profiles, a practice path, free tuner and metronome links, sound samples, history, and buying and care tips in one friendly guide.

### 2.2 Target Audience

*Describe the people who will use your website.*

- **Age range:** 13–25 years old, plus curious adult beginners
- **Who they are:** Students and hobbyists who want to pick an instrument or start learning one
- **Devices they use:** Mostly smartphones, with some laptops
- **Internet access:** Often mobile data, so the site avoids heavy scripts and loads audio only when played.
- **Accessibility needs:** Readable text, strong color contrast, keyboard-friendly navigation, and descriptive image alt text.
- **How this affects my design:** Light-weight pages with plain HTML and CSS, a simple 8-link navigation bar, large tappable buttons, white text on a dark background for contrast, and layouts that stack on small screens.

### 2.3 Chosen Aesthetic Theme

*How will your website look and feel?*

- **Theme name:** Autumn Forest Serenade
- **3 mood words:** warm, cozy, musical
- **Why this theme fits my users:** The deep mahogany, garnet, and bronze colors feel like wood and string instruments, which makes beginners feel welcome. The autumn forest images give each instrument a calm, inviting look.

### 2.4 Interface Goals

*What should users be able to do on your website? Make each goal clear and specific.*

1. Users can reach any of the 8 main pages from the navigation bar on every page.
2. Users can click an instrument photo to open a popup with its description, and close it without leaving the page.
3. Users can play a sound sample for each of 8 instruments and see its source and license.
4. Users can follow a 7-step practice path and open a tuner or metronome in one click.
5. Users can read all text comfortably on a phone, because the layout adapts at 900px and 680px.

## 3. Design Tokens Summary

*Copy these from the :root block in css/style.css.*

| **Token Name**    | **Value**                    | **Where I Use It**                  |
|-------------------|------------------------------|-------------------------------------|
| --color-primary   | #d58936                     | Borders, lines, buttons, highlights |
| --color-secondary | #a44200                     | Secondary accents                   |
| --color-bg        | #3c1518                     | Page background                     |
| --color-surface   | #69140e                     | Card and panel backgrounds          |
| --color-text      | #ffffff                     | Main text                           |
| --font-main       | Arial, Helvetica, sans-serif | All body text                       |
| --font-size-base  | 16px                         | Normal text size                    |
| --space-md        | 16px                         | Normal gaps and padding             |

## 4. Folder Structure

```
[Activity Number, Lastname - Folder]/
├── index.html
├── instruments.html
├── learn.html
├── teachers.html
├── history.html
├── sound.html
├── care.html
├── community.html
├── HANDOFF.md
├── style.css
└── Assets/
    ├── violin.png, banjo.jpg, cello.jpg, double-bass.jpg
    ├── guitar.jpg, harp.jpg, ukulele.jpg, SITAR.png
    └── Autumn Forest Guitar Serenade.png
```

## 5. Progress Log

- **Week 1:** Folder created, :root tokens added, proposal written
- **Week 2:** Semantic HTML, 4-link navigation, form card, centered layout
- **Week 3:** [To be updated]

## 6. Handoff Notes

*Write as if another student must continue your work tomorrow.*

**What is finished:**

- Home page with cards linking to every section
- Instruments gallery with CSS-only popups for all 8 instruments
- Learn page with the lesson carousel, practice path, and tuner and metronome links
- History timeline with a popup for each instrument
- Sound Library with 8 audio players, sources, and licenses
- Buy & Care comparison table and tips
- Consistent navigation, header, and footer across all pages

**What is not finished yet:**

- Find a Teacher: the filters are placeholders, and no teacher listings exist yet
- Community & Events: events, discussions, and member videos are "coming soon"
- The "About Stringverse" card on the home page has no link or page
- The history facts still need sources
- No contact form yet (Week 2's "form card" isn't in the current pages)

**Known problems or bugs:**

- The Find a Teacher filters don't do anything yet.
- All the instrument tuner buttons link to the same tuner page, and all the metronome buttons to the same metronome page.
- The audio files are hosted on Wikimedia, so they won't play offline or if the links change.
- The Wikimedia audio links and Assets/ image filenames are case-sensitive on some servers (for example SITAR.png), so check them after uploading.
- The harp sound is a .wav file and may load more slowly on mobile data.
- The page transition uses @view-transition, which only works in some browsers. The site still works without it.

**Next steps:**

1. Add the --font-main, --font-size-base, and --space-md tokens to :root.
2. Fill in the teacher listings or make the filters work.
3. Add real event and discussion content to the Community page.
4. Verify the history facts and add sources.
5. Test on a phone, with keyboard-only navigation, and in a color-contrast checker.

## 7. Sources and Credits

- Clngre. *Violin fingered* [Audio]. Wikimedia Commons. CC BY-SA 3.0. <https://commons.wikimedia.org/wiki/File:Violin_fingered.ogg>
- Poniol60. *Banjo* [Audio]. Wikimedia Commons. CC BY-SA 3.0. <https://commons.wikimedia.org/wiki/File:Banjo.ogg>
- Georg Feitscher. *Cello strings* [Audio]. Wikimedia Commons. CC BY-SA 3.0. <https://commons.wikimedia.org/wiki/File:Cello_strings.ogg>
- Serolillo. *Jazz walking bass on double bass* [Audio]. Wikimedia Commons. CC BY 2.5. <https://commons.wikimedia.org/wiki/File:Jazz_walking_bass_on_double_bass.oga>
- WBOSITG. *A-major* [Audio]. Wikimedia Commons. Public domain. <https://commons.wikimedia.org/wiki/File:A-major.ogg>
- WBDelgadoL. *01 La Nueva Alianza* [Audio]. Wikimedia Commons. CC BY-SA 4.0. <https://commons.wikimedia.org/wiki/File:01_La_Nueva_Alianza.wav>
- Ukulele (French Wikipedia). *Ukulele GCEA cordes a vide* [Audio]. Wikimedia Commons. CC BY-SA 3.0. <https://commons.wikimedia.org/wiki/File:Ukulele_GCEA_cordes_a_vide.ogg>
- Sanath311. *Sitar clipping* [Audio]. Wikimedia Commons. CC BY-SA 3.0. <https://commons.wikimedia.org/wiki/File:Sitar_clipping.ogg>
- Tuner Ninja (online tuner). <https://tuner.ninja/>
- Metronome Online. <https://www.metronomeonline.com/>
- YouTube (beginner lesson searches). <https://www.youtube.com/>
- Instrument images in Assets/: add the creator or tool used (for example, the AI image generator or photographer), since I can't tell where they came from.
