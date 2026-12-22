---
Title: "SQ2: Box Office"
Description: The Bandit Yeti sent a video message. Look deep within.
Link: https://tryhackme.com/room/sq2-box-office-4npjbgdt
Topics:
  - Digital Forensics
  - File signatures
  - Linux
Tools:
  - file
  - hexedit
  - strings
  - dd
THM Difficulty: Medium
THM Estimation: 120 minutes
---
#challenge
# Challenge
By morning, the whole diner knew. Somebody had finally beaten the game, and the name on the relay was exactly the one Sheriff Hashley had always muttered about.

Then the TV over the counter cut out mid-forecast. Static, then a grin nobody in Cypher Creek needed introducing. The Bandit Yeti, broadcasting from the top of Mt. Ransommit, had a message for the five of you.

```
One careless click, and down you all fell,  
Now stuck on my mountain, and freezing as well.  
The trail to the top is a gate that I guard,  
And the key that you crave, I have hidden it hard.  
But I'm feeling quite festive, so here is your start:  
This humble little message is hiding a part.  
So look deep within, it's the game that we play.  
I'll see you up top, or not, either way.
```

Hashley had already pulled a copy off the diner's feed. She slid it across the counter.

```
He's never sent one of these before. Means you got under his fur.
```

Whatever he's hiding, it's in that tape. Find it, and you're another 100m up the mountain.

## Your Objective
- The Yeti swears his message holds the key to the climb. Find it.
- Recover his code and submit it below to earn your provision.

## Rules of Engagement
- Scope: the Yeti's video message. There's no target machine. Grab the video from Download Task Files.
- Flag format: ABC-DEFGH (three letters, a hyphen, five letters), not THM{...}
- The AttackBox works too, if you'd rather use it. Getting the video onto it is up to you.
- Press play first. He worked hard on it.
# Decoding the task
We're given a video file and a riddle. The challenge says the flag is in the video file.

# Challenge - What code was the Yeti hiding in his tape?
## Analysing the file
Download the file and check what type of file it is: `file` says that it's an MP4 base media file:
```bash
file challenge-1794812965658.mp4 
challenge-1794812965658.mp4: ISO Media, MP4 Base Media v1 [ISO 14496-12:2003]
```

Head shows the same file signature: `ftypisom`
```
root@ip-10-113-99-240:~/Downloads# xxd challenge-1794812965658.mp4 | head -n 2
00000000: 0000 0020 6674 7970 6973 6f6d 0000 0200  ... ftypisom....
00000010: 6973 6f6d 6973 6f32 6176 6331 6d70 3431  isomiso2avc1mp41

root@ip-10-113-99-240:~/Downloads# xxd challenge-1794812965658.mp4 | head -n 5
00000000: 0000 0020 6674 7970 6973 6f6d 0000 0200  ... ftypisom....
00000010: 6973 6f6d 6973 6f32 6176 6331 6d70 3431  isomiso2avc1mp41
00000020: 0000 8e41 6d6f 6f76 0000 006c 6d76 6864  ...Amoov...lmvhd
00000030: 0000 0000 0000 0000 0000 0000 0000 03e8  ................
00000040: 0000 b42b 0001 0000 0100 0000 0000 0000  ...+............

```

What the video with audio and you hear the same riddle and there is only a picture of a Yeti:

```
One careless click, and down you all fell,  
Now stuck on my mountain, and freezing as well.  
The trail to the top is a gate that I guard,  
And the key that you crave, I have hidden it hard.  
But I'm feeling quite festive, so here is your start:  
This humble little message is hiding a part.  
So look deep within, it's the game that we play.  
I'll see you up top, or not, either way.
```

## Identifying a second riddle in the video file
The riddle says that something is in the file, so let's start with `strings`. Extract all strings to a file:

```bash
strings challenge-1794812965658.mp4 > s.txt
```

The challenge is expecting a flag in the format of `ABC-DEFGH`. Grep for all the strings that have `-` in them. Coincidently, a line of text appears which looks like a riddle too:

```bash
grep - s.txt
Strike the head from the reel, sixty-four runes overwrite,
```

Edit the file with `vi` and search for the text we found. A complete riddle appears:

