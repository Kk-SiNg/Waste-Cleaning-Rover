# Path Planning - Nav2 TEB

**Owner:** Software Team

Planner stack:

- Global: NavFn (A* on 2D costmap)
- Local: TEB (Timed Elastic Band) - better than DWA for dynamic obstacles
- Costmap: Static map + obstacle inflation + dynamic obstacle layer

Config: config/nav2/nav2_params.yaml
