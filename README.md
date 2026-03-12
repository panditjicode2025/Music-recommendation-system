# Music Recommendation System

An audio feature-based music recommendation system using StandardScaler normalization and cosine similarity on Spotify track data.

## 🎯 Overview

This project recommends similar songs based on audio features like danceability, energy, tempo, and acousticness. It normalizes features using StandardScaler and calculates similarity using cosine similarity.

## ✨ Features

- **Audio Feature-Based**: Uses 9 Spotify audio features
- **StandardScaler Normalization**: Normalizes features for better comparison
- **Cosine Similarity**: Measures track similarity
- **Large Dataset**: 114,000+ Spotify tracks
- **Multi-Genre**: Covers various music genres

## 📊 Dataset

**Spotify Tracks Dataset**
- **Source**: [Kaggle - Spotify Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
- **Size**: 114,000 tracks
- **Audio Features**: danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness, valence, tempo
- **Metadata**: track_id, artists, album_name, track_name, popularity, duration_ms, track_genre

**Download Instructions**: See `data/README.md`

## 🚀 Installation

```bash
# Clone repository
git clone https://github.com/yourusername/music-recommendation-system.git
cd music-recommendation-system

# Install dependencies
pip install -r requirements.txt

# Download dataset (see data/README.md)
```

## 💻 Usage

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.metrics.pairwise import cosine_similarity

# Load data
df = pd.read_csv("data/dataset.csv")

# Define features
features = ['danceability', 'energy', 'loudness', 'speechiness', 
            'acousticness', 'instrumentalness', 'liveness', 'valence', 'tempo']

# Scale features
scaler = StandardScaler()
scaled_features = scaler.fit_transform(df[features])

# Calculate similarity
similarity_matrix = cosine_similarity(scaled_features)

# Get recommendations
def recommend(song_index, n=10):
    similar_indices = similarity_matrix[song_index].argsort()[-n-1:-1][::-1]
    return df.iloc[similar_indices][['track_name', 'artists']]
```

## 🔧 How It Works

1. **Feature Selection**: Select 9 audio features
2. **Normalization**: Use StandardScaler to normalize features
3. **Similarity Calculation**: Use cosine similarity
4. **Recommendation**: Return top N most similar tracks

## 🎵 Audio Features

- **danceability**: How suitable for dancing (0-1)
- **energy**: Intensity and activity (0-1)
- **loudness**: Overall loudness in dB
- **speechiness**: Presence of spoken words (0-1)
- **acousticness**: Confidence of acoustic (0-1)
- **instrumentalness**: No vocals prediction (0-1)
- **liveness**: Audience presence (0-1)
- **valence**: Musical positivity (0-1)
- **tempo**: BPM (beats per minute)

## 🛠️ Technologies

- Python 3.7+
- Pandas
- Scikit-learn
- Jupyter Notebook

## 📝 License

MIT License

## 🙏 Acknowledgments

- Spotify dataset from Kaggle
- Scikit-learn library
