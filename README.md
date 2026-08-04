# CINEMATCH
A recommendation website using Data Science, Machine Learning, and NLP to suggest movies, web series, anime, and related news. 

### What does it do?
Either type an imaginary plot to get the best match, or select a movie and get similar movies, **with percentage of every single genre present in it**.

### Website's Frontend User Interface:
![img](project_imgs/app_img.png)

### Working of recommendation system:
![working](project_imgs/fusinator_explaination.png)
Custom ensembled model is designed and trained so that we can overcome the problem of having very limited amount of data for training.
For searching similar movies, content based filtering has been used using the concept of **Cosine Similarity**.

### How to run it on the local machine?

> **Recommended:** Use **Python 3.12** for best compatibility with all dependencies.

**One-time setup (do these only once):**

1. Clone the repository:
```
git clone https://github.com/kartiksharma/CineMatch.git
```
2. Open a terminal inside the project folder and install Python dependencies:
```
py -3.12 -m pip install -r requirements.txt
```
3. Download **both** spaCy language models required by the project:
```
py -3.12 -m spacy download en_core_web_sm
py -3.12 -m spacy download en_core_web_lg
```
4. Make sure **Node.js** with npm is installed on your computer.
5. Install Node.js packages:
```
npm install
```
If you get an execution policy error on Windows PowerShell, use:
```
powershell -ExecutionPolicy Bypass -Command "npm install"
```

**Every time you want to run the project (open 3 separate terminals):**

6. **Terminal 1** — Run Flask API for genre prediction (Port 5000):
```
cd Flask_api
py -3.12 app.py
```
Wait until you see: `Running on http://127.0.0.1:5000`

7. **Terminal 2** — Run Flask API for movie matching (Port 6000):
```
cd Flask_api
py -3.12 app2.py
```
Wait until you see: `Running on http://127.0.0.1:6000`

8. **Terminal 3** — Run the Node.js web server (Port 8080):
```
node index.js
```
Wait until you see: `Server running at http://localhost:8080`

9. Open your browser and go to:
```
http://localhost:8080
```
Now the web app is ready to use! Enjoy finding movies and web series of your type. 🎬

> **Note:** You may see some `InconsistentVersionWarning` messages from scikit-learn — these are harmless warnings and the app will work fine.

### Data collection:
Data has been collected from [Rotten tomatoes](https://www.rottentomatoes.com/) and [IMDB](https://www.imdb.com/). Synopsis and plot of over 600 movies and webseries have been collected.

### Further improvements:
Neural networks can be used on big datasets to get better classification model. Pretrained models can be used to leverage the power of transfer learning, to get better results in less amount of data.

### Author:
Built by **Kartik Sharma**

