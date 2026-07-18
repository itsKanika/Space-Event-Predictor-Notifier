# 🚀 Space Event Predictor & Notifier

Predicts upcoming astronomical events — **meteor showers, eclipses, and ISS flyovers** — and generates **personalized notifications** based on your interests, using a simple recommendation system and NLP-based templating.

Built to run entirely in **Google Colab**, no local setup required.

---

## ✨ Features

- 🛰️ **ISS Flyover Predictions** — live data from the Open Notify API based on your coordinates
- 🌠 **Meteor Shower Calendar** — upcoming peak dates
- 🌘 **Eclipse Tracker** — solar & lunar eclipse dates
- 🎯 **Content-Based Recommender** — ranks events by your selected interests
- 💬 **NLP Notification Generator** — turns raw event data into friendly, readable alerts
- 🖼️ **NASA APOD Integration** — pulls NASA's Astronomy Picture of the Day for extra content

---

## 🧠 Tech Stack

| Component | Tool/API |
|---|---|
| Language | Python 3 |
| Environment | Google Colab |
| ISS Data | [Open Notify API](http://open-notify.org/) |
| Space Imagery | [NASA APOD API](https://api.nasa.gov/) |
| Data Handling | pandas |
| Recommendation | Content-based filtering |
| Notifications | Template-based NLP generation |

---

## 📦 No Dataset Required

All event data is fetched live from public APIs or generated from a built-in seasonal calendar — no CSV or external dataset needed.

---

## 🚀 Getting Started

### 1. Open in Colab
manually uplod the file 


### 2. Set your location & interests
In the **Config** cell, edit:

```python
USER_LAT = 28.6139          # your latitude
USER_LON = 77.2090          # your longitude
USER_INTERESTS = ["iss", "meteor_shower", "eclipse"]
```

### 3. (Optional) Add a NASA API key
Get a free key at [api.nasa.gov](https://api.nasa.gov) and replace:

```python
NASA_API_KEY = "DEMO_KEY"
```

### 4. Run all cells
`Runtime → Run all`

---

## 📤 Sample Output


<img width="1093" height="205" alt="Screenshot 2026-07-19 at 3 40 51 AM" src="https://github.com/user-attachments/assets/98a1b6dc-3e9b-4789-8597-1de945d10a18" />



---

## 🗂️ Project Structure

```
Space_Event_Predictor.ipynb   # Main Colab notebook
README.md                     # This file
```

---

## 🔮 Roadmap / Future Improvements

- [ ] Replace static meteor/eclipse tables with a live Astronomy API
- [ ] Add Telegram bot / email delivery for notifications
- [ ] Add weather/cloud-cover check (OpenWeatherMap) before recommending viewing events
- [ ] Collaborative filtering once multiple users' preferences are logged
- [ ] Deploy as a lightweight web app (Streamlit/Flask)

---

## 🤝 Contributing

Pull requests are welcome! Feel free to open an issue for bugs or feature requests.

