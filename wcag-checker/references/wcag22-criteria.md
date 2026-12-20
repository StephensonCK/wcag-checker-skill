# WCAG 2.2 Success Criteria Reference

All 86 success criteria for WCAG 2.2, grouped by Principle → Guideline → Criterion.
Criteria marked 🆕 are new in WCAG 2.2 (not present in WCAG 2.1).

---

## Principle 1: Perceivable
*Information and user interface components must be presentable to users in ways they can perceive.*

### Guideline 1.1 Text Alternatives
Provide text alternatives for any non-text content so that it can be changed into other forms people need, such as large print, braille, speech, symbols or simpler language.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 1.1.1 | Non-text Content | A | All non-text content that is presented to the user has a text alternative that serves the equivalent purpose, except for specific situations (controls, time-based media, test, sensory, CAPTCHA, decoration). |

### Guideline 1.2 Time-based Media
Provide alternatives for time-based media.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | For prerecorded audio-only and video-only media: an alternative is provided that presents equivalent information. |
| 1.2.2 | Captions (Prerecorded) | A | Captions are provided for all prerecorded audio content in synchronized media, except when the media is a media alternative for text. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | An alternative for time-based media or audio description of the prerecorded video content is provided. |
| 1.2.4 | Captions (Live) | AA | Captions are provided for all live audio content in synchronized media. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Audio description is provided for all prerecorded video content in synchronized media. |
| 1.2.6 | Sign Language (Prerecorded) | AAA | Sign language interpretation is provided for all prerecorded audio content. |
| 1.2.7 | Extended Audio Description (Prerecorded) | AAA | Where pauses in foreground audio are insufficient to allow audio descriptions to convey the sense of the video, extended audio description is provided. |
| 1.2.8 | Media Alternative (Prerecorded) | AAA | An alternative for time-based media is provided for all prerecorded synchronized media. |
| 1.2.9 | Audio-only (Live) | AAA | An alternative for time-based media that presents equivalent information for live audio-only content is provided. |

### Guideline 1.3 Adaptable
Create content that can be presented in different ways (for example simpler layout) without losing information or structure.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 1.3.1 | Info and Relationships | A | Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text. |
| 1.3.2 | Meaningful Sequence | A | If the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined. |
| 1.3.3 | Sensory Characteristics | A | Instructions provided for understanding and operating content do not rely solely on sensory characteristics of components such as shape, color, size, visual location, orientation, or sound. |
| 1.3.4 | Orientation | AA | Content does not restrict its view and operation to a single display orientation, such as portrait or landscape, unless a specific display orientation is essential. |
| 1.3.5 | Identify Input Purpose | AA | The purpose of each input field collecting information about the user can be programmatically determined when the field serves a purpose identified in the Input Purposes section and the content is implemented using technologies with support for identifying the expected meaning. |
| 1.3.6 | Identify Purpose | AAA | In content implemented using markup languages, the purpose of User Interface Components, icons, and regions can be programmatically determined. |

### Guideline 1.4 Distinguishable
Make it easier for users to see and hear content including separating foreground from background.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 1.4.1 | Use of Color | A | Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element. |
| 1.4.2 | Audio Control | A | If any audio on a Web page plays automatically for more than 3 seconds, either a mechanism is available to pause or stop the audio, or a mechanism is available to control audio volume independently from the overall system volume level. |
| 1.4.3 | Contrast (Minimum) | AA | The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for large text (3:1), incidental text, or logotypes. |
| 1.4.4 | Resize Text | AA | Text can be resized without assistive technology up to 200 percent without loss of content or functionality. |
| 1.4.5 | Images of Text | AA | If the technologies being used can achieve the visual presentation, text is used to convey information rather than images of text, except for customizable or essential cases. |
| 1.4.6 | Contrast (Enhanced) | AAA | The visual presentation of text and images of text has a contrast ratio of at least 7:1, except for large text (4.5:1), incidental, or logotypes. |
| 1.4.7 | Low or No Background Audio | AAA | For prerecorded audio-only content, the audio does not contain background sounds, or the background sounds can be turned off. |
| 1.4.8 | Visual Presentation | AAA | For the visual presentation of blocks of text, users can select foreground and background colors, width is no more than 80 characters, text is not justified, line spacing is at least 1.5 within paragraphs, and text can be resized without assistive technology. |
| 1.4.9 | Images of Text (No Exception) | AAA | Images of text are only used for pure decoration or where a particular presentation is essential. |
| 1.4.10 | Reflow | AA | Content can be presented without loss of information or functionality, and without requiring scrolling in two dimensions for: Vertical-scrolling content at a width equivalent to 320 CSS pixels; Horizontal-scrolling content at a height equivalent to 256 CSS pixels. |
| 1.4.11 | Non-text Contrast | AA | Visual information needed to identify UI components and their states, and parts of graphics needed to understand the content, have a contrast ratio of at least 3:1 against adjacent color(s). Exceptions: inactive components, appearance set by the browser and not changed by the author, and graphics whose particular presentation is essential. |
| 1.4.12 | Text Spacing | AA | No loss of content or functionality occurs by setting: line height to at least 1.5x font size; letter spacing to at least 0.12x font size; word spacing to at least 0.16x font size; spacing following paragraphs to at least 2x font size. |
| 1.4.13 | Content on Hover or Focus | AA | Where receiving and then removing pointer hover or keyboard focus triggers additional content to appear and then disappear, the additional content is dismissible, hoverable, and persistent. |

