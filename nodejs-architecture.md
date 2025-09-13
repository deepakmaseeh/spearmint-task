<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Catchy Quote Card Generator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .font-playfair {
            font-family: 'Playfair Display', serif;
        }
    </style>
</head>
<body class="bg-gray-200 flex flex-col items-center justify-center min-h-screen p-4 sm:p-6">

    <div class="w-full max-w-2xl">
        <h1 class="text-3xl sm:text-4xl font-bold text-center text-gray-900 mb-2 font-playfair">Quote Card Generator</h1>
        <p class="text-center text-gray-700 mb-6">Use the controls below to create your quote, add a logo, and download.</p>

        <!-- Controls -->
        <div class="bg-white/80 backdrop-blur-sm rounded-xl shadow-lg p-6 mb-6 space-y-4 border border-gray-200">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4">
                <div>
                    <label for="quote-input" class="block text-sm font-medium text-gray-800 mb-2">Your Quote</label>
                    <textarea id="quote-input" rows="3" class="w-full text-base p-2 rounded-md border border-gray-300 shadow-sm focus:border-teal-500 focus:ring-teal-500" placeholder="The future belongs to those who..."></textarea>
                </div>
                <div>
                    <label for="author-input" class="block text-sm font-medium text-gray-800 mb-2">Author</label>
                    <input type="text" id="author-input" class="w-full text-base p-2 rounded-md border border-gray-300 shadow-sm focus:border-teal-500 focus:ring-teal-500" placeholder="Eleanor Roosevelt">
                </div>
            </div>

            <div class="flex flex-col sm:flex-row items-center justify-between gap-4 pt-4 border-t border-gray-200">
                <div class="flex-1 w-full sm:w-auto">
                     <label for="logo-upload" class="block text-sm font-medium text-gray-800 mb-1">Upload Logo</label>
                     <input type="file" id="logo-upload" accept="image/*" class="block w-full text-sm text-gray-600
                            file:mr-4 file:py-2 file:px-4
                            file:rounded-lg file:border-0
                            file:text-sm file:font-semibold
                            file:bg-teal-50 file:text-teal-700
                            hover:file:bg-teal-100 transition-colors duration-200 cursor-pointer" onchange="updateLogo(event)">
                </div>
                <button id="download-btn" class="w-full sm:w-auto bg-teal-600 hover:bg-teal-700 text-white font-bold py-2.5 px-6 rounded-lg shadow-md hover:shadow-lg transition-all duration-200 ease-in-out">
                    Download as PNG
                </button>
            </div>
        </div>
    </div>

    <!-- Redesigned Quote Card -->
    <div id="quote-card" class="bg-gradient-to-br from-green-200 via-teal-200 to-cyan-300 shadow-2xl rounded-2xl w-full max-w-2xl aspect-square p-12 sm:p-16 flex flex-col justify-center items-start text-left relative overflow-hidden">
        
        <!-- Large decorative quote mark in the background -->
        <span class="font-playfair absolute -top-8 -left-4 text-[20rem] text-black/5 select-none z-0">“</span>

        <div class="relative z-10 w-full">
            <!-- Main Quote Text (updated by script) -->
            <div
                id="quote-text"
                placeholder="“The future belongs to those who believe in the beauty of their dreams.”"
                class="font-playfair text-4xl sm:text-5xl md:text-6xl font-bold text-gray-900 leading-tight transition-all duration-200"
            ></div>

            <!-- Author Attribution (updated by script) -->
            <div
                id="author-text"
                placeholder="— Eleanor Roosevelt"
                class="mt-8 text-xl sm:text-2xl text-gray-700 font-semibold transition-all duration-200"
            ></div>
        </div>

        <!-- Logo Watermark Placeholder -->
        <div class="absolute bottom-8 right-8 w-16 h-16 sm:w-20 sm:h-20 z-10">
            <img id="logo-placeholder" src="http://googleusercontent.com/file_content/9" alt="Logo Watermark" class="w-full h-full object-contain opacity-60">
        </div>
    </div>

    <script>
        // --- Get DOM Elements ---
        const quoteInput = document.getElementById('quote-input');
        const authorInput = document.getElementById('author-input');
        const quoteTextDiv = document.getElementById('quote-text');
        const authorTextDiv = document.getElementById('author-text');
        const logoPlaceholder = document.getElementById('logo-placeholder');
        const downloadBtn = document.getElementById('download-btn');
        const quoteCard = document.getElementById('quote-card');

        // Store original placeholder text from the card elements
        const quotePlaceholderText = quoteTextDiv.getAttribute('placeholder');
        const authorPlaceholderText = authorTextDiv.getAttribute('placeholder');

        // --- Initialization ---
        // Set the initial text on the card when the page loads
        quoteTextDiv.innerText = quotePlaceholderText;
        authorTextDiv.innerText = authorPlaceholderText;

        // --- Event Listeners & Functions ---

        // Update quote text on the card as user types in the input
        quoteInput.addEventListener('input', () => {
            const newText = quoteInput.value.trim();
            // Use the input value if it's not empty, otherwise use the original placeholder
            quoteTextDiv.innerText = newText ? `“${newText}”` : quotePlaceholderText;
        });

        // Update author text on the card as user types in the input
        authorInput.addEventListener('input', () => {
            const newText = authorInput.value.trim();
            authorTextDiv.innerText = newText ? `— ${newText}` : authorPlaceholderText;
        });
        
        // Function to update the logo image (called from onchange attribute in HTML)
        function updateLogo(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    logoPlaceholder.src = e.target.result;
                }
                reader.readAsDataURL(file);
            }
        }

        // Add click listener to download the quote card as a PNG image
        downloadBtn.addEventListener('click', () => {
            html2canvas(quoteCard, {
                scale: 3, // Increase scale for a higher resolution (1080x1080 px) output
                useCORS: true, 
                backgroundColor: null // Ensures the gradient background is captured
            }).then(canvas => {
                const link = document.createElement('a');
                link.download = 'quote-card.png';
                link.href = canvas.toDataURL('image/png');
                link.click();
            }).catch(err => {
                console.error("Oops, something went wrong during image generation!", err);
                alert("Sorry, the image could not be downloaded. Please try again.");
            });
        });
    </script>

</body>
</html>

