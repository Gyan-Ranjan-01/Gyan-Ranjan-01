# Gyan Ranjan

**Computer vision · Applied machine learning · Full-stack development**

I build models and the tools people use to explore their predictions. My work spans single-image depth estimation, river forecasting, and search across codebases.

## [PINN-Depth](https://github.com/Gyan-Ranjan-01/pinn) · From one photograph to 3D

| Original photograph | Relative depth · Ironbow | Relative depth · Rainbow |
| :---: | :---: | :---: |
| ![Garden with tulips in the foreground](https://raw.githubusercontent.com/Gyan-Ranjan-01/pinn/main/samples/garden.jpg) | ![Ironbow depth map with bright foreground flowers and dark sky](https://raw.githubusercontent.com/Gyan-Ranjan-01/pinn/main/results/thermal_flir_msx.jpg) | ![Rainbow depth map showing the separation of flowers and distant trees](https://raw.githubusercontent.com/Gyan-Ranjan-01/pinn/main/results/test_garden_rainbow_msx.jpg) |

The two maps show the same prediction in different colors. The bright foreground flowers are closer to the camera than the dark trees in the background.

I combined a **ResNet encoder and feature pyramid decoder** with an atmospheric scattering model to estimate relative depth from a single outdoor image. A **WebGL** viewer turns the prediction into a textured 3D surface or a point cloud you can rotate.

[PyTorch model](https://github.com/Gyan-Ranjan-01/pinn/blob/main/pinn_depth/models/pinn_net.py) · [Physics constraints](https://github.com/Gyan-Ranjan-01/pinn/tree/main/pinn_depth/physics) · [WebGL renderer](https://github.com/Gyan-Ranjan-01/pinn/blob/main/web/js/hologram3d.js)

## Selected projects

| Project | What it does |
| --- | --- |
| [**JalSanket**](https://github.com/Gyan-Ranjan-01/SevaHackathon-JalSankat) | Forecasts river discharge one to three days ahead and translates flood risk into multilingual village alerts for Bihar and West Bengal. |
| [**AgentTower**](https://github.com/Gyan-Ranjan-01/AgentTower) | Tracks AI agent activity across frameworks so developers can inspect runs and review policy decisions. |
| [**RepoMind**](https://github.com/Gyan-Ranjan-01/RepoMind) | Answers questions about public GitHub repositories with citations to the relevant source files. |
| [**Timetable Optimizer**](https://github.com/Gyan-Ranjan-01/Routine-Generator-CP-SAT) | Uses Google OR-Tools CP-SAT to schedule university classes around faculty, room, and time constraints. |

[LinkedIn](https://www.linkedin.com/in/gyan-ranjan-) · [All repositories](https://github.com/Gyan-Ranjan-01?tab=repositories)