---

## Principle 2: Operable
*User interface components and navigation must be operable.*

### Guideline 2.1 Keyboard Accessible
Make all functionality available from a keyboard.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 2.1.1 | Keyboard | A | All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function requires input that depends on the path of the user's movement. |
| 2.1.2 | No Keyboard Trap | A | If keyboard focus can be moved to a component using a keyboard interface, then focus can be moved away from that component using only a keyboard interface. |
| 2.1.3 | Keyboard (No Exception) | AAA | All functionality of the content is operable through a keyboard interface without requiring specific timings. |
| 2.1.4 | Character Key Shortcuts | A | If a keyboard shortcut is implemented using only letter, punctuation, number, or symbol characters, then a mechanism is available to turn off, remap, or activate only on focus. |

### Guideline 2.2 Enough Time
Provide users enough time to read and use content.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 2.2.1 | Timing Adjustable | A | For each time limit that is set by the content, the user can turn off, adjust, or extend the time limit (except real-time events or essential limits). |
| 2.2.2 | Pause, Stop, Hide | A | For moving, blinking, or scrolling information that starts automatically, lasts more than 5 seconds, and is shown alongside other content, the user can pause, stop, or hide it. For auto-updating information that starts automatically and is shown alongside other content, the user can pause, stop, or hide it, or control how often it updates. Essential cases are excepted. |
| 2.2.3 | No Timing | AAA | Timing is not an essential part of the event or activity presented by the content. |
| 2.2.4 | Interruptions | AAA | Interruptions can be postponed or suppressed by the user, except interruptions involving an emergency. |
| 2.2.5 | Re-authenticating | AAA | When an authenticated session expires, the user can continue the activity without loss of data after re-authenticating. |
| 2.2.6 | Timeouts | AAA | Users are warned of the duration of any user inactivity that could cause data loss, unless the data is preserved for more than 20 hours when the user does not take any actions. |

### Guideline 2.3 Seizures and Physical Reactions
Do not design content in a way that is known to cause seizures or physical reactions.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 2.3.1 | Three Flashes or Below Threshold | A | Web pages do not contain anything that flashes more than three times in any one second period, or the flash is below the general flash and red flash thresholds. |
| 2.3.2 | Three Flashes | AAA | Web pages do not contain anything that flashes more than three times in any one second period. |
| 2.3.3 | Animation from Interactions | AAA | Motion animation triggered by interaction can be disabled, unless the animation is essential. |

