# BHARAT UNIVERSAL AI — Full Package v2.0

## इस पैकेज में काम करने वाली सुविधाएँ
- Responsive Hindi/English dashboard और 12 विभाग।
- OpenAI आधारित AI चैट backend (Vercel serverless function)।
- Education में built-in sample quiz और answer explanations।
- Smart Tools में जोड़, घटाव, गुणा, भाग और प्रतिशत calculator।
- Document Studio में browser Print → Save as PDF।
- My Workspace में 100 तक स्थानीय नोट सेव/हटाएँ।
- User display name स्थानीय डिवाइस पर सेव।
- Light/Dark theme और basic PWA offline shell।
- Website, Photo, Video, Music, Business और Cloud विभागों में AI prompt workflows।

## Vercel deployment
1. ZIP extract करें और पूरा folder GitHub repository में upload करें।
2. Vercel → Add New → Project → repository import करें।
3. Project Settings → Environment Variables में `OPENAI_API_KEY` नाम से अपनी secret API key जोड़ें।
4. Optional: `OPENAI_MODEL` = `gpt-4o-mini` जोड़ें।
5. Save करें और Deploy/Redeploy करें।
6. वेबसाइट पर जाकर AI Assistant या कोई AI विभाग चुनें।

API key को कभी `src/`, `index.html`, GitHub या screenshot में न डालें। केवल Vercel Environment Variables में रखें।

## Local development
Node.js install करके:
```bash
npm install
npm run dev
```
Vercel CLI dev server `/api/chat` serverless route भी चलाता है। सामान्य Vite-only server पर API route काम नहीं करेगा।

## क्या अभी integrated नहीं है?
- AI image generation, video rendering और audio/music generation के लिए संबंधित paid/free provider account और API जोड़ना होगा।
- Real cloud storage, multi-device sync, OTP authentication, admin roles, billing और user database इस package में शामिल नहीं हैं।
- Profile और notes अभी उसी browser/device के localStorage में हैं; browser data clear करने पर हट सकते हैं।
- Website Studio AI से code/योजना दे सकता है, लेकिन स्वतः publish नहीं करता।
- PDF सुविधा browser print dialog से “Save as PDF” करती है; server-side PDF engine नहीं है।

## सुरक्षा / लागत
- OpenAI API का शुल्क आपके OpenAI API account usage के अनुसार हो सकता है; ChatGPT subscription में API usage अपने-आप शामिल नहीं होता।
- Public launch से पहले rate limiting, authentication, moderation, abuse protection और database जोड़ें।
- API key निजी रखें। गलत या संवेदनशील AI उत्तरों को सत्यापित करें।
- यह एक functional full-stack starter package है; सभी बाहरी सेवाओं का एक ही ZIP में बिना API/खाते के वास्तविक संचालन संभव नहीं।
