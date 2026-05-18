Install library:

```bash
pip install opencv-python numpy scikit-learn matplotlib pandas
```

---

# 📖 Langkah-Langkah Project

## 1. Import Library

Pada tahap awal dilakukan import library yang dibutuhkan untuk:
- pengolahan citra
- clustering
- visualisasi
- evaluasi model

```python
import cv2
import numpy as np
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
import matplotlib.pyplot as plt
import pandas as pd
```

---

# 2. Membaca Dataset Gambar

Dataset gambar dibaca dari folder dataset menggunakan OpenCV.

```python
img = cv2.imread(path_gambar)
```

Tahapan:
- membaca seluruh file gambar
- menyimpan gambar ke dalam list

---

# 3. Preprocessing Citra

Tahap preprocessing dilakukan untuk:
- resize gambar menjadi 720x720
- normalisasi nilai pixel

```python
cv2.resize(img, (720, 720))
```

```python
cv2.normalize()
```

Tujuan preprocessing:
- menyamakan ukuran gambar
- meningkatkan kualitas data sebelum clustering

---

# 4. Ekstraksi Fitur Warna

Fitur warna diekstrak menggunakan ruang warna HSV:
- Hue
- Saturation
- Value

```python
cv2.cvtColor(gambar, cv2.COLOR_BGR2HSV)
```

Kemudian dihitung nilai rata-rata HSV dari setiap gambar.

Output:
- fitur warna tiap gambar
- tabel fitur warna

---

# 5. Elbow Method

Elbow Method digunakan untuk menentukan jumlah cluster terbaik.

```python
KMeans(n_clusters=k)
```

Visualisasi grafik distortion digunakan untuk mencari titik siku (elbow point).

---

# 6. K-Means Clustering

Setelah nilai k ditentukan, dilakukan proses clustering menggunakan algoritma K-Means.

```python
kmeans.fit(data)
```

Hasil:
- label cluster setiap gambar
- pembagian gambar berdasarkan cluster

---

# 7. Evaluasi Clustering

Evaluasi dilakukan menggunakan:
- Silhouette Score

```python
silhouette_score()
```

Tujuan:
- mengukur kualitas cluster
- mengetahui seberapa baik pemisahan antar cluster

---

# 8. Visualisasi Hasil

Hasil clustering divisualisasikan menggunakan matplotlib.

Visualisasi:
- contoh gambar tiap cluster
- jumlah gambar matang dan mentah

---

# 📊 Output Project

## 1. Grafik Elbow Method

Grafik berikut digunakan untuk menentukan jumlah cluster optimal.

![Elbow Method](<img width="713" height="470" alt="Elbow Method" src="https://github.com/user-attachments/assets/aae0fb66-a364-44a8-b85b-994fcca4adef" />
)

---

## 2. Nilai Silhouette Score

Hasil evaluasi clustering menggunakan Silhouette Score.

![Silhouette Score](<img width="458" height="297" alt="Shilhouette Score" src="https://github.com/user-attachments/assets/5f6ca947-5f92-4dcf-a451-21a71dd13e38" />
)

---

## 3. Visualisasi Cluster

Hasil pengelompokan mangga berdasarkan warna dan tingkat kematangan.

![Cluster Result](<img width="863" height="420" alt="Visualisasi Cluster" src="https://github.com/user-attachments/assets/19a054c9-096a-4b8b-9aa5-e99822d62dc0" />
)

---

## 4. Tabel Jumlah Mangga

| Status | Jumlah Gambar |
|--------|---------------|
| Matang | 475 |
| Mentah | 20 |
