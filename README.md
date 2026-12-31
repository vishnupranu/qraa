# qraa
QR Code AI
Open-source QR code and barcode scanning, from the team behind qrcode-ai.com.

QR Code & Barcode Scanner is one Rust engine that reads QR codes and barcodes in images and camera frames. It runs on your device: the image is not uploaded. You get back each code's format, its exact text and, when the format allows it, its position.

Source · Get started · Examples · Guide · Releases · Try it in your browser

The scanner in your language: Français · Deutsch · Español · Português (Brasil) · Italiano · Bahasa Indonesia · 日本語 · 한국어 · 简体中文 · Русский · العربية · 27 more

Read your first image
brew install qrcode-ai-com/tap/qrscan
curl -fsSLO https://raw.githubusercontent.com/qrcode-ai-com/qrcode-barcode-scanner-rust/main/docs/assets/scenes/market.jpg
qrscan market.jpg --plain --budget-ms 0
This is the photo at the top of the page. One scan reads its five codes, in five formats:

qr_code	https://qrcode-ai.com
data_matrix	CRATE-07
aztec	PAID 14.50
ean13	2400612002405
code128	48120612
--plain prints one line for each code: its format and its text. Without it, qrscan prints a JSON report, with the position of each code. No Homebrew? Pick another route below: they all return the same report.

Add it to your application
Runtime	Install	Guide
Rust
Rust	cargo add qrcode-barcode-scanner	crates.io · API on docs.rs
Node.js
Node.js	npm install @qrcode-ai-com/qrcode-barcode-scanner	npm · native code for macOS, Linux and Windows
Browser
Browser	npm install @qrcode-ai-com/qrcode-barcode-scanner-wasm	npm · WebAssembly and camera components
Python
Python	python -m pip install qrcode-barcode-scanner	PyPI
Go
Go	go get github.com/qrcode-ai-com/qrcode-barcode-scanner-go	pkg.go.dev · drives the installed qrscan
PHP
PHP	composer require qrcode-ai-com/qrcode-barcode-scanner	Packagist · drives the installed qrscan
.NET	dotnet add package QRCodeAI.QRCodeBarcodeScanner	NuGet
Ruby	gem install qrcode-barcode-scanner	RubyGems
Flutter	flutter pub add qr_barcode_scanner	pub.dev · Android and iOS
Swift	https://github.com/qrcode-ai-com/qrcode-barcode-scanner-swift.git in Xcode's Add Package Dependencies	Swift Package Index · iOS and macOS
Android	implementation("com.github.qrcode-ai-com:qrcode-barcode-scanner:0.16.0") with the JitPack repository	JitPack · mobile guide
The Go and PHP packages hold no decoder: each one drives the qrscan command you installed and returns its report.

Use it from a terminal
Channel	Install	Platforms
Homebrew
Homebrew	brew install qrcode-ai-com/tap/qrscan	macOS and GNU/Linux
Scoop
Scoop	scoop bucket add qrcode-ai https://github.com/qrcode-ai-com/scoop-bucket
scoop install qrcode-ai/qrcode-barcode-scanner	Windows x64
Chocolatey	choco install qrcode-barcode-scanner	Windows x64
crates.io
Cargo	cargo install qrcode-barcode-scanner-cli --locked	Any Rust toolchain
Arch Linux
Arch Linux	qrcode-barcode-scanner-bin in the AUR	x86_64 and aarch64
Debian
Debian, Ubuntu	Download the .deb	Debian 12, Ubuntu 24.04
Fedora
Fedora	sudo dnf copr enable thibautmelen/qrcode-barcode-scanner
sudo dnf install qrcode-barcode-scanner	Fedora 43 to 45, EPEL 9 and 10, or download the .rpm
Snap Store	sudo snap install qrcode-barcode-scanner
sudo snap alias qrcode-barcode-scanner.qrscan qrscan	Linux with snapd, x86_64 and aarch64
Ubuntu archive	sudo add-apt-repository ppa:qrcode-ai-com/qrcode-barcode-scanner
sudo apt install qrcode-barcode-scanner	Ubuntu 24.04 and 26.04
openSUSE	sudo zypper addrepo https://download.opensuse.org/repositories/home:/qrcode-ai-com/openSUSE_Tumbleweed/home:qrcode-ai-com.repo
sudo zypper install qrcode-barcode-scanner	Tumbleweed, x86_64
Nix	nix profile install github:qrcode-ai-com/nix-packages	Linux and macOS on Apple silicon
Termux	pkg install tur-repo, then pkg install qrcode-barcode-scanner	Android phones and tablets
GitHub Releases
Any system	Download and verify an archive, or run the AppImage	macOS, GNU/Linux, Windows
In a container, run ghcr.io/qrcode-ai-com/qrcode-barcode-scanner, for Linux AMD64 and ARM64. The container guide shows the command, and Scan Lab gives you three sample labels to try.

