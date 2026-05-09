@app.post("/get_similarity_multiple")
async def check_similarity(data: PlagiarismCheck):
    embeddings_user = model.encode(data.teks_user, convert_to_tensor=True)
    embeddings_db = model.encode(data.list_db, convert_to_tensor=True)
    cosine_scores = util.cos_sim(embeddings_user, embeddings_db)
    return {"skor_tertinggi": float(max(cosine_scores[0])) * 100}