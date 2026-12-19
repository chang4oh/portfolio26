# Chang Oh — Research & Software Portfolio

A responsive personal portfolio highlighting my graduate computer science research at Texas State University and selected software projects.

## Focus

- Interactive drone light shows and real-time swarm simulation
- Computer vision, graphics, and image processing
- Real-time messaging and software verification

## Run Locally

No compilation or package installation is required. Clone the repository and serve the static files using Python:

```bash
git clone https://github.com/chang4oh/portfolio26.git
cd portfolio26
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Project Structure

- `index.html` — portfolio content, project links, and research overview
- `styles.css` — responsive layout, typography, and mobile styles
- `header-image.jpg` — profile image
- `favicon-v2.png` — browser icon

The page preserves the Vercel Analytics and Speed Insights scripts from the original portfolio. These endpoints are provided by Vercel rather than the local development server.

The drone-font illustration is based on the three-row aerial font in [drone-show-crazyswarm2](https://github.com/chang4oh/drone-show-crazyswarm2), not a photograph of a physical flight. [rlsms](https://github.com/chang4oh/rlsms) is a separate C++ ticker simulator.

## Author

Chang Oh | [GitHub](https://github.com/chang4oh) | [LinkedIn](https://linkedin.com/in/chang-oh)