The install page lists every other registry, image and store, with one photo to check that the scanner works.

Give it to an AI agent
Integration	Where to get it	Guide
MCP
MCP server	npm · Official MCP Registry · Glama	Set up the server
GitHub Releases
Plugin for coding agents	qrcode-barcode-scanner-plugin for Claude Code, Codex, Gemini CLI, Cursor, OpenCode and more	Choose your agent
ClawHub
OpenClaw	Plugin and skill on ClawHub	Set up the plugin
Add it to a tool you already use
The scanner in Obsidian: it reads the QR code of a museum sign and the Aztec code of a boarding pass into a note. The scanner in n8n: a node reads the QR code of a cafe menu and the Data Matrix of a cream box as data.

Tool	Get it	What it does there
GitHub Actions	GitHub Marketplace	Fails a build when a code in your images no longer says what you expect
VS Code and other editors	Visual Studio Marketplace · Open VSX	Right-click an image file of your workspace to read its codes
Firefox	Firefox Add-ons	Right-click an image on a page to read its codes
Obsidian	Community plugins	Reads the codes in the images of your vault, offline
n8n	npm, for n8n on your own server	Reads the images of a workflow and returns each code as data
Node-RED	Flow Library	Reads the images of a flow and returns each code as data
Activepieces	npm, installed by a platform admin	Adds a Scan Image action to a flow
Dify	Dify Marketplace	Gives a workflow or an agent a scanning tool
Apify	Apify Store	Turns a batch of images into a dataset of decoded texts
WordPress	Plugin Directory	Puts a scanner on a page: visitors choose an image or take a photo, and it stays on their device
Joomla	Extensions Directory	Puts a scanner on a page: visitors choose an image or take a photo
ComfyUI	Comfy Registry	Checks that a generated code still reads
JupyterLab	PyPI	Right-click an image next to your notebook to read its codes
napari	napari hub	Outlines and reads the codes of an image layer
The distribution guide gives the state of every other package and recipe. New to all this? The guide has ten tutorials with real photos.

See it at work
Eighteen short films, one for each tool, with captions in 40 languages.

Film: the orange eye of an owl beside the QR code of a plant label, and the words Your web page can see
In your web page	Film: a ginger cat stops a round belt of sushi that small mallets play, beside a QR code and the word Node.js
In Node.js	Film: three lit arrows, a concert poster with a QR code, and the words Scan codes in Python
In Python
Film: the letters PHP on a piano with red and white keys, beside a photo of a café table with a QR code
In PHP	Film: four green bars form the sign # around the QR code of a label, beside the words See sharp
In C# and .NET	Film: cherry juice splashes on a QR code made of coloured blocks, beside the words Scan codes in Rust
In Rust
Film: a blue parcel with a barcode on its label, and the words Your agent can read this
With an AI agent	Film: a photo of a crate of pomegranates goes into a brass slot, the text of its code comes out, and the words Photo in, Text out
As a container	Film: a sheet of blue menus with green ticks, a red cross on one, and the words One code is broken
In GitHub Actions
Film: the barcode of a can of soda becomes a number in a line of code
In VS Code	Film: the tiles of a QR code on a box flip into glowing letters, beside the words Red, Red, Read
In Node-RED	Film: a medicine box in a workflow, and a table with its product number, its lot and its date
In n8n
Film: a right-click on the QR code of a concert poster, and the command Scan this image
In Firefox	Film: a QR code between four wooden piers on turquoise water, and the words Scan it in WordPress
In WordPress	Film: a page of a Joomla site lists the five codes of a market photo
In Joomla
Film: four books with codes on their covers, each code writing its line in a note, and the words From photo to note
In Obsidian	Film: two artistic QR codes: no code found on an octopus, a score of 72 on a beach
In ComfyUI	Film: a market table with five codes, and the five lines that qrscan prints
In a terminal
All the films in one playlist · films with their steps, in 40 languages

What it reads
Supported QR code and barcode formats, each read on an object: a QR code on a museum sign, a Data Matrix on a cream box, an EAN-13 on a can and a Code 128 on a receipt.

