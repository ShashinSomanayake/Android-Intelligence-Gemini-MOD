<h1 align="center">🤖 Android Intelligence (Gemini MOD)</h1>

<p align="center">
A powerful floating AI assistant for Android built entirely with <b>Tasker</b>, bringing 
<b>Google Gemini AI</b> directly into any app.
</p>

<p align="center">
Instantly <b>proofread, rewrite, summarize, or transform text</b> without leaving your current screen.
</p>

<hr>

<h2>📖 Description</h2>

<p>
<b>Android Intelligence (AiMenu)</b> is a Tasker automation project that creates an 
<b>always-available AI writing companion</b> for your Android device.
</p>

<p>
It appears as a beautifully animated, semi-transparent floating menu that can be summoned 
over <b>any application</b>. Simply paste or type your text, choose an action, and 
Gemini instantly processes it.
</p>

<p>
The interface features a sleek dark theme, smooth animations, glowing borders, and a 
modern material-design glass UI.
</p>

<p>
All processing is performed through the official <b>Google Gemini API</b>.  
You provide your own API key, ensuring <b>full privacy and control</b>.
</p>

<hr>

<h2>✨ AI Actions</h2>

<p>The menu provides multiple intelligent text tools:</p>

<ul>
<li><b>Proofread</b> – fix spelling, grammar, and punctuation</li>
<li><b>Rewrite</b> – improve clarity and structure</li>
<li><b>Change Tone</b> – friendly, professional, or concise</li>
<li><b>Summarize</b> – short summary of key ideas</li>
<li><b>Extract Key Points</b> – identify important information</li>
<li><b>Convert to Table</b> – organize text into structured tables</li>
<li><b>Create Bullet List</b> – convert paragraphs into lists</li>
</ul>

<p>
Each response includes quick action buttons:
</p>

<ul>
<li>🔊 <b>Say</b> – reads the response aloud using Text-to-Speech</li>
<li>📋 <b>Copy</b> – instantly copies the output to clipboard</li>
</ul>

<hr>

<h2>⚙️ How It Works</h2>

<p>The system is powered entirely by Tasker automation.</p>

<ul>
<li><b>WebView Scene</b> – displays the floating AI interface</li>
<li><b>JavaScript</b> – captures user actions and sends commands to Tasker</li>
<li><b>Tasker Tasks</b> – construct API requests and manage responses</li>
<li><b>JSON Storage</b> – stores conversation history</li>
<li><b>Gemini API</b> – processes prompts and generates responses</li>
</ul>

<p>
Conversation history is preserved so you can have <b>continuous AI chats</b>.
</p>

<hr>

<h2>✨ Features</h2>

<ul>
<li>🧠 <b>Floating AI menu</b> accessible from any app</li>
<li>⚡ <b>Gemini API integration</b> (gemini-pro / gemini-2.5-flash-lite)</li>
<li>💬 <b>Continuous conversation</b> with persistent history</li>
<li>📝 <b>Multiple AI writing tools</b></li>
<li>🔊 <b>Text-to-Speech responses</b></li>
<li>📋 <b>One-tap copy to clipboard</b></li>
<li>📜 <b>Conversation log viewer</b></li>
<li>🎨 <b>Sleek material-design dark UI</b></li>
<li>⚙️ <b>Fully customizable prompts and interface</b></li>
</ul>

<hr>

<h2>📋 Requirements</h2>

<ul>
<li><b>Tasker</b> (latest version recommended)</li>
<li><b>Google Gemini API key</b> from Google AI Studio</li>
<li><b>Android 7.0+</b></li>
</ul>

<p>
Tasker Download:  
<a href="https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm">Google Play</a>
</p>

<p>
Get Gemini API key:  
<a href="https://aistudio.google.com/">Google AI Studio</a>
</p>

<hr>

<h2>🔧 Installation</h2>

<h3>1️⃣ Import the Project</h3>

<ol>
<li>Copy the provided XML file.</li>
<li>Open Tasker.</li>
<li>Long-press the <b>Home</b> icon.</li>
<li>Select <b>Import Project</b>.</li>
<li>Paste the XML.</li>
</ol>

<h3>2️⃣ Setup API Key</h3>

