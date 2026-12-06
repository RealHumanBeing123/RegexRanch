# RegexRanch

An offline regular expression (regex) tester and explainer, in the same style as Archive Atlas. The HTML file is all that you need.

A regular expression is a short pattern for finding text, like "a digit, then a dash, then three letters". They are powerful but hard to read. Type a pattern, paste some text, and RegexRanch shows every match lit up and explains the pattern in plain English. Nothing is sent anywhere: the page makes no network requests.

What it does:
- Live highlighting: every match is coloured in a copy of your text, with alternating colours so neighbouring matches are easy to tell apart.
- A table of matches: the matched text, its line and column, and the text each capture group picked up (numbered and named).
- "What does my pattern mean?": breaks the pattern into parts and describes each one, including groups, choices (a|b), repeats (+, *, {2,5}, lazy ones), character sets, anchors, backreferences, lookahead and lookbehind.
- Flags as tick boxes with plain labels: find all matches, ignore case, per-line ^ and $, dot matches line breaks, full Unicode.
- Replace: try a replacement with `$1`, `$<name>` and `$&` and see the result.
- Use it in code: the same pattern as JavaScript, Python (named groups and flags converted) and `grep -P`, each with a Copy button.
- 16 ready-made examples (emails, links, dates with named parts, times, phone numbers, IP addresses, hex colours, repeated words, HTML tags, quoted text, key=value pairs, Markdown links, a password check, and more) and a cheat sheet.
- Friendly error messages when the pattern isn't valid.
- Protection from slow patterns: matching runs in the background and is stopped after about a second, so a pattern like `(a+)+` can't freeze your browser. It says so when that happens.

Notes:
- It uses JavaScript's regular expressions, which your browser runs. The basics match Python, Java, PHP and grep, but some details differ (the page notes the main ones).
- It shows up to 1000 matches.
- I tested the examples, the matching (against JavaScript's own `matchAll`), the explanation parser on about 30 tricky patterns, the Python snippet (by running it), and the page in a browser in light, dark and phone widths.

Just open `RegexRanch.html` in any browser. It works with no internet connection.

<img width="840" height="975" alt="RR" src="https://github.com/user-attachments/assets/5960f846-f551-4900-9a58-0f4dbb1f3bd1" />