Family	Formats
QR	QR Code, Micro QR, rectangular Micro QR (rMQR)
Matrix and stacked	Data Matrix, Aztec, PDF417, MaxiCode
Retail	EAN-13, EAN-8, UPC-A, UPC-E
Other linear	Code 128, Code 39, Code 93, Codabar, ITF, GS1 DataBar, GS1 DataBar Limited, GS1 DataBar Expanded, Telepen
An image that holds a QR code and a barcode returns both. The engine also scores how reliably a QR design can be read, a check QR Code AI uses before export.

To scan without installing anything, open the QR code scanner or the barcode scanner in a browser. On a phone, use the QR code scanner app or the barcode scanner app. Developers can start from the QR code scanner SDK and the barcode scanner SDK guides.

Language, platform and host names and logos belong to their owners. They identify a runtime, show where a package is published or name a host that lists it, and imply no endorsement. The Go gopher was designed by Renée French (CC BY 4.0); the PHP logo was designed by Colin Viebrock (CC BY-SA 4.0).

Create the codes it reads
QR code generator on qrcode-ai.com: design a QR code with your logo, shape and colors. Barcode generator on qrcode-ai.com: create EAN, UPC, Code 128 and Code 39 labels.

Reading a code is half of its life. On qrcode-ai.com you create the QR codes and barcodes that scanners read, then follow how they are used.

On qrcode-ai.com
QR codes	QR code generator · Custom QR code with logo and colors · QR code templates · QR code art · QR code art templates
QR code types	Link · Wi-Fi · vCard · PDF · Menu · WhatsApp · Email · SMS · Text · GitHub
Barcodes	Barcode generator · Code 128 · EAN-13 · UPC-A · Data Matrix · GS1-128 · ITF-14 · Code 39
After the scan	QR code tracking and analytics · URL shortener · Deep link generator · UTM builder
Learn	What is a QR code? · What is a barcode? · All features
Open source
License. The scanner's project-authored source is under the MIT License; published archives retain their packaged license. The licensing guide gives the detail.
Contributing. Read the contribution guide and the code of conduct. Report a vulnerability through the security policy.
Repository	Content
qrcode-barcode-scanner-rust	The engine, its packages, the qrscan command and the source of every integration
qrcode-barcode-scanner-plugin	The plugin and skill for coding agents
qrcode-barcode-scanner-action	The GitHub Action
qrcode-barcode-scanner-http	A scanning service to host yourself, with a Railway template
qrcode-barcode-scanner-mcp	The MCP server as Glama lists it
qrcode-barcode-scanner-swift · -go · -php	The Swift, Go and PHP packages
qrcode-barcode-scanner-obsidian · -comfyui · -dify	The Obsidian plugin, the ComfyUI node and the Dify plugin
homebrew-tap · scoop-bucket	qrscan for Homebrew and for Scoop
Ask AI
ChatGPT Claude Gemini Grok Perplexity Copilot DeepSeek Meta AI Qwen

ChatGPT, Claude, Grok and Perplexity open with a question about this page. For Gemini, Copilot, DeepSeek, Meta AI and Qwen, paste the prompt below. Sign-in may be required. Check the answer against the documentation.

Copy the plain-text prompt
Use the code block's copy control, or select its complete text, then paste it into your assistant.

Which package, command or extension of this scanner fits what I want to do, and how do I run a first scan with it? This is about QR Code AI on GitHub, part of the open-source QR Code & Barcode Scanner by QR Code AI. Provided README context (verify against the sources): QR Code & Barcode Scanner is one Rust engine that reads QR codes and barcodes in images and camera frames, on the device. The page lists its packages for Rust, Node.js, the browser, Python, Go, PHP, .NET, Flutter, Swift and Android, its command, its agent tools and its extensions. Read the public pages below first and cite them; if a page is unavailable or a fact cannot be checked, say so. Give me the shortest example that works and the output I should see, then the limits and the license. Do not invent installation commands, benchmark results or comparisons. Answer in my language. Public sources: https://github.com/qrcode-ai-com https://github.com/qrcode-ai-com/qrcode-barcode-scanner-rust https://qrcode-ai.com/en-US/qr-code-scanner https://qrcode-ai.com/en-US/barcode-scanner https://qrcode-ai.com/en-US/qr-code-scanner/sdk https://qrcode-ai.com/en-US/barcode-scanner/sdk https://qrcode-ai.com/en-US/qr-code-generator https://qrcode-ai.com/en-US/barcode-generator
Contact
For product questions, partnerships or feedback, write to contact@qrcode-ai.com.

qrcode-ai.com · QR code generator · Barcode generator · QR code scanner · Barcode scanner

QR Code AI, a SuperNovae Studio product.

QR Code AI · A SuperNovae Studio product.
