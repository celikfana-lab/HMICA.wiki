its cringe asf but it works ok


<html>
<body>
<!--StartFragment--><html><head></head><body><p></p>
<hr>
<h1>🎵 <strong>HMICAP / HMICAP7 AUDIO FORMAT WIKI</strong></h1>
<blockquote>
<p><em>“Pre-rendered audio supremacy — no decoding, no delay, only SPEED.”</em></p>
</blockquote>
<hr>
<h2>⚡ OVERVIEW</h2>
<p><strong>HMICAP</strong> and <strong>HMICAP7</strong> are custom binary audio formats built for <strong>instant playback</strong>, <strong>cache-line alignment</strong>, and <strong>zero parsing overhead</strong>.<br>
They’re designed for game engines, sound systems, or any project that needs raw decoded audio <strong>ready to stream directly</strong> into an audio API like PortAudio, OpenAL, or SDL.</p>
<p>Basically:<br>
🎶 Load → 🔁 Stream → 🚀 DONE.<br>
No codec init, no decode wait, no stress.</p>
<hr>
<h2>💽 FORMAT SPECIFICATION</h2>
<h3>🔹 HMICAP (Uncompressed Binary)</h3>
<p><strong>File Layout:</strong></p>
<pre><code>[Header: 32 bytes]
[Interleaved float32 PCM samples...]
</code></pre>
<h3>🔹 HMICAP7 (ZSTD Compressed Binary)</h3>
<p>Same as HMICAP, but <strong>the entire file (header + samples)</strong> is compressed using <strong>Zstandard (ZSTD)</strong> for ultra-fast decompression.</p>
<blockquote>
<p>Think: HMICAP = raw speed<br>
HMICAP7 = smaller disk footprint but still lightning quick</p>
</blockquote>
<hr>
<h2>🧠 HEADER STRUCTURE (HMICAPHeader)</h2>

Field | Type | Size | Description
-- | -- | -- | --
magic | char[8] | 8 bytes | Magic tag "HMICAP01"
sample_rate | uint32_t | 4 bytes | Audio sample rate (Hz)
channels | uint16_t | 2 bytes | Number of channels (1 = mono, 2 = stereo, etc.)
reserved1 | uint16_t | 2 bytes | Reserved for future use
total_samples | uint64_t | 8 bytes | Total samples per channel
reserved2 | uint8_t[12] | 12 bytes | Reserved for metadata, future extensions


<hr>
<h2>🧨 LEGAL (kinda)</h2>
<p>No licenses required for your own HMICAP/HMICAP7 files.<br>
But your input libs (mpg123, libsndfile, zstd) follow their respective open-source licenses.<br>
Credits to their devs for making this SPEED possible 💯</p>
<hr>
<h2>💥 FINAL WORDS</h2>
<blockquote>
<p>“HMICAP isn’t just an audio format — it’s a <strong>philosophy of overengineering</strong>.<br>
Decode once, play forever. No parsing. No delays. Just vibes.” 🎧🔥</p>
</blockquote>
<hr>
<p></p></body></html><!--EndFragment-->
</body>
</html>