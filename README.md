<p align="center">
  <img src="https://raw.githubusercontent.com/Gyan-Ranjan-01/Gyan-Ranjan-01/main/assets/gyan-header.svg" width="100%" alt="Gyan Ranjan — Computer vision, applied AI and full-stack development">
</p>

I’m a B.Tech student in Information Technology at **IIEST Shibpur**. I build backend services for AI applications, from searching codebases to turning photographs into interactive 3D scenes.

**Open to Summer 2027 internships** in backend engineering and applied ML · [LinkedIn](https://www.linkedin.com/in/gyan-ranjan-)

## Selected work

### [RepoMind](https://github.com/Gyan-Ranjan-01/RepoMind) · Code search

Ask “Where does this app check permissions?” RepoMind searches a repository using several versions of the question, then streams an answer with source file references.

`Python` `FastAPI` `Qdrant` · [Retrieval pipeline](https://github.com/Gyan-Ranjan-01/RepoMind/blob/main/backend/helpers/rag.py) · [Chat endpoint](https://github.com/Gyan-Ranjan-01/RepoMind/blob/main/backend/routes/chat.py)

### [PINN-Depth](https://github.com/Gyan-Ranjan-01/pinn-depth) · Computer vision

A physics-informed neural network uses atmospheric scattering to estimate relative depth from a single photo. A WebGL viewer turns the depth map into a 3D surface you can rotate.

<p align="center">
  <img src="https://raw.githubusercontent.com/Gyan-Ranjan-01/pinn-depth/main/samples/garden.jpg" width="48%" alt="Original photograph of a garden">
  <img src="https://raw.githubusercontent.com/Gyan-Ranjan-01/pinn-depth/main/results/thermal_flir_msx.jpg" width="48%" alt="Estimated relative depth of the same garden in false color">
  <br>
  <sub>Original photograph (left) and estimated relative depth (right)</sub>
</p>

`PyTorch` `WebGL` · [Network architecture](https://github.com/Gyan-Ranjan-01/pinn-depth/blob/main/pinn_depth/models/pinn_net.py) · [3D renderer](https://github.com/Gyan-Ranjan-01/pinn-depth/blob/main/web/js/hologram3d.js)

### [DocOnCall](https://github.com/Gyan-Ranjan-01/DocOnCall) · Healthcare backend

My team and I built this educational prototype at HackSprint 2025. Doctors manage appointment requests from their dashboard. Patients can book visits and explore AI-generated summaries of sample PDF reports.

`Node.js` `Express` `MongoDB` · [Doctor and appointment schema](https://github.com/Gyan-Ranjan-01/DocOnCall/blob/main/models/doctor.js)