```txt
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

Let's break it down:
- `fangs` - tangled/mixed up.
- `when the first bytes you bend` - so the first few bytes are mixed up and not what they appear to be.
- `Strike the head from the reel, sixty-four runes overwrite` - we need to do something with the start of the file for the size of 64 bytes.
- `elf beneath wakes to greet you tonight` - most likely, `elf` refers to the linux ELF executable file.

Using `hexedit`, scroll to the bottom of the file and then scroll up till you reach to the riddle. Or search for the start of the riddle using the search option of the hex editor you are using. The idea is to find the starting position of the riddle:
```hex
00963C70   AF 0C 24 7A  FB BC 98 3B  84 BF 84 3F  8A 47 F0 C1  ..$z...;...?.G..
00963C80   8C 32 8C 5F  C7 09 C0 00  00 1D 3F 66  72 65 65 0A  .2._......?free.
00963C90   41 20 76 69  64 65 6F 20  49 20 6C 65  61 76 65 20  A video I leave
00963CA0   66 6F 72 20  74 68 65 20  66 6F 6F 6C  73 20 77 68  for the fools wh
00963CB0   6F 20 61 73  63 65 6E 64  2C 0A 62 75  74 20 66 69  o ascend,.but fi
00963CC0   6C 6D 73 20  62 65 63 6F  6D 65 20 66  61 6E 67 73  lms become fangs
00963CD0   20 77 68 65  6E 20 74 68  65 20 66 69  72 73 74 20   when the first
00963CE0   62 79 74 65  73 20 79 6F  75 20 62 65  6E 64 2E 0A  bytes you bend..
00963CF0   53 74 72 69  6B 65 20 74  68 65 20 68  65 61 64 20  Strike the head
00963D00   66 72 6F 6D  20 74 68 65  20 72 65 65  6C 2C 20 73  from the reel, s
00963D10   69 78 74 79  2D 66 6F 75  72 20 72 75  6E 65 73 20  ixty-four runes
00963D20   6F 76 65 72  77 72 69 74  65 2C 0A 61  6E 64 20 74  overwrite,.and t
00963D30   68 65 20 65  6C 66 20 62  65 6E 65 61  74 68 20 77  he elf beneath w
00963D40   61 6B 65 73  20 74 6F 20  67 72 65 65  74 20 79 6F  akes to greet yo
00963D50   75 20 74 6F  6E 69 67 68  74 2E 0A 0A  37 66 34 35  u tonight...7f45
00963D60   34 63 34 36  30 32 30 31  30 31 30 30  30 30 30 30  4c46020101000000
00963D70   30 30 30 30  30 30 30 30  30 30 30 30  30 32 30 30  0000000000000200
00963D80   33 65 30 30  30 31 30 30  30 30 30 30  31 36 33 65  3e0001000000163e
00963D90   64 36 30 30  30 30 30 30  30 30 30 30  64 65 33 64  d60000000000de3d
00963DA0   39 36 30 30  30 30 30 30  30 30 30 30  30 30 30 30  9600000000000000
00963DB0   30 30 30 30  30 30 30 30  30 30 30 30  30 30 30 30  0000000000000000
00963DC0   30 30 30 30  34 30 30 30  33 38 30 30  30 31 30 30  0000400038000100
00963DD0   30 30 30 30  30 30 30 30  30 30 30 30  0A 0A 01 00  000000000000....
---  challenge-1794812965658.mp4       --0x963C76/0x9659C6--100%---------------
```

Right after the riddle, we see bytes starting with `7f454c46`. Searching in https://en.wikipedia.org/wiki/List_of_file_signatures, we discover it is `ELF` file as we had guessed from the riddle. What do we do with it?

## Extracting and convert the 64-byte header
The `7f454c46` starts 12 bytes into that line, at offset `(0x00963D50 + C = 0x00963D5C)` (decimal `9,846,108`). To get a working Linux executable, you need to extract from that exact offset and convert the hex text back into raw binary.

```
tail -c +9846109 challenge-1794812965658.mp4  | head -c 128 | xxd -r -p > elf_header.bin
```

```bash
ls -ltra elf_header.bin 
-rwxr-xr-x 1 root root 64 Dec 21 16:37 elf_header.bin
```

```bash
xxd elf_header.bin
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
00000010: 0200 3e00 0100 0000 163e d600 0000 0000  ..>......>......
00000020: de3d 9600 0000 0000 0000 0000 0000 0000  .=..............
00000030: 0000 0000 4000 3800 0100 0000 0000 0000  ....@.8.........
```

## Overwriting the first 64 bytes of the video
```bash
cp challenge-1794812965658.mp4 patched_elf 
dd if=elf_header.bin of=patched_elf bs=1 count=64 conv=notrunc
```

```bash
file patched_elf 
patched_elf : ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header
```

## Starting the executable
```bash
chmod +x patched_elf 
./patched_elf
```

It is another game to play.  Flag format: `ABC-DEFGH` (three letters, a hyphen, five letters), not THM{...}. Both the flag and the game are confusing us. There is no way the characters can be paced in the defined position because of the walls. However, the flag is not specifically asking us to arrange them in that order. It just tells is: "Their final position must ascend from left to right". So arrange them in any position that fits as long as we get: "ABCD". I only found a single way to position them:


![[SQ2_1.png]]


![[SQ2_2.png]]

BINGO! the flag is "BC**A**-**B**GH**CD**"