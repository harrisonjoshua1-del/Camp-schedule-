<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Camp Schedule • 2026</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        body { font-family: 'Inter', system_ui, sans-serif; }
        .schedule-header { font-family: 'Playfair Display', sans-serif; }
    </style>
</head>
<body class="bg-zinc-950 text-white">
    <div class="max-w-6xl mx-auto p-6">
        <div class="flex justify-between items-center mb-8">
            <h1 class="text-4xl font-bold text-amber-400">Choral Camp 2026</h1>
            <div class="flex gap-3">
                <button onclick="exportSchedule()" class="px-4 py-2 bg-zinc-800 hover:bg-zinc-700 rounded-xl flex items-center gap-2">
                    <i class="fas fa-download"></i> Export
                </button>
                <button onclick="window.location.reload()" class="px-4 py-2 bg-zinc-800 hover:bg-zinc-700 rounded-xl">
                    <i class="fas fa-redo"></i>
                </button>
            </div>
        </div>

        <!-- Rest of your previous code + improvements -->
        <!-- ... (same as before) ... -->
    </div>

    <script>
        // Add PWA support
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('sw.js').catch(() => {});
        }
    </script>
</body>
</html>