### Guideline 2.4 Navigable
Provide ways to help users navigate, find content, and determine where they are.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 2.4.1 | Bypass Blocks | A | A mechanism is available to bypass blocks of content that are repeated on multiple Web pages. |
| 2.4.2 | Page Titled | A | Web pages have titles that describe topic or purpose. |
| 2.4.3 | Focus Order | A | If a Web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive focus in an order that preserves meaning and operation. |
| 2.4.4 | Link Purpose (In Context) | A | The purpose of each link can be determined from the link text alone or from the link text together with its programmatically determined link context. |
| 2.4.5 | Multiple Ways | AA | More than one way is available to locate a Web page within a set of Web pages except where the Web page is the result of, or a step in, a process. |
| 2.4.6 | Headings and Labels | AA | Headings and labels describe topic or purpose. |
| 2.4.7 | Focus Visible | AA | Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible. |
| 2.4.8 | Location | AAA | Information about the user's location within a set of Web pages is available. |
| 2.4.9 | Link Purpose (Link Only) | AAA | A mechanism is available to allow the purpose of each link to be identified from link text alone. |
| 2.4.10 | Section Headings | AAA | Section headings are used to organize the content. |
| 2.4.11 | Focus Not Obscured (Minimum) | AA | 🆕 NEW in WCAG 2.2. When a UI component receives keyboard focus, the component is not entirely hidden by author-created content. |
| 2.4.12 | Focus Not Obscured (Enhanced) | AAA | 🆕 NEW in WCAG 2.2. When a UI component receives keyboard focus, no part of the component is hidden by author-created content. |
| 2.4.13 | Focus Appearance | AAA | 🆕 NEW in WCAG 2.2. When the keyboard focus indicator is visible, an area of it is at least as large as a 2 CSS pixel thick perimeter of the unfocused component, and has a contrast ratio of at least 3:1 between the focused and unfocused states. Exceptions: the browser sets the indicator and the author cannot change it, or the author changes neither the indicator nor its background color. |

### Guideline 2.5 Input Modalities
Make it easier for users to operate functionality through various inputs beyond keyboard.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 2.5.1 | Pointer Gestures | A | All functionality that uses multipoint or path-based gestures for operation can be operated with a single pointer without a path-based gesture, unless a multipoint or path-based gesture is essential. |
| 2.5.2 | Pointer Cancellation | A | For functionality that can be operated using a single pointer, at least one of the following is true: No Down-Event, Abort or Undo, Up Reversal, or Essential. |
| 2.5.3 | Label in Name | A | For UI components with labels that include text or images of text, the name contains the text that is presented visually. |
| 2.5.4 | Motion Actuation | A | Functionality that can be operated by device motion or user motion can also be operated by UI components and responding to the motion can be disabled. |
| 2.5.5 | Target Size (Enhanced) | AAA | The size of the target for pointer inputs is at least 44 by 44 CSS pixels, except where the target is inline, a user agent control, or the small target is essential. |
| 2.5.6 | Concurrent Input Mechanisms | AAA | Web content does not restrict use of input modalities available on a platform except where the restriction is essential. |
| 2.5.7 | Dragging Movements | AA | 🆕 NEW in WCAG 2.2. All functionality that uses a dragging movement for operation can be achieved by a single pointer without dragging, unless dragging is essential or the function is determined by the user agent and not modified by the author. |
| 2.5.8 | Target Size (Minimum) | AA | 🆕 NEW in WCAG 2.2. The size of the target for pointer inputs is at least 24 by 24 CSS pixels, except when: smaller targets are spaced so that 24px circles centered on them do not overlap another target or circle; another control on the same page does the same thing and meets this size; the target is in a sentence or limited by line height; the browser sets the size; or the size is essential or legally required. |

---

## Principle 3: Understandable
*Information and the operation of the user interface must be understandable.*

### Guideline 3.1 Readable
Make text content readable and understandable.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 3.1.1 | Language of Page | A | The default human language of each Web page can be programmatically determined. |
| 3.1.2 | Language of Parts | AA | The human language of each passage or phrase in the content can be programmatically determined except for proper names, technical terms, indeterminate language words, or words that are part of the vernacular. |
| 3.1.3 | Unusual Words | AAA | A mechanism is available for identifying specific definitions of words or phrases used in an unusual or restricted way, including idioms and jargon. |
| 3.1.4 | Abbreviations | AAA | A mechanism for identifying the expanded form or meaning of abbreviations is available. |
| 3.1.5 | Reading Level | AAA | When text requires reading ability more advanced than the lower secondary education level after removal of proper names and titles, supplemental content, or a version that does not require reading ability more advanced than the lower secondary education level, is available. |
| 3.1.6 | Pronunciation | AAA | A mechanism is available for identifying specific pronunciation of words where meaning of the words, in context, is ambiguous without knowing the pronunciation. |

