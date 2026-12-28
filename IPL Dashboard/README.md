<div align="center">

# 🏏 IPL Data Analysis Dashboard

### An interactive Power BI dashboard covering every IPL season from 2008 to 2025

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0B3D91?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-FF822A?style=for-the-badge)
![Seasons](https://img.shields.io/badge/Seasons-2008%20--%202025-6B2C91?style=for-the-badge)

*Pick a season, and the whole dashboard updates: winner, runner-up, Orange Cap, Purple Cap, boundaries and the full points table.*

</div>

---

## 📌 Overview

This project is a single-page, fully interactive **Indian Premier League (IPL) dashboard** built in **Power BI**. A season dropdown filters every visual at once, so you can move through 18 seasons of the tournament and see how each one played out, from the champions to the top run-scorer, the top wicket-taker and the final standings.

The dashboard combines match-level data and ball-by-ball data. Custom **DAX measures** drive the headline stats, and team logos and player photos are pulled in dynamically to give it a broadcast-style look.

---

## 🖼️ Dashboard Preview


<div align="center">
<img src="IPL%20Dashboard/dashboard-preview.png" width="90%" alt="IPL dashboard preview"/>
</div>

<p align="center"><i>The dashboard filtered to the 2008 season</i></p>

### 🔍 Sample View: IPL 2008

Here is what the dashboard shows when the season slicer is set to **2008**:

| Metric | Result |
|---|---|
| 🏆 Season Winner | Rajasthan Royals |
| 🥈 Runner-Up | Chennai Super Kings |
| 🟠 Orange Cap | SE Marsh (Punjab Kings), 616 runs |
| 🟣 Purple Cap | Sohail Tanvir (Rajasthan Royals), 22 wickets |
| 4️⃣ Most Fours | G Gambhir (Delhi Capitals), 68 fours |
| 6️⃣ Most Sixes | ST Jayasuriya (Mumbai Indians), 31 sixes |
| 📊 Season Totals | 58 matches · 8 teams · 9 venues · 1,703 fours · 623 sixes · 6 centuries · 83 half-centuries |

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎚️ **Season Slicer** | Single-select dropdown that filters every visual on the page |
| 🏆 **Season Winner & Runner-Up** | Champion and finalist for the selected season, shown with team logos |
| 📊 **Season KPI Strip** | Total Matches, Teams, Venues, 4s, 6s, Centuries and Half Centuries |
| 🟠 **Orange Cap Stats** | Top run-scorer of the season with player photo, runs and team |
| 🟣 **Purple Cap Stats** | Top wicket-taker of the season with player photo, wickets and team |
| 4️⃣ **Most Fours by a Player** | Player who hit the most fours, with team and the season's total fours |
| 6️⃣ **Most Sixes by a Player** | Player who hit the most sixes, with team and the season's total sixes |
| 📋 **Points Table** | Logo, matches played, won, lost, tied, no result and points for every team |
| 🎨 **Custom Design** | Rounded panels, team and player imagery, a sidebar with source and social links |

---

## 🗺️ Dashboard Layout

```
┌──────────────┬───────────────────────────────────────────────────────┐
│              │                  IPL DATA ANALYSIS                    │
│   IPL Logo   ├───────────────────────┬──────────────────┬────────────┤
│              │    Season Winner 🏆   │  Runner-Up 🥈    │  Season    │
│ Data Source  │                       │                  │  Slicer    │
│  (Cricbuzz)  ├───────────────────────┴──────────────────┴────────────┤
│              │  Matches │ Teams │ Venues │ 4s │ 6s │ 100s │ 50s      │
│  Follow Me   ├───────────────────┬──────────────────┬────────────────┤
│  (GitHub /   │  Orange Cap 🟠    │  Purple Cap 🟣   │                │
│  Instagram)  │  Stats            │  Stats           │  Points Table  │
│              ├───────────────────┼──────────────────┤                │
│              │  Most Fours       │  Most Sixes      │                │
│              │                   │                  │                │
└──────────────┴───────────────────┴──────────────────┴────────────────┘
```

---

## 🧱 Data Model

The report is built on three tables:

| Table | Purpose |
|---|---|
| `ipl_matches_data` | Match-level data: season, teams, results and match outcomes |
| `ball_by_ball_data` | Delivery-level data used for runs, wickets, fours, sixes and milestones |
| `teams_data` | Team lookup with team names and logo image URLs |

<details>
<summary><b>📐 DAX measures used (click to expand)</b></summary>

<br>

**`ipl_matches_data`**
- `Total Matches`, `Total Teams`, `Total 4s`, `Total 6s`, `Half Centuries`
- `Matches Played`, `Matches Won`, `Matches Lost`, `Tie`, `No Result`
- `Runner Up`, `Runner Up Team Logo`, `Season Winner Logo`

**`ball_by_ball_data`**
- `Season Winner`, `Points`, `Centuries`, `Total Venues`, `Total Fours`, `Total Sixes`
- `Orange Cap Holder`, `Orange Cap Runs`, `Orange Cap Team`, `Orange Cap Holder Image`
- `PurpleCapHolder`, `PurpleCapWicketCount`, `PurpleCapTeam`, `PurpleCapImage`
- `Most Fours by a Player`, `Most Fours by a Player Team Name`, `Most Fours by a Player Image`
- `Most Six by a Player`, `Most Sixes by a Player Team Name`, `Most Sixes by a Player Image`

</details>

---

## 🛠️ Tech Stack

- **Power BI Desktop** for report design and interactivity
- **DAX** for measures such as the cap holders, boundary leaders, season winners and points
- **Data modeling** with relationships between the match, ball-by-ball and team tables
- **Conditional imagery** using dynamic image URLs for team logos and player photos

---

## 📂 Repository Structure

```
IPL Dashboard/
├── dashboard.pbix        # Power BI report file
├── Images Used/          # Logos, icons and images used in the dashboard
└── README.md             # Project documentation
```

---

## 🚀 How to Use

1. **Clone or download** this repository
   ```bash
   git clone https://github.com/Arvind-432/Data-Analysis-Project.git
   ```
2. Open `IPL Dashboard/dashboard.pbix` in the latest version of **Power BI Desktop**.
3. Use the **season dropdown** (top right) to switch between IPL seasons.
4. Click any visual to cross-filter the rest of the page.

> 💡 If the dashboard asks you to refresh or re-point the data source, go to **Home → Transform data → Data source settings** and update the file paths to your local copy of the data.

---

## 📊 Questions This Dashboard Answers

- Who won the IPL in a given season, and who finished as runner-up?
- Who won the Orange Cap and the Purple Cap, and for which team?
- Who hit the most fours and the most sixes in a season?
- How many matches, teams, venues, boundaries, centuries and fifties did a season have?
- How did every team perform: matches won, lost, tied, no result and total points?

---

## 🔮 Future Improvements

- [ ] Add a multi-season comparison page
- [ ] Add venue-wise and city-wise analysis
- [ ] Add team head-to-head records
- [ ] Add bowling economy and strike-rate insights
- [ ] Publish to Power BI Service with a live link

---

## 📚 Data Source

Data gathered from **Cricbuzz**. All team logos and player images belong to their respective owners and are used here for educational and portfolio purposes only.

---

## 👤 Author

**Arvind**

[![GitHub](https://img.shields.io/badge/GitHub-Arvind--432-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Arvind-432)
[![Instagram](https://img.shields.io/badge/Instagram-arvind.0825-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/arvind.0825)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

*Made with ❤️ and Power BI*

</div>
