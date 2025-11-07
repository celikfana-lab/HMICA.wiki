(this is cringe asf but it works 🤖)

💥 Overview

yo this ain’t your grandma’s audio decoder — this bad boy slaps mpg123, libsndfile, and zstd together like a codec fusion dance. it grabs your MP3s, WAVs, FLACs, OGGs, whatever — turns that messy raw sound into clean, float32 data and squishes it into a custom format (.hmica or .hmica7).

this is THE converter for when you want your bits to sparkle ✨ and your compression ratio to flex 💪

⚙️ Features

🎵 Universal Audio Loader: detects file type automatically. mp3? handled. wav? easy. flac? you bet.

💪 Float32 Decoding Supremacy: no crusty int16 audio. we force it. we demand it.

⚡ RLE Compression Magic: repeated samples? crushed into oblivion. compact af.

🌀 Zstd Level 19 Compression: .hmica7 mode goes brrrrr.

🧠 Error Handling & Clamping: even if your samples go feral, we cage them nicely between -1.0 and 1.0.

💚 Console Feedback That Talks Back: every line has personality. every emoji, a purpose.

🧱 Dependencies

before you flex this project, make sure you’ve got:

mpg123 (sudo apt install libmpg123-dev or brew equivalent)

libsndfile (sudo apt install libsndfile-dev)

zstd (sudo apt install libzstd-dev)

C++17 compiler or newer (we use <filesystem> so yeah modern stuff)

🧩 Building
g++ -std=c++17 -O2 -o hmica main.cpp -lmpg123 -lsndfile -lzstd


if your OS gets cranky about linking, just feed it more libs until it shuts up 😤

🚀 Usage

run it like a ritual:

./hmica


then:

🔥🔥🔥 HMICA AUDIO CONVERTER V3 - THE REAL FIX!! 🔥🔥🔥
Enter audio file path: mySong.mp3


choose your destiny:

Choose format (HMICA / HMICA7): hmica7


boom 💥 you get:

mySong.hmica7


compact, compressed, cleansed of all sins.

📦 Output Formats
🧾 HMICA

pure text format

includes metadata (sample_rate, channels, etc)

RLE compressed channel data

human-readable (if you squint hard enough)

🔥 HMICA7

binary format

Zstd level 19 compressed

same structure as HMICA but beefed up for performance

🎨 Data Format Example
info{
hz=44100
c=2
sam=1058400
}

C1{
0.000000,0.000002,0.000003,5-100=0.123456,...
}

C2{
0.000000,0.000004,7-150=0.543210,...
}


each C block = one channel.
RLE pattern like 5-100=value means “values from index 5 to 100 are all basically value.” insane compression go brrrr 💨

🧠 How It Works (but chaotic)

detect file extension like “yo, that’s .mp3 huh?”

decode with either:

mpg123 (special float force magic)

libsndfile (handles everything else)

clamp values because some files go “NaN attack”

interleave → de-interleave → compress with RLE

build .hmica text block

if you’re extra? .hmica7 with Zstd

print so many emojis that your terminal blushes

💅 Dev Tips

if you get weird garbage output: blame the encoder, not us 😤

want more compression? tweak that epsilon in compress_channel_data().

test with tiny WAVs first unless you enjoy chaos (we respect that tho).

add more formats if you dare — libsndfile doesn’t judge.

💥 Example Session (100% real vibes)
🎧 HMICA AUDIO CONVERTER V3 - THE REAL FIX!!
Enter audio file path: vibes.flac

📂 Loading audio file...
🎼 LIBSNDFILE MODE - Universal format support!! 💚
✅ AUDIO INFO: 44100Hz, 2 channels 🔥
🎨 Compressing channel 1/2...
🎨 Compressing channel 2/2...
✅ HMICA data built - 1234 KB of text 🔥
🌀 Compressing with Zstd level 19 (MAXIMUM POWER)...
📊 Compression ratio: 3.9x SHEEEESH 💯
💥 PROPERLY DECODED AUDIO CONVERSION COMPLETE 💥