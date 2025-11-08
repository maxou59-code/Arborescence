neuropulse/
├─ backend/
│ ├─ app/
│ │ ├─ main.py
│ │ ├─ model.py
│ │ └─ requirements.txt
├─ frontend/
│ ├─ streamlit_app.py
│ └─ requirements.txt
├─ README.mdfastapi
uvicorn[standard]
torch
transformers
pydantic
python-multipart# main.py
from fastapi import FastAPI
from pydantic import BaseModel
from model import predict_mood


app = FastAPI(title="NeuroPulse API")


class TextIn(BaseModel):
text: str


class MoodOut(BaseModel):
mood: str
score: float
raw_label: str | None = None




@app.post("/analyze", response_model=MoodOut)
async def analyze(inp: TextIn):
res = predict_mood(inp.text)
return {"mood": res.get("mood"), "score": float(res.get("score", 0.0)), "raw_label": res.get("raw_label")}




@app.get("/health")
async def health():
return {"status": "ok"}


# run: uvicorn app.main:app --reload --port 8000streamlit
requestsimport streamlit as st
import requests


API_URL = st.text_input("API URL (ex: http://localhost:8000)", value="http://localhost:8000")


st.title("NeuroPulse — analyse d'humeur")
text = st.text_area("Tape ton texte ici", height=200)


if st.button("Analyser"):
if not text.strip():
st.warning("Écris quelque chose d'abord !")
else:
try:
resp = requests.post(f"{API_URL}/analyze", json={"text": text}, timeout=10)
data = resp.json()
st.metric("Mood", data.get("mood"))
st.write("Score:", data.get("score"))
st.json(data)
except Exception as e:
st.error(f"Erreur : {e}")NeuroPulse
==========
Démo d'API d'analyse d'humeur + frontend Streamlit.


Run backend:


cd backend/app
pip install -r requirements.txt
uvicorn main:app --reload --port 8000


Run frontend:


cd frontend
pip install -r requirements.txt
streamlit run streamlit_app.py
