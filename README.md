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

---

## Author & maintainer

**Enis Gjini** — Full-Stack Engineer & founder of [ANEN Builds](https://anenbuilds.com)  
Kosovo · Available worldwide

I build software for products that don't fit into templates — real-time 3D configurators, custom commerce platforms, business software and AI-powered tools — from the first interface to the infrastructure behind it.

**AR.js Studio** is part of my project portfolio. See [AUTHOR.md](AUTHOR.md) for my full profile.

[GitHub](https://github.com/enisgjinii) · [Portfolio](https://enis-gjini.framer.website/) · [ANEN Builds](https://anenbuilds.com) · [LinkedIn](https://linkedin.com/in/enisgjinii) · [hello@enis.dev](mailto:hello@enis.dev)
