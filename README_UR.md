# Vexa AI Assistant — ابتدائی ورژن

یہ ایک installable-web-app starter ہے۔ اسے Android Chrome میں کھول کر **Add to Home screen / Install app** کیا جا سکتا ہے۔ اسے Play Store پر شائع کرنا اس پیکج کا حصہ نہیں۔

## اس ورژن میں کیا ہے؟
- اردو/English chat interface
- OpenAI API کے ذریعے AI جواب
- مائیک سے بول کر سوال (browser/device support کے مطابق)
- جواب کو آواز میں سنانے کی بنیادی صلاحیت (browser speech synthesis)
- TXT, MD, CSV, JSON, PDF, DOCX اور code/text files upload
- اپ لوڈ کردہ مواد سے سادہ keyword-based context retrieval

## چلانے کا طریقہ
1. Python 3.10+ انسٹال کریں۔
2. اس فولڈر میں terminal کھولیں:
   `pip install -r requirements.txt`
3. `.env.example` کی کاپی `.env` بنائیں اور اپنی OpenAI API key رکھیں۔
4. ماحول کے variables لوڈ کریں۔ مثال کے طور پر Linux/macOS:
   `export OPENAI_API_KEY="your_key"`
   `uvicorn app:app --host 0.0.0.0 --port 8000`
5. براؤزر میں `http://localhost:8000` کھولیں۔

Windows PowerShell:
`$env:OPENAI_API_KEY="your_key"; uvicorn app:app --host 0.0.0.0 --port 8000`

## موبائل پر انسٹال کرنا
اسے HTTPS hosting پر deploy کریں، پھر Android Chrome میں URL کھولیں → menu → **Install app** یا **Add to Home screen**۔
مائیک کے لیے HTTPS اور browser permission ضروری ہو سکتی ہے۔

## اہم حفاظتی نوٹ
- API key صرف server environment میں رکھیں؛ HTML/JavaScript میں کبھی نہ ڈالیں۔
- یہ ابتدائی prototype ہے، production-ready محفوظ multi-user سسٹم نہیں۔
- اس وقت uploaded sources server کے `knowledge/` فولڈر میں محفوظ ہوتے ہیں۔ اسے public hosting پر لگانے سے پہلے authentication، per-user access control، encryption، backups، file scanning، rate limits اور بہتر semantic search شامل کریں۔
- API usage کی الگ لاگت ہو سکتی ہے؛ ChatGPT subscription میں API usage شامل نہیں۔
- PDF/DOCX سے صرف قابلِ استخراج متن پڑھا جاتا ہے؛ scanned images کے لیے OCR درکار ہوگا۔
