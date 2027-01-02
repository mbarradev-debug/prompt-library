---
title: Extract and translate the subtitles of a folder of movies
tool: Claude Code (or Claude with the folder connected), on macOS with Homebrew
use-when: You have movies in subfolders with English subtitles embedded in the video (or in a separate .srt) and want both the original and a Spanish version as .srt files (uses the Spanish track if the video already has one; otherwise translates)
requires: Starting the session in the root folder that contains the movies
tags: [subtitles, ffmpeg, translation, movies, srt]
---

I want to extract and translate the subtitles of the movies in this folder. I am in the root folder and each movie is inside some subfolder. I work on macOS.

## 1. Check the tools
Check whether ffmpeg and ffprobe are installed (ffprobe comes with ffmpeg). If they are missing, install them with `brew install ffmpeg`. If you later need any other tool, tell me which one and what it is for before installing it with brew.

## 2. Find the movies
Go through every subfolder looking for videos (.mkv, .mp4, .m4v, .avi, .mov). Ignore sample or trailer files (those with "sample" or "trailer" in the name or smaller than 200 MB). Show me the list of movies you found before going on.

## 3. Find each movie's subtitle
- If the folder already has an English .srt, use it and do not extract anything.
- If not, check with ffprobe which subtitle tracks are embedded in the video (language, format and whether it is "forced").
- Pick the complete English track: not the "forced" one (it only covers isolated lines) and, if there are two, the regular one before the SDH one (which describes sounds for deaf viewers).
- If the track is text-based (subrip, ass, mov_text), extract it with ffmpeg to .srt.
- If the track is image-based (hdmv_pgs_subtitle or dvd_subtitle), it cannot be converted straight to text: tell me and suggest a way to read it with OCR before doing anything.
- Also check whether there are already Spanish subtitles, in a separate .srt or an embedded track. Apply the same criteria: complete, not "forced", and the regular one before the SDH one. If there are several, prefer Latin American Spanish over European Spanish.
- If the video has no English subtitles, note it. If it has Spanish ones, still save the `.es.srt`; if it has neither, move on to the next movie.

## 4. Save the original untouched
Save the extracted subtitle in the same folder as the video, with the video's name ending in `.en.srt` (for example, `Movie.en.srt`). This is the raw version: do not fix or change the text or timestamps.

Only cleanup allowed, whenever you extract a track (English or Spanish): remove the font, size and blanket bold tags that ffmpeg adds when converting to .srt (for example, `<font face="Trebuchet MS" size="45"><b>`), because some players show them as text. Keep italics (`<i>`), positions (`{\an8}`) and all the text, and check that the number of subtitles is the same before and after.

## 5. Get the Spanish version
The result is `Movie.es.srt`, in the same folder as the video.

**If there are already Spanish subtitles, use them and do not translate.** Extract the track to `.es.srt` (or copy the existing .srt under that name) without changing the text or timestamps, with the same tag cleanup as in step 4. It is normal for it not to have the same number of subtitles as the `.en.srt`. If the track is image-based, tell me before choosing between OCR and translating. If there is only European Spanish, use it and say so in the summary.

**If there are none, translate** from the `.en.srt`, following these rules:
- Keep the numbering, timestamps and line breaks the same. Translate only the text.
- Translate naturally, not literally, into neutral Latin American Spanish. Adapt idioms, jokes and swearing, and keep each character's tone.
- At most 2 lines per subtitle and about 42 characters per line. If a line gets too long, shorten it without losing the meaning.
- Always use the same names, nicknames and terms, and the same form of address (tú or usted) between characters throughout the movie.
- Leave tags such as `<i>` or `{\an8}` where they are.
- If the file is long, translate it in parts without skipping any subtitle and, at the end, check that the `.es.srt` has exactly the same subtitles as the `.en.srt`.

## 6. General rules
- Never modify or delete the videos.
- Only exception to the previous rule: always remove the audio tracks that are not in the work's original language (for example, for anime keep only the Japanese one). Do it with ffmpeg without re-encoding (`-c copy`), keeping the video, subtitles and chapters, in a temporary file that replaces the video only after checking that it came out right. If there is no track in the original language or you cannot identify it with certainty, do not remove anything and tell me.
- If a `.es.srt` already exists, do not overwrite it: ask me first.
- Process one movie at a time.

## 7. Final summary
End with a table showing, for each movie, where the subtitle came from (.srt file or embedded track), whether the Spanish was extracted or translated, and any problem that came up.
