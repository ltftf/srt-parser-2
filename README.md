# srt-parser-2

A lightweight, forgiving SRT subtitle parser for JavaScript and TypeScript. Converts `.srt` text to an array of objects and back — including files with non-standard timestamps.

Works in both **Node.js** and **browsers** (pure text processing, no runtime dependencies for the library API).

This is a fork of [`srt-parser-2`](https://github.com/1c7/srt-parser-2).

## What's changed in this fork

- Removed the unnecessary class instantiation
- The `Line` object is renamed to `Dialogue`
- Text is parsed as an array of strings (by line) instead of a single string with `\n` characters (the `text` property is renamed to `lines`)
- Handles the obsolete `\r` line breaks
- Any spaces following the dialogue counter are ignored
- If there are coordinates (X1:… X2:… Y1:… Y2:…) or anything else following the timestamp, it is ignored
- Extra spaces around `-->` are ignored
- Position specified with a `{\an?}` or `{\a??}` tag is parsed (added an optional `position` property)
- Empty lines are ignored and any side spaces are stripped but can be preserved optionally


## Install

```bash
npm install @ltftf/srt-parser-2
# or
yarn add @ltftf/srt-parser-2
# or
pnpm add @ltftf/srt-parser-2
```

## Usage

```js
import { fromSrt, toSrt } from "@ltftf/srt-parser-2";

const srt = `
1
00:00:11,544 --> 00:00:12,682
Hello
`;

// Parse SRT string to array
const parsed = fromSrt(srt);
console.log(parsed);
// [
//   {
//     id: '1',
//     startTime: '00:00:11,544',
//     startSeconds: 11.544,
//     endTime: '00:00:12,682',
//     endSeconds: 12.682,
//     lines: [ 'Hello' ],
//     position: undefined
//   }
// ]

// Convert array back to SRT string (uses CRLF line endings)
console.log(toSrt(parsed));
// 1
// 00:00:11,544 --> 00:00:12,682
// Hello
```

### More examples

Positioned dialogue:

```
1
00:00:11,544 --> 00:00:12,682
{\an8}top text
```

becomes

```js
[{
    id: "1",
    startTime: "00:00:11,544",
    startSeconds: 11.544,
    endTime: "00:00:12,682",
    endSeconds: 12.682,
    text: [ "top text" ],
    position: 8,
}]
```

The obsolete `\a` tags are supported, too:

```
1
00:00:11,544 --> 00:00:12,682
{\a6}top text
```

becomes

```js
[{
    id: '1',
    startTime: '00:00:11,544',
    startSeconds: 11.544,
    endTime: '00:00:12,682',
    endSeconds: 12.682,
    lines: [ 'top text' ],
    position: 8
}]
```

Empty lines and any side spaces are stripped:

```
1
00:00:11,544 --> 00:00:12,682
     First line

Third line
```

becomes

```js
[{
    id: '1',
    startTime: '00:00:11,544',
    startSeconds: 11.544,
    endTime: '00:00:12,682',
    endSeconds: 12.682,
    lines: [ 'First line', 'Third line' ],
    position: undefined
}]
```

Preserve empty lines `fromSrt(srt, true)`:

```js
[{
    id: '1',
    startTime: '00:00:11,544',
    startSeconds: 11.544,
    endTime: '00:00:12,682',
    endSeconds: 12.682,
    lines: [ 'First line', '', 'Third line' ],
    position: undefined
}]
```

Preserve only side spaces `fromSrt(srt, false, true)`:

```js
[{
    id: '1',
    startTime: '00:00:11,544',
    startSeconds: 11.544,
    endTime: '00:00:12,682',
    endSeconds: 12.682,
    lines: [ '     First line', 'Third line   ' ],
    position: undefined
}]
```

Preserve both `fromSrt(srt, true, true)`:

```
1
00:00:11,544 --> 00:00:12,682
     First line

Third line


2
00:00:13,000 --> 00:00:13,500
Hi
```

```js
[{
   id: '1',
   startTime: '00:00:11,544',
   startSeconds: 11.544,
   endTime: '00:00:12,682',
   endSeconds: 12.682,
   lines: [ '     First line', '', 'Third line   ' ],
   position: undefined
 },
 {
   id: '2',
   startTime: '00:00:13,000',
   startSeconds: 13,
   endTime: '00:00:13,500',
   endSeconds: 13.5,
   lines: [ 'Hi' ],
   position: undefined
}]
```

## API

| Function | Description |
| --- | --- |
| `fromSrt(data: string, preserveEmptyLines?: boolean, preserveSideSpaces?: boolean): Dialogue[]` | Parses an SRT string into an array of subtitle cues. Handles comma and dot millisecond separators, `CRLF`/`CR`/`LF` line endings, trailing spaces on cue/time lines, and leading UTF-8 BOM. |
| `toSrt(data: Dialogue[]): string` | Serializes subtitle cues back into an SRT string. |

## Why `srt-parser-2`?

Most SRT parsers ([`subtitles-parser`](https://www.npmjs.com/package/subtitles-parser), [`subtitles-parser-vtt`](https://www.npmjs.com/package/subtitles-parser-vtt), [`subtitle`](https://www.npmjs.com/package/subtitle), [`srt`](https://www.npmjs.com/package/srt)) work great on strictly formatted timestamps like `00:00:11,544`.

In real-world subtitle files, you often run into slightly malformed timestamps:

| Input | Other parsers | `srt-parser-2` | Normalized output |
| --- | --- | --- | --- |
| `00:00:01,544` | Yes | Yes | `00:00:01,544` |
| `00:00:01.544` | Some | Yes | `00:00:01,544` |
| `00:00:01.54` | Some | Yes | `00:00:01,540` |
| `00:00:00.3333` | No | Yes | `00:00:00,333` |
| `00:00:00.3` | No | Yes | `00:00:00,300` |
| `1:2:3.4` | No | Yes | `01:02:03,400` |

Normalization rules:

1. Hours, minutes, and seconds are left-padded with `0` to 2 digits (or truncated to the first 2 digits if longer).
2. Milliseconds are right-padded with `0` to 3 digits (or truncated to the first 3 digits if longer).
3. `.` separators are converted to standard `,` separators.
4. Leading UTF-8 BOM (`\uFEFF`) is stripped automatically when parsing.
5. `toSrt()` normalizes all line endings inside cue text to `\r\n`.

## License

[MIT](./LICENSE)
