# AMEAID.AI_Website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AMEAID.AI | The Future of Global Intelligence</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/lucide@latest"></script>
<style>
html { scroll-behavior: smooth; }
body { font-family: 'Inter', sans-serif; background-color: #0d1117; color: #e6e6e6; }
.gradient-text { background: linear-gradient(90deg,#4299e1,#9f7aea,#fc8181); -webkit-background-clip:text; background-clip:text; color:transparent; }
.ai-core-pulse { animation: pulse-halo 3s infinite ease-in-out; }
@keyframes pulse-halo {0% { box-shadow:0 0 10px #4299e1,0 0 20px #4299e1 inset;opacity:0.8;}50% { box-shadow:0 0 40px #63b3ed,0 0 80px #63b3ed inset;opacity:1;}100% { box-shadow:0 0 10px #4299e1,0 0 20px #4299e1 inset;opacity:0.8;}}
.data-stream-bg { background: linear-gradient(135deg,#1f2937 25%,#0d1117 25%,#0d1117 50%,#1f2937 50%,#1f2937 75%,#0d1117 75%,#0d1117 100%); background-size:40px 40px; animation: move-bg 15s linear infinite;}
@keyframes move-bg {0% {background-position:0 0;} 100% {background-position:40px 40px;}}
</style>
</head>
<body class="data-stream-bg min-h-screen">

<!-- Header -->
<header class="sticky top-0 z-50 bg-gray-900/90 backdrop-blur-md shadow-lg">
<nav class="container mx-auto px-4 sm:px-6 py-4 flex justify-between items-center max-w-7xl">
<a href="#hero" class="text-3xl font-extrabold gradient-text tracking-tight rounded-lg p-1">AMEAID.AI</a>
<button id="menu-button" class="sm:hidden text-white p-2 focus:outline-none"><i data-lucide="menu" class="w-6 h-6"></i></button>
<ul class="hidden sm:flex space-x-8 text-sm font-medium">
<li><a href="#features" class="hover:text-blue-400 transition duration-300">Features</a></li>
<li><a href="#technology" class="hover:text-blue-400 transition duration-300">Technology</a></li>
<li><a href="#gallery" class="hover:text-blue-400 transition duration-300">AI Gallery</a></li>
<li><a href="#contact" class="hover:text-blue-400 transition duration-300">Contact</a></li>
<li><button id="subscribe-btn" class="bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-full transition shadow-md shadow-blue-500/50">Subscribe</button></li>
</ul>
</nav>
<div id="mobile-menu" class="hidden sm:hidden bg-gray-900/95 py-2">
<ul class="flex flex-col space-y-2 text-center text-sm font-medium">
<li><a href="#features" class="block py-2 hover:text-blue-400 transition duration-300">Features</a></li>
<li><a href="#technology" class="block py-2 hover:text-blue-400 transition duration-300">Technology</a></li>
<li><a href="#gallery" class="block py-2 hover:text-blue-400 transition duration-300">AI Gallery</a></li>
<li><a href="#contact" class="block py-2 hover:text-blue-400 transition duration-300">Contact</a></li>
<li class="p-2"><button id="mobile-subscribe" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 px-4 rounded-full transition shadow-md shadow-blue-500/50">Subscribe</button></li>
</ul>
</div>
</header>

<!-- First-time Modal -->
<div id="first-modal" class="fixed inset-0 bg-black/90 flex items-center justify-center z-50">
<div class="bg-gray-900 p-8 rounded-xl max-w-md w-full text-center space-y-4">
<h2 class="text-2xl font-bold gradient-text">Welcome to AMEAID.AI</h2>
<p class="text-gray-400">Select your purpose and enter email to continue:</p>
<select id="user-purpose" class="w-full p-2 rounded-lg bg-gray-800 text-white mb-2">
<option value="">--Select Purpose--</option>
<option>Student</option>
<option>Teacher</option>
<option>Business</option>
<option>Queries</option>
<option>Others</option>
</select>
<input id="user-email" type="email" placeholder="Enter your email" class="w-full p-2 rounded-lg bg-gray-800 text-white mb-4">
<button id="modal-continue" class="bg-blue-600 hover:bg-blue-700 text-white py-2 px-6 rounded-lg font-bold">Continue</button>
</div>
</div>

<main class="max-w-7xl mx-auto">

<!-- Hero Section -->
<section id="hero" class="relative pt-24 pb-32 px-4 sm:px-6 text-center overflow-hidden">
<div class="absolute inset-0 z-0 opacity-10 flex justify-center items-center">
<div class="w-64 h-64 sm:w-80 sm:h-80 rounded-full bg-blue-500/30 ai-core-pulse"></div>
</div>
<div class="relative z-10 max-w-4xl mx-auto">
<h1 class="text-5xl sm:text-7xl font-extrabold leading-tight tracking-tighter mb-6">
<span class="block">Beyond Intelligence.</span>
<span class="gradient-text">The Ultimate AI Experience.</span>
</h1>
<p class="text-xl text-gray-400 mb-10 max-w-2xl mx-auto">
Engineered to exceed global computation limits. AMEAID.AI sets new standards for speed, knowledge, and ethics.
</p>
</div>
</section>

<!-- Features -->
<section id="features" class="py-20 px-4 sm:px-6">
<h2 class="text-4xl font-bold text-center mb-16">Why AMEAID.AI is #1 in the World</h2>
<div class="grid md:grid-cols-3 gap-10">
<div class="feature-card bg-gray-800/70 p-8 rounded-2xl border border-blue-500/20 hover:border-blue-500 transition backdrop-blur-sm">
<div class="feature-icon text-blue-400 mb-4 w-12 h-12 flex items-center justify-center rounded-full bg-blue-600/20 transition"><i data-lucide="zap" class="w-6 h-6"></i></div>
<h3 class="text-2xl font-semibold mb-3">Quantum Synthesis</h3>
<p class="text-gray-400">Processes data trillions of times faster with a quantum architecture.</p>
</div>
<div class="feature-card bg-gray-800/70 p-8 rounded-2xl border border-purple-500/20 hover:border-purple-500 transition backdrop-blur-sm">
<div class="feature-icon text-purple-400 mb-4 w-12 h-12 flex items-center justify-center rounded-full bg-purple-600/20 transition"><i data-lucide="layers-3" class="w-6 h-6"></i></div>
<h3 class="text-2xl font-semibold mb-3">Universal Knowledge Core</h3>
<p class="text-gray-400">Synthesizes information from all sources with zero data drift.</p>
</div>
<div class="feature-card bg-gray-800/70 p-8 rounded-2xl border border-red-500/20 hover:border-red-500 transition backdrop-blur-sm">
<div class="feature-icon text-red-400 mb-4 w-12 h-12 flex items-center justify-center rounded-full bg-red-600/20 transition"><i data-lucide="shield" class="w-6 h-6"></i></div>
<h3 class="text-2xl font-semibold mb-3">Ethical Guardrails</h3>
<p class="text-gray-400">Non-biased ethical principles ensure trustworthy AI decisions.</p>
</div>
</div>
</section>

<!-- Technology -->
<section id="technology" class="py-20 px-4 sm:px-6">
<div class="bg-gray-800 p-8 sm:p-16 rounded-3xl shadow-2xl border-t border-blue-500/50">
<div class="md:flex md:space-x-12 items-center">
<div class="md:w-1/2 mb-8 md:mb-0">
<h2 class="text-4xl font-bold mb-4 gradient-text">Sentinel Engine</h2>
<p class="text-xl text-gray-400 mb-6">Hyper-dimensional neural network for total problem coverage.</p>
<ul class="space-y-4 text-gray-300">
<li class="flex items-center"><i data-lucide="check-circle" class="w-5 h-5 text-green-500 mr-3"></i>Adaptive Multi-Model Fusion (AMMF)</li>
<li class="flex items-center"><i data-lucide="check-circle" class="w-5 h-5 text-green-500 mr-3"></i>Zero-Latency Retrieval Augmented Generation</li>
<li class="flex items-center"><i data-lucide="check-circle" class="w-5 h-5 text-green-500 mr-3"></i>Continuous Self-Correction & Optimization</li>
<li class="flex items-center"><i data-lucide="check-circle" class="w-5 h-5 text-green-500 mr-3"></i>YB-level Data Storage</li>
<li class="flex items-center"><i data-lucide="check-circle" class="w-5 h-5 text-green-500 mr-3"></i>1000+ Days Continuous AI Interaction</li>
</ul>
</div>
<div class="md:w-1/2 relative h-64 flex items-center justify-center">
<div class="w-full h-full border border-blue-500/40 rounded-xl p-4 flex items-center justify-center">
<div class="text-center">
<p class="text-sm text-blue-400 uppercase tracking-widest mb-2">Core Status: Online</p>
<div class="w-16 h-16 mx-auto rounded-full bg-blue-600 ai-core-pulse"></div>
<p class="text-xs mt-2 text-gray-500">Processing Node 9.1 Exa-FLOPs</p>
</div>
</div>
</div>
</div>
</div>
</section>

<!-- AI Gallery -->
<section id="gallery" class="py-20 px-4 sm:px-6 text-center">
<h2 class="text-4xl font-bold mb-6 gradient-text">AI-Generated Photos & Videos</h2>
<p class="text-lg text-gray-400 mb-8 max-w-2xl mx-auto">Full clarity futuristic visuals generated by AMEAID.AI.</p>
<div class="grid md:grid-cols-3 gap-6 max-w-6xl mx-auto">
<div class="bg-gray-800 rounded-xl overflow-hidden shadow-xl h-64 flex items-center justify-center">Image/Video 1</div>
<div class="bg-gray-800 rounded-xl overflow-hidden shadow-xl h-64 flex items-center justify-center">Image/Video 2</div>
<div class="bg-gray-800 rounded-xl overflow-hidden shadow-xl h-64 flex items-center justify-center">Image/Video 3</div>
</div>
</section>

<!-- AI Chat -->
<section id="chatbot" class="py-20 px-4 sm:px-6 text-center bg-gray-900/80 border-t border-gray-700/50">
<h2 class="text-4xl font-bold mb-6 gradient-text">Experience AMEAID.AI Live</h2>
<p class="text-lg text-gray-400 mb-8 max-w-2xl mx-auto">Chat with our AI assistant for learning, business, or queries.</p>
<div class="max-w-2xl mx-auto bg-gray-800/70 p-6 rounded-2xl border border-blue-500/30 shadow-xl backdrop-blur-sm">
<div id="chat-box" class="h-64 overflow-y-auto bg-gray-900 p-4 rounded-xl text-left space-y-3 text-sm"></div>
<form id="chat-form" class="mt-4 flex">
<input id="user-input" type="text" placeholder="Type your message..." required 
class="flex-grow p-3 rounded-l-lg bg-gray-900 border border-gray-700 text-white placeholder-gray-500 focus:ring-blue-500 focus:border-blue-500">
<button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white px-6 rounded-r-lg font-semibold transition duration-300">Send</button>
</form>
</div>
</section>

<!-- Contact -->
<section id="contact" class="py-20 px-4 sm:px-6 text-center">
<h2 class="text-4xl font-bold mb-4">Contact & Feedback</h2>
<p class="text-xl text-gray-400 mb-8 max-w-xl mx-auto">Join early access or share your feedback for AMEAID.AI.</p>
<form action="#" class="max-w-md mx-auto bg-gray-800/70 p-6 rounded-xl shadow-xl border border-gray-700">
<input type="email" placeholder="Enter your email" required class="w-full p-3 mb-4 rounded-lg bg-gray-900 border border-gray-700 text-white placeholder-gray-500">
<textarea placeholder="Your feedback..." class="w-full p-3 mb-4 rounded-lg bg-gray-900 border border-gray-700 text-white placeholder-gray-500"></textarea>
<button type="submit" class="w-full bg-red-600 hover:bg-red-700 text-white py-3 rounded-lg font-bold transition duration-300">Send Feedback</button>
</form>
</section>

<!-- Footer -->
<footer class="mt-12 bg-gray-900/90 border-t border-gray-700/50 py-8 px-4 sm:px-6">
<div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center text-sm text-gray-500">
<p>&copy; <span id="current-year"></span> AMEAID.AI. All Rights Reserved. Made by SYED SHOAIB.</p>
<div class="flex space-x-4 mt-4 sm:mt-0">
<a href="#" class="hover:text-blue-400 transition duration-300">Privacy Policy</a>
<a href="#" class="hover:text-blue-400 transition duration-300">Terms of Service</a>
</div>
</div>
</footer>

<script>
document.addEventListener('DOMContentLoaded', () => {
lucide.createIcons();
document.getElementById('current-year').textContent = new Date().getFullYear();

const menuButton = document.getElementById('menu-button');
const mobileMenu = document.getElementById('mobile-menu');
menuButton.addEventListener('click', () => { mobileMenu.classList.toggle('hidden'); });
document.querySelectorAll('#mobile-menu a').forEach(link => { link.addEventListener('click', ()=>{ mobileMenu.classList.add('hidden'); }); });

// First-time modal
const modal = document.getElementById('first-modal');
const modalContinue = document.getElementById('modal-continue');
modalContinue.addEventListener('click', () => {
const purpose = document.getElementById('user-purpose').value;
const email = document.getElementById('user-email').value.trim();
if(purpose && email){ modal.style.display = 'none'; alert(`Welcome! Purpose: ${purpose}, Email: ${email}`); } else { alert('Please select purpose and enter email.'); } });

// Chatbot
const chatForm = document.getElementById('chat-form');
const chatBox = document.getElementById('chat-box');
const userInput = document.getElementById('user-input');
chatForm.addEventListener('submit', (e) => {
e.preventDefault();
const msg = userInput.value.trim();
if(!msg) return;
chatBox.innerHTML += `<div class='text-blue-400'><strong>You:</strong> ${msg}</div>`;
chatBox.scrollTop = chatBox.scrollHeight;
userInput.value="";
chatBox.innerHTML += `<div class='text-gray-400 italic'>AMEAID.AI is thinking...</div>`;
chatBox.scrollTop = chatBox.scrollHeight;
setTimeout(()=>{ chatBox.lastChild.remove(); chatBox.innerHTML += `<div class='text-green-400'><strong>AMEAID.AI:</strong> Hello ${msg.split(' ')[0]}, I’m your AI study partner! How can I assist today?</div>`; chatBox.scrollTop = chatBox.scrollHeight; },1200);
});
});
</script>

</body>
</html>
