# RegEx Cheatsheet



## Example RegExs
### Select YouTube transcription time codes for removal
[regex101: Remove YouTube Time Codes from Transcript](https://regex101.com/r/vfuQyV/2)

> transcript text transcript text
> 2:00:47
> 2 hours, 47 seconds
> transcript text transcript text
> 2:12:44
> 2 hours, 12 minutes, 44 seconds
> transcript text transcript text

```regex
\n(\d{1,2}:)?(\d{1,2}:)(\d{1,2})\n?(\d{1,2} hours?,? ?)?(\d{1,2} minutes?,? ?)?(\d{1,2} seconds?)?\n
```