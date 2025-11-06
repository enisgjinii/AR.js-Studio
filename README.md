# AR.js Studio

Simple AR.js project. Contains `index.html` and `assets/`.

How to run locally

1. Open `index.html` in a browser that supports WebXR or use a local server:

```sh
# from project root
python3 -m http.server 8000
# then open http://localhost:8000
```

Publishing to GitHub

Automatic (if you have GitHub CLI installed):

```sh
# create repo and push
gh repo create --public --source=. --remote=origin --push -y
```

Manual:

```sh
git remote add origin https://github.com/<your-username>/<repo>.git
git branch -M main
git push -u origin main
```
