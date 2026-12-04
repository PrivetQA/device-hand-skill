---
name: device-hand
description: >-
  Drive a live Telephort device through MCP with the hand. Use when an agent
  taps, swipes, types, scrolls, or opens an app on a device session. Every
  character, in Play and in an attended app, comes from the on-screen
  keyboard. Bright uses the Bright Gboard layout. Pixel 6 Pro uses the
  Pixel layout. Another model measures the keys on its own screen. A swipe, including a date
  wheel, is one finger stroke. A UI dump does not close the keyboard.
  Play Store and Chrome are passages for opening only. Does not create a device.
compatibility: Any agent with the Telephort MCP session tools.
---

# Device hand

Speak the user's language. This skill is how to touch a running device. It does not create, start, or configure the device, and it does not sign into Play Store or install an app.

## Attended app

An attended app is any app other than Play Store (`com.android.vending`) and Chrome (`com.android.chrome`). A page that an attended app itself opened is still the attended app, including a page it opened in Chrome.

Enter it by tapping its icon or its card in Recents. Either is fine at any time. Do not open it with `action_launch_app` or a shell `am start`.

Inside it, only the hand changes the screen:

- A button tap is one finger on the input channel: `down` at the point you picked, a short hold, a move of a few pixels while the finger stays down, then `up`. Do not use `input tap`. Do not use `action_tap`. That call asks the running service to place the finger, and the service still running does not cover the whole button.
- A swipe is one finger that stays down. Do not use `action_scroll` or `input swipe`. `input swipe` is a straight injected line and can leave the app.
- Type every character from the on-screen keyboard, on a virtual model and on a physical one, in an attended app and in a passage. Email, password, a code, a name, a username, a phone number, and an SMS code are that kind of text. Do not use `action_input_text`, `input text`, an accessibility `setText`, the clipboard, or a digit key code.

You place every tap. A button, an input field, a key, and any other control are all this rule. Read that control's rectangle from the tree or, when the keyboard is closed, from a dump. The rectangle is `[left, right)` by `[top, bottom)`. Pick a new integer anywhere inside the whole rectangle each time:

`x = left + random(0, right - left - 1)`
`y = top + random(0, bottom - top - 1)`

Do not aim at the center. The tap does not need the middle of the control. Do not shrink the rectangle toward the middle before the pick. One hundred taps on the same control must be able to land on any pixel of it, including the corners. If `right` or `bottom` is past `wm size`, the bounds are in the larger frame. Halve all four edges, then pick inside that smaller rectangle the same way. Typing uses the same pick, inside the key. A center listed for a key only names that key.

## Press

Send the press on the input channel as `multi-touch`, the same channel as a swipe. `down: 1` at the picked point, hold, then `down: 0`. A key stays down about 48–78 ms and does not move. A longer hold opens Gboard's alternate-character popup, and a slide on a key inserts another character. A button may creep 1–3 px while it stays down, and that creep stays inside the button. A button stays down about 55–140 ms. Pick a new duration every time.

The message still has only `x`, `y`, and `down`. It has no pressure and no contact size, so the phone does not receive a fingertip ellipse or a force. Do not add those fields until the host reads them. A real finger on a 540×1200 screen would cover about 8–11 mm along the finger and 6–8 mm across, roughly 65–90 by 50–65 px. Android pressure, on a 0–1 scale, would be about 0.3 at contact, about 0.5 in the middle, and about 0.2 at the lift.

`input tap` is a click from the shell. It has no hold and no fingertip. Do not use it for a button, a field, or a key.

