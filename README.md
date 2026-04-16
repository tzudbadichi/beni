# בני - הצ'אטבוט שלך

צ'אטבוט מבוסס בינה מלאכותית בשם "בני" (Benny). אפליקציית רשת מקומית עם Backend ב-Python (FastAPI) ו-Frontend ב-Vanilla HTML, CSS, JavaScript.

## דרישות

- Python 3.8+
- pip
- מפתח API של Google Gemini (חינם - לא דורש ביילינג)

## התקנה

1. התקן את התלויות:
   ```
   pip install -r requirements.txt
   ```

2. צור קובץ `.env` בתיקייה הראשית והוסף:
   ```
   GOOGLE_GEMINI_API_KEY=your_gemini_api_key_here
   ```
   
   קבל מפתח חינם מ-https://aistudio.google.com/app/apikey

## הרצה

הרץ את השרת:
```
python main.py
```

או:
```
uvicorn main:app --reload
```

השרת יהיה זמין בכתובת http://127.0.0.1:8000

## תכונות

- ממשק משתמש בעברית עם כיווניות ימין-לשמאל (RTL)
- צ'אט רספונסיבי ונקי
- תמיכה בשליחת הודעות עם Enter או כפתור שליחה
- היסטוריית הודעות עם גלילה אוטומטית
- אינטגרציה עם Google Gemini API (gemini-1.5-flash)
- CORS מופעל לתמיכה בבקשות מהקדמה

## מבנה הפרויקט

```
beni/
├── main.py           # FastAPI שרת הראשי
├── requirements.txt  # תלויות Python
├── .env              # משתנים סביבתיים (לא תיעלם מ-Git)
├── .env.example      # דוגמה של משתנים סביבתיים
├── README.md         # קובץ זה
└── static/
    └── index.html    # דף HTML הראשי בעברית
```