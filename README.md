<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>رفيقك الذكي - مساعد الذكاء الاصطناعي</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #06b6d4;
            --primary-dark: #0891b2;
            --primary-light: #22d3ee;
            --secondary: #3b82f6;
            --bg-dark: #0f172a;
            --bg-medium: #1e293b;
            --bg-light: #334155;
            --border: #475569;
            --text-primary: #f1f5f9;
            --text-secondary: #cbd5e1;
            --text-muted: #94a3b8;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #0f172a 100%);
            color: var(--text-primary);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .container {
            max-width: 900px;
            width: 100%;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            height: 100vh;
        }

        /* Header */
        header {
            border-bottom: 1px solid var(--border);
            background: rgba(15, 23, 42, 0.5);
            backdrop-filter: blur(8px);
            padding: 1.5rem;
            position: sticky;
            top: 0;
            z-index: 10;
        }

        .header-content {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .header-icon {
            width: 48px;
            height: 48px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            border-radius: 0.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .header-text h1 {
            font-size: 1.5rem;
            font-weight: 700;
            background: linear-gradient(90deg, var(--primary-light) 0%, var(--secondary) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .header-text p {
            font-size: 0.875rem;
            color: var(--text-muted);
        }

        /* Main Content */
        main {
            flex: 1;
            display: flex;
            flex-direction: column;
            padding: 1.5rem;
            gap: 1.5rem;
            overflow: hidden;
        }

        /* Messages Container */
        .messages-container {
            flex: 1;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 1rem;
            padding-right: 0.5rem;
        }

        .messages-container::-webkit-scrollbar {
            width: 6px;
        }

        .messages-container::-webkit-scrollbar-track {
            background: transparent;
        }

        .messages-container::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 3px;
        }

        .messages-container::-webkit-scrollbar-thumb:hover {
            background: var(--text-muted);
        }

        .message {
            display: flex;
            animation: slideUp 0.3s ease-out;
        }

        .message.user {
            justify-content: flex-end;
        }

        .message.ai {
            justify-content: flex-start;
        }

        .message-bubble {
            max-width: 70%;
            padding: 1rem;
            border-radius: 0.75rem;
            line-height: 1.6;
            word-wrap: break-word;
        }

        .message.user .message-bubble {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            border-bottom-right-radius: 0.25rem;
        }

        .message.ai .message-bubble {
            background: rgba(51, 65, 85, 0.5);
            border: 1px solid var(--border);
            color: var(--text-secondary);
            border-bottom-left-radius: 0.25rem;
        }

        .message-time {
            font-size: 0.75rem;
            margin-top: 0.5rem;
            opacity: 0.7;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Typing Indicator */
        .typing-indicator {
            display: flex;
            gap: 0.5rem;
            align-items: flex-end;
        }

        .typing-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: var(--primary);
            animation: bounce 1.4s infinite;
        }

        .typing-dot:nth-child(2) {
            animation-delay: 0.2s;
        }

        .typing-dot:nth-child(3) {
            animation-delay: 0.4s;
        }

        @keyframes bounce {
            0%, 60%, 100% {
                opacity: 0.3;
                transform: translateY(0);
            }
            30% {
                opacity: 1;
                transform: translateY(-10px);
            }
        }

        /* Suggested Questions */
        .suggestions {
            margin-bottom: 1rem;
        }

        .suggestions-title {
            font-size: 0.875rem;
            color: var(--text-muted);
            margin-bottom: 0.75rem;
        }

        .suggestions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 0.75rem;
        }

        .suggestion-btn {
            background: rgba(51, 65, 85, 0.4);
            border: 1px solid var(--border);
            color: var(--text-secondary);
            padding: 0.75rem;
            border-radius: 0.5rem;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 0.875rem;
            text-align: right;
        }

        .suggestion-btn:hover {
            background: rgba(51, 65, 85, 0.6);
            border-color: var(--primary);
            transform: translateX(-4px);
        }

        .suggestion-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Input Area */
        .input-area {
            background: rgba(30, 41, 59, 0.5);
            border: 1px solid var(--border);
            border-radius: 0.75rem;
            padding: 1rem;
            backdrop-filter: blur(8px);
            display: flex;
            gap: 0.75rem;
            align-items: flex-end;
        }

        .input-field {
            flex: 1;
            background: rgba(51, 65, 85, 0.5);
            border: 1px solid var(--border);
            border-radius: 0.5rem;
            padding: 0.75rem;
            color: var(--text-primary);
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .input-field:focus {
            outline: none;
            border-color: var(--primary);
            background: rgba(51, 65, 85, 0.7);
        }

        .input-field::placeholder {
            color: var(--text-muted);
        }

        .send-btn {
            width: 44px;
            height: 44px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            border: none;
            border-radius: 0.5rem;
            color: white;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
            transition: all 0.3s ease;
            flex-shrink: 0;
        }

        .send-btn:hover:not(:disabled) {
            box-shadow: 0 0 20px rgba(6, 182, 212, 0.5);
            transform: scale(1.05);
        }

        .send-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Capabilities */
        footer {
            border-top: 1px solid var(--border);
            background: rgba(15, 23, 42, 0.5);
            padding: 1.5rem;
        }

        .capabilities {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1.5rem;
            text-align: center;
        }

        .capability {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .capability-emoji {
            font-size: 1.5rem;
        }

        .capability-title {
            color: var(--primary);
            font-weight: 600;
            font-size: 0.875rem;
        }

        .capability-desc {
            color: var(--text-muted);
            font-size: 0.75rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .message-bubble {
                max-width: 90%;
            }

            .suggestions-grid {
                grid-template-columns: 1fr;
            }

            header {
                padding: 1rem;
            }

            main {
                padding: 1rem;
            }

            .header-text h1 {
                font-size: 1.25rem;
            }

            .capabilities {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="header-content">
                <div class="header-icon">✨</div>
                <div class="header-text">
                    <h1>رفيقك الذكي</h1>
                    <p>مساعد الذكاء الاصطناعي - متاح دائماً</p>
                </div>
            </div>
        </header>

        <main>
            <div class="messages-container" id="messagesContainer">
                <div class="message ai">
                    <div class="message-bubble">
                        <div>مرحباً! أنا رفيقك الذكي، هنا لمساعدتك وتعليمك في أي وقت. 🤖</div>
                        <div>اسألني عن أي شيء تريد - من الكتابة الإبداعية إلى حل المسائل الرياضية والترجمة والبرمجة والمزيد.</div>
                        <div class="message-time" id="msg-time"></div>
                    </div>
                </div>
            </div>

            <div id="suggestionsDiv" class="suggestions">
                <div class="suggestions-title">جرّب بعض الأسئلة:</div>
                <div class="suggestions-grid">
                    <button class="suggestion-btn" onclick="sendQuestion(this.textContent)">اكتب لي قصة قصيرة خيالية</button>
                    <button class="suggestion-btn" onclick="sendQuestion(this.textContent)">ما هو 234 × 567؟</button>
                    <button class="suggestion-btn" onclick="sendQuestion(this.textContent)">ترجم: Hello, how are you?</button>
                    <button class="suggestion-btn" onclick="sendQuestion(this.textContent)">اشرح الثقوب السوداء</button>
                </div>
            </div>

            <div class="input-area">
                <input 
                    type="text" 
                    class="input-field" 
                    id="inputField" 
                    placeholder="اسأل عن أي شيء..."
                    onkeypress="handleKeyPress(event)"
                >
                <button class="send-btn" id="sendBtn" onclick="sendMessage()">📤</button>
            </div>
        </main>

        <footer>
            <div class="capabilities">
                <div class="capability">
                    <div class="capability-emoji">📝</div>
                    <div class="capability-title">الكتابة</div>
                    <div class="capability-desc">قصص وشعر</div>
                </div>
                <div class="capability">
                    <div class="capability-emoji">🧮</div>
                    <div class="capability-title">الرياضيات</div>
                    <div class="capability-desc">مسائل معقدة</div>
                </div>
                <div class="capability">
                    <div class="capability-emoji">💻</div>
                    <div class="capability-title">البرمجة</div>
                    <div class="capability-desc">أكواد متعددة</div>
                </div>
                <div class="capability">
                    <div class="capability-emoji">🌍</div>
                    <div class="capability-title">الترجمة</div>
                    <div class="capability-desc">لغات متنوعة</div>
                </div>
            </div>
        </footer>
    </div>

    <script>
        const inputField = document.getElementById('inputField');
        const sendBtn = document.getElementById('sendBtn');
        const messagesContainer = document.getElementById('messagesContainer');
        const suggestionsDiv = document.getElementById('suggestionsDiv');

        let isLoading = false;

        function formatTime() {
            return new Date().toLocaleTimeString('ar-SA', {
                hour: '2-digit',
                minute: '2-digit'
            });
        }

        function addMessage(text, isUser) {
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${isUser ? 'user' : 'ai'}`;
            
            const bubble = document.createElement('div');
            bubble.className = 'message-bubble';
            
            bubble.innerHTML = `
                <div>${text}</div>
                <div class="message-time">${formatTime()}</div>
            `;
            
            messageDiv.appendChild(bubble);
            messagesContainer.appendChild(messageDiv);
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        function showTypingIndicator() {
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message ai';
            messageDiv.id = 'typingIndicator';
            
            const bubble = document.createElement('div');
            bubble.className = 'message-bubble';
            bubble.innerHTML = `
                <div class="typing-indicator">
                    <div class="typing-dot"></div>
                    <div class="typing-dot"></div>
                    <div class="typing-dot"></div>
                </div>
            `;
            
            messageDiv.appendChild(bubble);
            messagesContainer.appendChild(messageDiv);
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        function removeTypingIndicator() {
            const indicator = document.getElementById('typingIndicator');
            if (indicator) indicator.remove();
        }

        function hideSuggestions() {
            suggestionsDiv.style.display = 'none';
        }

        async function sendMessage() {
            const text = inputField.value.trim();
            if (!text || isLoading) return;

            sendQuestion(text);
        }

        async function sendQuestion(text) {
            isLoading = true;
            sendBtn.disabled = true;
            inputField.disabled = true;
            
            addMessage(text, true);
            hideSuggestions();
            inputField.value = '';

            showTypingIndicator();

            try {
                const response = await fetch('https://api.anthropic.com/v1/messages', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        model: 'claude-sonnet-4-6',
                        max_tokens: 1000,
                        messages: [
                            {
                                role: 'user',
                                content: text
                            }
                        ]
                    })
                });

                const data = await response.json();
                removeTypingIndicator();

                if (data.content && data.content[0]) {
                    const aiResponse = data.content[0].text;
                    addMessage(aiResponse, false);
                } else {
                    addMessage('معذراً، حدث خطأ في الحصول على الإجابة.', false);
                }
            } catch (error) {
                removeTypingIndicator();
                addMessage(`خطأ: ${error.message}. تأكد من صحة المفتاح وأن API مفعلة.`, false);
            }

            isLoading = false;
            sendBtn.disabled = false;
            inputField.disabled = false;
            inputField.focus();
        }

        function handleKeyPress(event) {
            if (event.key === 'Enter' && !isLoading) {
                sendMessage();
            }
        }

        // Set current time for initial message
        document.getElementById('msg-time').textContent = formatTime();
        inputField.focus();
    </script>
</body>
</html>