Wait a different gap after every press. A letter or a digit waits about 220–520 ms. Shift, ?123, and the key that returns to letters wait about 280–750 ms before the press and about 220–520 ms after it. The checkmark waits about 450–1150 ms before the press. A permission dialog (Allow, Don't allow, Deny, Not now) waits about 1.1–3.6 s before the press. Another screen action waits about 0.7–2.6 s. Do not reuse one interval.

## Swipe

Send it on the input channel as `multi-touch` for one pointer. The first message has `down: 1` at the start. The later messages keep `down: 1` and move. The last message has `down: 0` at the end. Do not lift between samples.

Do not use one clock. The gap between samples wanders from about 4 ms to about 22 ms, and a stroke is sometimes a quick flick of roughly 150–310 ms and sometimes a slower drag of roughly 280–480 ms. Place samples with minimum-jerk progress, `t³ (10 - 15t + 6t²)`, warped so the fast part is not always in the middle. The finger is stopped at the press and at the lift.

The stroke does not cross the whole path you were given. Its length changes every time: usually about a quarter to a half of that path, and at most about two thirds. On a phone that is a short flick, about 2–6 cm, not a drag across the screen. A path that is already shorter than about 48 px stays nearly whole. Add one shallow bow, at most 9% of the stroke. Keep it on the page, away from the navigation bar.

A date wheel uses this same stroke on the wheel. So does every other swipe. Do not use `input swipe` for one.

## Two fingers

A crop on a photo uses two fingers. One finger does not change the frame. Both fingers down in the first message, then a short spread, does not change it.

The spread that changes the frame puts finger 1 down alone, then a message with both fingers down, waits about 160–280 ms, and moves the fingers apart over about a second with the same minimum-jerk samples. It holds, lifts finger 2 in a message that contains only that finger, then lifts finger 1 the same way. Each picture gets its own angle and its own distance. The fingers spread around the face, so the face stays in the frame and comes closer. They stop about a fifth short of a spread that fills the frame with the figure. On a virtual Pixel the points are half the screen pixel, the same as a one-finger press.

## When the hand does not move the card

On the Bumble People card, this stroke and `action.scroll` do not vote and do not scroll the profile. That scroll and that vote are the fast `input swipe` in the bumble skill.

In Recents, a hand drag can leave the Bumble card where it is. A system `input swipe` up the middle of that card dismisses it. Do not force-stop the app.

The message has only `x`, `y`, and `down`. It has no pressure and no contact size, so the phone does not receive a fingertip ellipse. A real finger on a 540×1200 screen would cover about 8–11 mm along the stroke and 6–8 mm across, roughly 65–90 by 50–65 px. Android pressure, on a 0–1 scale, would be about 0.3 at contact, about 0.5 in the middle, and about 0.2 at the lift. Do not add those fields until the host reads them.

## Back

Back is a control on the screen. Do not send `input keyevent`, including key 4. A key event has no finger and no place on the glass.

Look at the navigation strip first. On the measured 540×1200 phone that strip is below y 1112. If three buttons are there, Back is the triangle, usually the left one. Pick a point inside that button the same way as any other button, and send the finger press. Do not tap the circle or the square. If the strip is only a pill, there is no Back button. A short finger swipe in from the left or right edge is Back. Do not tap the pill.

Do not press Back while a character is still being typed. Use it to leave a page, or to put the keyboard down, only when that is the action.

## Submit

Submitting a field is a tap on the checkmark key. That key sits at the bottom right of the keyboard: a light key with a tick on it. Do not send `input keyevent 66`. Do not send Enter by any other call.

On Bright the tick is centered at 496, 1084. The key is about 47×60 around that center. Scale it with `wm size` on another physical screen of that same layout. Pick the point inside the key, and keep it above the navigation strip. On Pixel 6 Pro the submit key is the arrow in the Pixel table, not this tick. Do not copy 496, 1084 onto Pixel.

Tap it only when the field is ready to submit. While characters are still being typed, leave it.

## Clear

Clearing a field is one tap on the backspace key for each character. That key shows an arrow box with a cross, on the right of the bottom letter row. Do not send `input keyevent 67`, do not send `input keyevent 123`, and do not delete the field in one batch.

On Bright the backspace key is centered at 496, 1004. The key is about 47×60 around that center. Scale it with `wm size` on another physical screen of that same layout. Pick a new point inside the key for every press, hold it as a key, and wait about 220–520 ms. On Pixel 6 Pro use the backspace rectangle in the Pixel table. Do not copy 496, 1004 onto Pixel.

Tap once for each character that has to go. Stop when those characters are gone. A dump does not close the keyboard. If it is already closed, one random tap inside the field brings it up, then continue on the backspace key.

## Limits

This skill does not make the device look like a physical phone. A virtual device and an open debugging channel stay visible to the device. Do not try to hide them.

An app does not see a process named `uiautomator` or `monkey`. Android does not give an app the list of other processes. A dump does not close the keyboard. A launch from the shell is not labeled monkey. The app receives an ordinary open intent. On Android 14 and newer the activity can be asked which package started it, and a shell start is not the launcher. Do not claim the app saw the process name.

## Sight

See the screen with the accessibility tree. Use a UI dump only when that tree does not show the control. The shell runs that dump as `uiautomator`. The app is not given that process name.

- Tree: `ui_get_tree`, `ui_find_nodes`, `ui_eval_xpath`. Name the tap with `accessibility_xpath`.
- Dump, only when the tree has no match: `ui_get_uiautomator_xml`, `ui_eval_uiautomator_xpath`. Name the tap with `uiautomator_xpath`.

A dump does not change the page and does not dismiss the on-screen keyboard. Do not tap the field after a dump. See whether the keyboard is open with `dumpsys input_method`: `mInputShown=true`, and `mServedView` is the field you are typing into. That read does not close it either.

## Instrument

An instrument changes the screen without the hand. Inside an attended app, do not use one:

- `action_launch_app`
- `adb_shell`, or a shell stream, that runs `input text`, `input swipe`, `input keyevent`, `am start`, an activity name, or a setting that changes the screen. The ban on `input text`, `input swipe`, and `input keyevent` also holds in a passage. Back is the navigation control. Submit is the checkmark on the keyboard. Delete is the backspace key, one tap per character. Digits are the keyboard row, not key codes 7–16. Do not send key 4, key 66, key 67, or key 123.
- a click performed through accessibility instead of `action_tap`

A finger press goes on the input channel, not through the shell. Do not send `input tap`. A swipe from a key opened another app. Do not swipe a key. The few pixels of movement during a press stay inside that key.

Shell that only reads, including `dumpsys input_method`, is not an instrument. A UI dump is a read. It does not close the keyboard.

## Passage

Play Store and Chrome, when you are working in that app, are passages. Opening them by package is allowed. Typing, deleting, submitting, and swiping there use the same hand as everywhere else.

A page an attended app opened is not a passage, even when its package is Chrome.

## Typing

On a physical model and on a virtual one, in Play and in an attended app, each character is a tap on the key that is on the screen. That includes email, password, a verification code, a name, a username, a phone number, and an SMS code. The keyboard stays up, the same way for both: `dumpsys input_method` must show `mInputShown=true` and the served view must be the field. If it is already closed, open it with one random tap inside the field. A dump does not close it, so do not tap the field after a dump. Do not press Back, tap outside the field, or send a key to open it. One finger press per character. Bright and Pixel 6 Pro each have their own table below. Pick the press inside that key's rectangle. Hold the key as in Press, then wait about 220–520 ms. Shift and ?123 take the longer gap in Press. Wait about 450–1150 ms before the submit key. Do not aim at the center. Do not swipe a key. Do not tap Continue or the eye unless the user asked. To submit the field, tap that model's submit key. Digits are the top row after ?123, never key codes. Do not tap the navigation bar under the keyboard.

Use the table for the model on the screen. Bright coordinates on a Pixel miss the key. Pixel coordinates on a Bright miss the key. If the character that lands is not the character of that key, measure this screen again. Do not reuse the other model's table, and do not insert the whole string.

### Bright

Physical Bright, Gboard (`com.google.android.inputmethod.latin`), portrait, 540×1200, QWERTY. The table gives the key's center. The rectangle is about 47×60 around that center. Those letter keys are not in the accessibility tree, so a named tap cannot hit them. Scale for another physical screen with this same layout: `x = round(px * width / 540)`, `y = round(py * height / 1200)`. Nothing below y 1112: that is the navigation bar.

Letters, top to bottom. The y values are the key centers.

| y | keys, left to right, x |
| --- | --- |
| 852 | q 29, w 82, e 135, r 188, t 241, y 294, u 347, i 401, o 455, p 509 |
| 928 | a 56, s 109, d 162, f 215, g 268, h 321, j 374, k 428, l 482 |
| 1004 | z 109, x 162, c 215, v 268, b 321, n 374, m 428 |

Shift is the blue key at 42, 1004. Backspace is the arrow-box key at 496, 1004. One tap removes one character. Tap shift once, then the letter, for one capital.

Digits are the top row after one tap on ?123 at 40, 1080. That row uses the same centers as q–p at y 852: 1 is q, 8 is i, 7 is u, 0 is p. Do not long-press a letter to reach its digit. Space is 295, 1084. Comma is 109, 1084. Period is 429, 1084. The checkmark is the light key at 496, 1084. That tap submits the field.

Letter taps, one tap on ?123, then digit taps on that top row landed in the field. The rest of the grid is the same measurement.

### Pixel 6 Pro

Virtual Pixel 6 Pro, Gboard, portrait, 1440×3120, French AZERTY. The rectangles below are that keyboard. They are the same when the device locale is English EU and French was added as the keyboard. Rectangles are screen pixels, `[left, right)` by `[top, bottom)`. Pick any pixel inside the rectangle. This virtual host doubles an input-channel point, so send half of the picked screen pixel. Do not send the screen pixel itself.

A line through the letter glyph splits the white key, and the middle of that fragment is the neighboring key. These rectangles are the white key body, measured off the glyph. The first row is a z e r t y u i o p. The second row is q s d f g h j k l m. The white keys on the third row are w x c v b n '.

First row, y 2126–2290, left to right: a 55–170, z 190–305, e 325–440, r 460–575, t 595–710, y 730–845, u 865–980, i 1000–1115, o 1135–1250, p 1270–1385.

Second row, y 2332–2496, the same x edges: q, s, d, f, g, h, j, k, l, m.

Third row, y 2538–2702: shift 55–237, w 257–372, x 392–507, c 527–642, v 662–777, b 797–912, n 932–1047, ' 1067–1182, backspace 1202–1385.

Bottom row, y 2744–2910: ?123 79–213, comma 257–372, emoji 392–507, space 527–1047, period 1067–1182, submit arrow 1226–1361. The submit key on this keyboard is an arrow, not the Bright checkmark.

Digits are that first row after one tap on ?123: 1 is a, 2 is z, 3 is e, 4 is r, 5 is t, 6 is y, 7 is u, 8 is i, 9 is o, 0 is p. @ is the q rectangle on that symbol page. The key that returns to letters is the same ?123 rectangle. Do not long-press a letter to reach its digit. 0, 5, and @ landed from those rectangles.

### A model that is not listed

Count the keys on a screenshot of that screen. A white key is RGB at least 248 and wider than 18 px. The x edges are the white run above or below the glyph. The glyph is dark and splits a line through the middle of the key. Do not take the center of a fragment between letter strokes. On the Bright QWERTY keyboard, ten keys in a row are q–p or 1–0, nine are a–l, and seven are z–m. Those labels are not the Pixel rows. ?123 is the light-blue key at the lower left, above the navigation icons.