### Guideline 3.2 Predictable
Make Web pages appear and operate in predictable ways.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 3.2.1 | On Focus | A | When any UI component receives focus, it does not initiate a change of context. |
| 3.2.2 | On Input | A | Changing the setting of any UI component does not automatically cause a change of context unless the user has been advised of the behavior before using the component. |
| 3.2.3 | Consistent Navigation | AA | Navigational mechanisms that are repeated on multiple Web pages within a set of Web pages occur in the same relative order each time they are repeated, unless a change is initiated by the user. |
| 3.2.4 | Consistent Identification | AA | Components that have the same functionality within a set of Web pages are identified consistently. |
| 3.2.5 | Change on Request | AAA | Changes of context are initiated only by user request or a mechanism is available to turn off such changes. |
| 3.2.6 | Consistent Help | A | 🆕 NEW in WCAG 2.2. If a Web page contains a help mechanism (human contact, self-help, automated help), and help mechanisms are repeated on multiple pages, they occur in the same relative order to other page content each time they are repeated. |

### Guideline 3.3 Input Assistance
Help users avoid and correct mistakes.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 3.3.1 | Error Identification | A | If an input error is automatically detected, the item that is in error is identified and the error is described to the user in text. |
| 3.3.2 | Labels or Instructions | A | Labels or instructions are provided when content requires user input. |
| 3.3.3 | Error Suggestion | AA | If an input error is automatically detected and suggestions for correction are known, then the suggestion is provided to the user, unless it would jeopardize the security or purpose of the content. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | For Web pages that cause legal commitments or financial transactions for the user to occur, that modify or delete user-controllable data in data storage systems, or that submit user test responses, the submissions are reversible, checked, or confirmed. |
| 3.3.5 | Help | AAA | Context-sensitive help is available. |
| 3.3.6 | Error Prevention (All) | AAA | For Web pages that require the user to submit information, submissions are reversible, checked, or confirmed. |
| 3.3.7 | Redundant Entry | A | 🆕 NEW in WCAG 2.2. Information previously entered by or provided to the user that is required to be entered again in the same process is either auto-populated, or available for the user to select, except when re-entering the information is essential, the information is required for security purposes, or previously entered information is no longer valid. |
| 3.3.8 | Accessible Authentication (Minimum) | AA | 🆕 NEW in WCAG 2.2. A cognitive function test (such as remembering a password or solving a puzzle) is not required for any step in an authentication process unless that step offers at least one of: another method without such a test; a way to help complete it, such as password manager support or copy and paste; recognizing objects; or identifying non-text content the user provided. |
| 3.3.9 | Accessible Authentication (Enhanced) | AAA | 🆕 NEW in WCAG 2.2. A cognitive function test is not required for any step in an authentication process unless that step offers another method without such a test, or a way to help complete it. |

---

## Principle 4: Robust
*Content must be robust enough that it can be interpreted by a wide variety of user agents, including assistive technologies.*

### Guideline 4.1 Compatible
Maximize compatibility with current and future user agents, including assistive technologies.

4.1.1 (Parsing) was removed in WCAG 2.2. Do not report it.

| ID | Name | Level | Description |
|----|------|-------|-------------|
| 4.1.2 | Name, Role, Value | A | For all UI components, the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies. |
| 4.1.3 | Status Messages | AA | In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus. |

---

## WCAG 2.2 New Criteria Summary

The following criteria are NEW in WCAG 2.2 (not in WCAG 2.1):

| ID | Name | Level | Summary |
|----|------|-------|---------|
| 2.4.11 | Focus Not Obscured (Minimum) | AA | The focused item must not be completely hidden |
| 2.4.12 | Focus Not Obscured (Enhanced) | AAA | No part of the focused item may be hidden |
| 2.4.13 | Focus Appearance | AAA | Focus indicators must be large enough and have enough contrast |
| 2.5.7 | Dragging Movements | AA | Dragging actions need a single-pointer alternative |
| 2.5.8 | Target Size (Minimum) | AA | Interactive targets must be at least 24×24 CSS px |
| 3.2.6 | Consistent Help | A | Help mechanisms must appear consistently across pages |
| 3.3.7 | Redundant Entry | A | Don't make users re-enter information they've already provided |
| 3.3.8 | Accessible Authentication (Minimum) | AA | Authentication must not rely solely on cognitive function tests |
| 3.3.9 | Accessible Authentication (Enhanced) | AAA | Like 3.3.8, without the object and personal content exceptions |

4.1.1 (Parsing) was removed in WCAG 2.2.

---

## Level Summary

- **Level A** (most critical): 31 criteria, the minimum level of conformance
- **Level AA** (standard): 24 additional criteria, the widely adopted standard (A + AA = 55 total)
- **Level AAA** (enhanced): 31 additional criteria, the highest level of conformance

When auditing for Level AA, check all Level A and Level AA criteria.
