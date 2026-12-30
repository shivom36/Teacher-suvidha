# Teacher Suvidha — UP Mutual Transfer Portal

यह शुरुआती वेबसाइट प्राथमिक और उच्च प्राथमिक शिक्षकों के लिए उल्टी दिशा के जिला-मिलान खोजती है।

## 1. Supabase डेटाबेस बनाएँ
1. https://supabase.com पर जाएँ और नया project बनाएँ।
2. Project खुलने पर **SQL Editor** खोलें।
3. `supabase-setup.sql` की पूरी सामग्री paste करके **Run** दबाएँ।
4. Project Settings → API (या Connect/API keys) में Project URL और `anon` public key कॉपी करें।

## 2. वेबसाइट में डेटाबेस जोड़ें
`index.html` खोलें और ये दो पंक्तियाँ खोजें:
- `PASTE_YOUR_SUPABASE_PROJECT_URL`
- `PASTE_YOUR_SUPABASE_ANON_KEY`

पहली जगह Project URL और दूसरी जगह anon public key paste करें। `service_role` key कभी न डालें।

## 3. GitHub पर अपलोड करें
1. GitHub में अपने `Teacher-suvidha` repository को खोलें।
2. **Add file → Upload files** चुनें।
3. `index.html` और `supabase-setup.sql` upload करें।
4. **Commit changes** दबाएँ।

## 4. GitHub Pages चालू करें
1. Repository → **Settings** → **Pages** खोलें।
2. **Build and deployment** में **Deploy from a branch** चुनें।
3. Branch `main` और folder `/ (root)` चुनें।
4. **Save** दबाएँ।
5. कुछ मिनट बाद Pages में दिखने वाला website URL खोलें।

## मिलान कैसे काम करता है?
यदि एक शिक्षक मेरठ से आगरा जाना चाहता है, तो वेबसाइट आगरा से मेरठ आने की इच्छा रखने वाली एंट्री खोजती है। शिक्षक श्रेणी और विषय भी मिलाए जाते हैं (यदि खोज में चुने गए हों)।

## जरूरी सुरक्षा/सीमाएँ
- इस शुरुआती संस्करण में नाम, मोबाइल नंबर, ईमेल, आधार या स्कूल का नाम जमा नहीं होता।
- Supabase की public read policy के कारण इस टेबल की जिला/विषय/श्रेणी वाली एंट्री सार्वजनिक रूप से पढ़ी जा सकती है। संवेदनशील जानकारी इसमें न डालें।
- कोई भी व्यक्ति गलत एंट्री डाल सकता है। सार्वजनिक लॉन्च से पहले moderation, authentication, abuse protection और privacy policy जोड़ना बेहतर होगा।
- यह सरकारी पोर्टल नहीं है और किसी स्थानांतरण की गारंटी नहीं देता। विभागीय नियम/स्वीकृति अलग से लागू होंगे।
- यह केवल संभावित म्यूचुअल जोड़ी दिखाता है; संपर्क सुविधा अभी शामिल नहीं है।
