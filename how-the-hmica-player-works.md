(cringe asf but it works i cant write)
 
<html>
<body>
<!--StartFragment--><html><head></head><body><p></p>
<hr>
<h1>🔥 HMICA Audio Player — LEGENDARY EDITION</h1>
<blockquote>
<p>The only player brave enough to decode your sacred <code inline="">.hmica</code> files and actually <strong>play them out loud</strong> 😭🎶</p>
</blockquote>
<hr>
<h2>🧠 Overview</h2>
<p>this program is like the final boss of your homemade audio ecosystem.<br>
where the converter <strong>creates</strong> <code inline="">.hmica</code> and <code inline="">.hmica7</code>, this one <strong>brings them to life</strong>, channel by channel, sample by sample, with <em>PortAudio</em> screaming in the background going “LET’S GOOOO 🔊”.</p>
<p>it’s got Zstd decompression. it’s got RLE decoding. it’s got real-time progress display. it’s got ✨vibes✨.</p>
<hr>
<h2>⚙️ Features</h2>
<ul>
<li>
<p>🎧 <strong>Plays <code inline="">.hmica</code> &amp; <code inline="">.hmica7</code></strong> — both uncompressed and Zstd-squished formats</p>
</li>
<li>
<p>🧩 <strong>RLE decoding</strong> — reconstructs your compressed waveform like some kind of data necromancer</p>
</li>
<li>
<p>🌀 <strong>Zstd level 9000 decompression</strong> — <code inline="">.hmica7</code> unfolds like a data burrito</p>
</li>
<li>
<p>🔊 <strong>PortAudio playback</strong> — float32 samples straight to your ears</p>
</li>
<li>
<p>🕹️ <strong>Real-time progress bar</strong> — 100% unnecessary but 200% hype</p>
</li>
<li>
<p>⏹️ <strong>Press ENTER to stop playback</strong> — you control the chaos</p>
</li>
</ul>
<hr>
<h2>🪄 Dependencies</h2>
<p>make sure your system’s juiced up with the audio and compression gods:</p>
<pre><code class="language-bash">sudo apt install libportaudio2 libportaudio-dev libzstd-dev
</code></pre>
<p>or on macOS:</p>
<pre><code class="language-bash">brew install portaudio zstd
</code></pre>
<hr>
<h2>🧱 Building</h2>
<p>compile this beauty like you mean it:</p>
<pre><code class="language-bash">g++ -std=c++17 -O2 -o hmica_player player.cpp -lportaudio -lzstd -pthread
</code></pre>
<hr>
<h2>🚀 Usage</h2>
<p>you run it like:</p>
<pre><code class="language-bash">./hmica_player
</code></pre>
<p>and the terminal hits you with:</p>
<pre><code>🔥🔥🔥 HMICA AUDIO PLAYER - LEGENDARY EDITION 🔥🔥🔥
Enter HMICA/HMICA7 file path: myTrack.hmica7
</code></pre>
<p>you type your file path. it detects the format.<br>
if it’s <code inline="">.hmica7</code>, it goes 🌀 <em>Zstd decompression time!</em><br>
if it’s <code inline="">.hmica</code>, it’s like 😎 <em>raw mode, baby.</em></p>
<p>and then:<br>
🎵 it PLAYS. IN. REAL. TIME.</p>
<hr>
<h2>🧩 File Format Refresher</h2>
<h3>HMICA</h3>
<p>plain text version with RLE compression</p>
<pre><code>info{
hz=44100
c=2
sam=100000
}

C1{
0.1,0.2,0.3,4-99=0.123456
}

