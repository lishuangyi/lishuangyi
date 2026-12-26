### Hi, I'm Shuangyi 👋

I build models for things that are hard to predict or control: power grids, batteries, robots and simulated cars. Then I check whether they beat the simplest thing that could work. Sometimes they don't, and that goes in the README too.

#### Things I've built

⚡ **[weather-driven-outage-risk-forecasting](https://github.com/lishuangyi/weather-driven-outage-risk-forecasting)**<br>
Will the power go out in the next 48 hours? Weather forecasts, radar and outage history go in, and a risk estimate for AI data centers comes out. It began as a team entry to Huawei Tech Arena 2026 (3rd place 🥉).<br>
*What surprised me:* "nothing will change" is a tough forecast to beat. On the 48-hour task, XGBoost alone couldn't clearly beat it. An ensemble with a GRU network did.

🔋 **[bess-da-arbitrage](https://github.com/lishuangyi/bess-da-arbitrage)**<br>
A battery trading on the German power markets, replayed second by second over 1,413 days. The optimizer only sees one day at a time, so it empties the battery almost every night. I added a reinforcement learning layer that decides how much to keep.<br>
*What surprised me:* the layer earns €35–38 more per day than the optimizer alone, but always keeping 1 MWh earns another €11–13 on top.

🤖 **[bess-dispatch-copilot](https://github.com/lishuangyi/bess-dispatch-copilot)**<br>
A small language model on a 6 GB GPU, put in charge of a simulated grid battery. It picks the strategy and explains why. Ordinary code does the maths and can veto it. Over 546 replayed days with 36 injected faults, no unsafe action got through. On its own it earned about the same as repeating one fixed strategy. With a few simple rules advising it, it kept up with those rules, but didn't clearly beat them.<br>
*What surprised me:* the model read outage notices better than my rules did, but its mistakes were worse. When unsure, the rules ask a person. When the model got one wrong, it usually just carried on. So it doesn't get to act on messages.

#### Also in the workshop

🚗 Teaching a pretrained driving model with reinforcement learning in the CARLA simulator. It hit fewer things, but also finished less of its route.

🦾 A simulated robot arm that learns to do its job while a second agent keeps pushing it.

#### Usually open on my screen

Python · PyTorch · XGBoost · Ray RLlib · Polars · DuckDB · MuJoCo · CARLA

Electrical engineer by training. I used to design controllers for electric vehicles.

Ideas, questions or a baseline that beats mine? Open an issue. You can also find me on [LinkedIn](https://www.linkedin.com/in/shuangyi-li-98a5bb207).