<ol>
<li>Open the <b>Tasks</b> tab.</li>
<li>Run the task <b>Setup API Key</b>.</li>
<li>Enter your Gemini API key when prompted.</li>
</ol>

<p>
The key will be stored in the variable:
</p>

<pre><code>%api</code></pre>

<h3>3️⃣ Grant Permissions</h3>

<ul>
<li><b>Display over other apps</b> (required for floating overlay)</li>
<li><b>Text-to-Speech permission</b> (for Say feature)</li>
</ul>

<h3>4️⃣ Test the Menu</h3>

<p>
Run the task <b>Start AIMenu</b> to launch the floating assistant.
</p>

<hr>

<h2>🎯 Usage</h2>

<h3>Launching the Menu</h3>

<ul>
<li>Run the task <b>Start AIMenu</b> manually</li>
<li>Assign it to a widget, quick tile, or gesture</li>
</ul>

<p>The menu will slide from the top of the screen.</p>

<h3>Using AI Tools</h3>

<ol>
<li>Enter or paste text</li>
<li>Select an action button</li>
<li>Wait for Gemini response</li>
<li>Copy or listen to the output</li>
</ol>

<h3>Continuing a Conversation</h3>

<p>
The system remembers previous messages automatically.
</p>

<p>
To reset conversation:
</p>

<pre><code>Run task: Clear Old Chat</code></pre>

<hr>

<h2>⚙️ Customization</h2>

<h3>Adding New AI Actions</h3>

<ol>
<li>Open scene <b>USDS's Gemini MOD</b></li>
<li>Edit the WebView HTML</li>
<li>Add a new button inside <code>menu__actions</code></li>
<li>Use:</li>
</ol>

<pre><code>
launchTask('Your custom prompt')
</code></pre>

<h3>Changing AI Model</h3>

<p>
Edit the task <b>Gemini Continuous Chat</b> and modify the API endpoint:
</p>

<pre><code>
models/gemini-pro
models/gemini-2.5-flash-lite
</code></pre>

<h3>Modifying UI</h3>

<p>
The entire interface is inside the WebView HTML/CSS.
</p>

<p>
Edit the scene and change colors, animations, or layout directly in the CSS.
</p>

<hr>

<h2>🧠 System Workflow</h2>

<ol>
<li>User clicks an action button</li>
<li>JavaScript captures the prompt</li>
<li>Tasker receives the request via <b>linkclickTask</b></li>
<li>The task builds a JSON request</li>
<li>The Gemini API processes the prompt</li>
<li>Response is parsed and displayed</li>
<li>Conversation history is saved locally</li>
</ol>

<hr>

<h2>❓ Troubleshooting</h2>

<table>
<tr>
<th>Problem</th>
<th>Solution</th>
</tr>

<tr>
<td>Menu does not appear</td>
<td>Enable "Display over other apps" permission</td>
</tr>

<tr>
<td>No response from Gemini</td>
<td>Verify your API key</td>
</tr>

<tr>
<td>Old chat popup appears</td>
<td>Choose Continue or Delete</td>
</tr>

<tr>
<td>Response area empty</td>
<td>Check WebView polling and %RETURN variable</td>
</tr>

<tr>
<td>Buttons not working</td>
<td>Disable Tasker Beginner Mode</td>
</tr>

</table>

<hr>

<h2>📜 License</h2>

<p>
Licensed under the <b>MIT License</b>.
</p>

<p>
You may use, modify, and distribute this project freely with attribution.
</p>

<hr>

<h2>🙏 Credits</h2>

<ul>
<li><b>Original Scene</b>: USDS</li>
<li><b>Tasker Community</b> contributions</li>
<li><b>Icons</b>: Font Awesome</li>
<li><b>AI Engine</b>: Google Gemini</li>
<li><b>Optional Plugin</b>: Tasker Gemini Plugin by Meinside</li>
</ul>

<hr>

<h2>🚀 Contributing</h2>

<p>
Pull requests and feature suggestions are welcome!
</p>

<p>
Open an issue or submit improvements on GitHub.
</p>

<hr>

<h2 align="center">🤖 Turn your Android into an AI powerhouse</h2>
<p align="center"><b>Android Intelligence (Gemini MOD)</b></p>