C2{
0.1,0.2,4-99=0.654321
}
</code></pre>
<h3>HMICA7</h3>
<p>same thing but compressed with Zstd<br>
binary chaos — don’t open in Notepad unless you like pain</p>
<hr>
<h2>💿 Playback Pipeline</h2>
<p>this program basically does:</p>
<ol>
<li>
<p>detect <code inline="">.hmica</code> or <code inline="">.hmica7</code></p>
</li>
<li>
<p>if <code inline="">.hmica7</code>, <strong>decompress</strong> using Zstd like a beast</p>
</li>
<li>
<p>parse the <strong>info block</strong> for sample rate / channels / sample count</p>
</li>
<li>
<p>parse each <code inline="">C1</code>, <code inline="">C2</code>, etc block with <strong>RLE decoding</strong></p>
</li>
<li>
<p>feed the clean float samples into <strong>PortAudio</strong></p>
</li>
<li>
<p>spawn a thread that prints real-time progress like:</p>
<pre><code>🎵 Playing... 42.0% | 13.2s / 31.5s
</code></pre>
</li>
<li>
<p>when you hit ENTER, it’s over — silence falls 😔</p>
</li>
</ol>
<hr>
<h2>🎚️ Controls</h2>
<ul>
<li>
<p><strong>ENTER</strong> → stops playback immediately</p>
</li>
<li>
<p><strong>Ctrl+C</strong> → if you really want to end it all 😭</p>
</li>
<li>
<p>the rest? just vibe</p>
</li>
</ul>
<hr>
<h2>🧠 Inside the Code (mini chaos breakdown)</h2>
<ul>
<li>
<p><code inline="">parse_info_block()</code> → reads the “info{...}” section, sets up sample rate/channels</p>
</li>
<li>
<p><code inline="">parse_channel_block()</code> → does the “oh snap, 5-100=0.5 means fill samples 5→100” move</p>
</li>
<li>
<p><code inline="">load_hmica()</code> → reads text file, parses everything</p>
</li>
<li>
<p><code inline="">load_hmica7()</code> → reads binary file, <strong>Zstd_decompress()</strong>, then parses like above</p>
</li>
<li>
<p><code inline="">audio_callback()</code> → gets called over and over to feed frames into your speakers</p>
</li>
<li>
<p><code inline="">play_audio()</code> → initializes PortAudio, starts playback, spawns the progress thread</p>
</li>
<li>
<p><code inline="">main()</code> → puts it all together and drops the mic</p>
</li>
</ul>
<hr>
<h2>📊 Example Session</h2>
<pre><code>🔥🔥🔥 HMICA AUDIO PLAYER - LEGENDARY EDITION 🔥🔥🔥
💎 SUPPORTS: HMICA (uncompressed) &amp; HMICA7 (Zstd compressed) 💎
🔊 Powered by PortAudio (UNDEFEATED) 🔊

Enter HMICA/HMICA7 file path: lo-fi.hmica7
📂 Loading HMICA7 file (compressed)...
📦 Compressed size: 188 KB
🌀 Decompressing 520 KB...
✅ HMICA7 loaded successfully!! 💚
🔍 Validating audio data...
✅ Audio data validated - contains actual samples! 🎵

🎵 ═══ NOW PLAYING ═══ 🎵
⏱️  Duration: 78.6 seconds
🎧 Channels: 2 (Stereo)
🎵 Sample rate: 44100 Hz

🎵 Playing... 38.7% | 30.4s / 78.6s
</code></pre>
<p>then you hit ENTER:</p>
<pre><code>✅ Playback stopped! 🎵
💥 HMICA PLAYER SESSION COMPLETE 💥
🎉 THANKS FOR USING YOUR CUSTOM FORMAT!! 🎉
</code></pre>
<hr>
<h2>💬 Tips n Tricks</h2>
<ul>
<li>
<p>want faster playback? lower the <code inline="">framesPerBuffer</code></p>
</li>
<li>
<p>hearing clicks or glitches? raise it instead</p>
</li>
<li>
<p>wanna <em>visualize</em> waveforms instead? hook this up to a graphics library 👀</p>
</li>
<li>
<p>oh, and maybe… <strong>save your ears</strong> — this thing outputs float audio <em>raw</em></p>
</li>
</ul>
<hr>
<h2>🏁 The Full HMICA Pipeline</h2>

Tool | Role | Libs Used | Output
-- | -- | -- | --
hmica_converter | Converts audio to HMICA/HMICA7 | mpg123, libsndfile, zstd | .hmica / .hmica7
hmica_player | Plays the sacred files | PortAudio, Zstd | sound you can feel in your soul


<hr>
<h2>💀 Final Words</h2>
<p>when you hear that first float32 sample hit your speakers,<br>
you’ll know you’ve reached <strong>audio enlightenment</strong>.</p>
<p>convert 🔄 play 🔊 repeat 💫<br>
no more <code inline="">.wav</code> nonsense, only <strong>HMICA supremacy</strong>.</p>
<hr>
<p></p></body></html><!--EndFragment-->
</body>
</html>