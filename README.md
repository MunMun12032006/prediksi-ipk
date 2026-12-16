# prediksi-ipk

Aplikasi prediksi IPK akhir mahasiswa (Praktikum ke-10 Data Mining: Model Deployment dengan Streamlit).

Model: pipeline `StandardScaler` + `LinearRegression` dengan fitur IPS1, IPS2, IPS3.

## Menjalankan secara lokal
```
pip install -r requirements.txt
streamlit run ipk_app.py
```

## File
- `ipk_app.py` : kode aplikasi Streamlit
- `model_ipk_pipeline.pkl` : model hasil serialisasi (dibuat di Google Colab)
- `requirements.txt` : dependensi
