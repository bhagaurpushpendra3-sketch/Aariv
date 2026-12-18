# AARIV v2 — Hindi setup

## Is version mein kya badla?
- Purana AARIV look rakha gaya hai.
- Ab canned `reply()` ki jagah server ke through OpenAI Responses API call hoti hai.
- API key browser/HTML mein nahi rakhi jaati.
- Browser speech recognition aur text-to-speech ka basic support hai.
- Chat aur personal notes browser ke localStorage mein save hote hain.

## Zaroori baat
Yeh folder ek deployable Node.js project hai. Sirf `index.html` ko phone mein kholne se AI connect nahi hoga. Isse Node.js hosting par chalana hoga. OpenAI API billing, ChatGPT subscription se alag hoti hai.

## Hosting par setup
1. Is project ko kisi Node.js hosting par upload/deploy karein.
2. Environment variable `OPENAI_API_KEY` mein apni OpenAI Platform API key set karein. Key ko HTML, chat, ya public repository mein kabhi paste na karein.
3. Optional: `OPENAI_MODEL` ko default `gpt-6-luna` par chhod sakte hain.
4. Start command: `npm start`
5. Hosting ke diye URL ko Chrome mein kholein.

## Local test
Node.js 20+ install karein, terminal mein project folder kholkar:
- `npm install`
- `OPENAI_API_KEY=your_key_here npm start` (Windows PowerShell: `$env:OPENAI_API_KEY="your_key_here"; npm start`)
- Browser mein `http://localhost:3000` kholein.

## Limitations
- Abhi AARIV chat aur browser voice input/output karta hai; phone ke dusre apps ko khud control nahi karta.
- Android phone control ke liye baad mein Android app/companion service aur explicit permissions chahiye hongi.
- Female/male speech voice browser/device mein available voice par depend karti hai; har phone par exact gender voice selection guaranteed nahi hai.
- API usage paid ho sakta hai. Usage limits/budget controls platform par set karein.
