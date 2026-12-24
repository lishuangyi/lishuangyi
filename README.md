### Hi, I'm Shuangyi 👋

I build models for things that are hard to predict or control: power grids, batteries, robots and simulated cars. Then I check whether they beat the simplest thing that could work. Sometimes they don't, and that goes in the README too.

#### Things I've built

⚡ **[weather-driven-outage-risk-forecasting](https://github.com/lishuangyi/weather-driven-outage-risk-forecasting)**<br>
Will the power go out in the next 48 hours? Weather forecasts, radar and outage history go in, and a risk estimate for AI data centers comes out. It began as a team entry to Huawei Tech Arena 2026 (3rd place 🥉).<br>
*What surprised me:* "nothing will change" is a tough forecast to beat. XGBoost alone barely managed it on the 48-hour task. Blending it with a GRU network made the difference.

🔋 **[bess-da-arbitrage](https://github.com/lishuangyi/bess-da-arbitrage)**<br>
A battery trading on the German power markets, replayed second by second over 1,413 days. The optimizer only sees one day at a time, so it empties the battery almost every night. I added a reinforcement learning layer that decides how much to keep.<br>
*What surprised me:* the layer earns €35–38 more per day than the optimizer alone, but always keeping 1 MWh earns another €11–13 on top.

#### Also in the workshop

🚗 Teaching a pretrained driving model with reinforcement learning in the CARLA simulator. It hit fewer things, but also finished less of its route.

🦾 A simulated robot arm that learns to do its job while a second agent keeps pushing it.

#### Usually open on my screen

Python · PyTorch · XGBoost · Ray RLlib · Polars · DuckDB · MuJoCo · CARLA

Electrical engineer by training. I used to design controllers for electric vehicles.

Ideas, questions or a baseline that beats mine? Open an issue. You can also find me on [LinkedIn](https://www.linkedin.com/in/shuangyi-li-98a5bb207).
