# tennis_player_detection

## 🧠 Idea & Use Case

This project is a **computer-vision helper for uncommented tennis matches**, with a focus on **ITF tournaments**.

ITF events often:
- Must be **streamed for free** (most of them),
- Are **not the top priority** compared to ATP/WTA level,
- And therefore usually lack rich overlays, analytics, or commentary.

The goal of this project is to explore how CV + ML can **automatically enhance these low-budget streams**, making them more informative and watchable without requiring a full production crew.

It’s built as a **university project**, so the focus is more on **covering a wide range of techniques** (detection, tracking, scoreboard parsing, basic analytics) than on reaching true real-time performance.

---

## ✅ What It Currently Does

Right now, the system can:

- **Detect and track players**
  - Uses object detection to find both players on court.
  - Tracks their positions over time.

- **Generate per-point heatmaps**
  - For each point, it logs player positions and creates a **heatmap** showing where a player tends to stand/move.

- **Read and process the scoreboard**
  - Parses the on-screen scoreboard (always in the same format).
  - Detects when a **point has finished** based on score changes.
  - Keeps track of the **current score** and **points won per player**.

- **Render score & notifications**
  - Renders the live score (as interpreted by the system).
  - Can notify when a point has ended and update stats accordingly.

⚠️ **Note on performance:**  
The current implementation is **too slow for real-time inference**



## 🌱 What Could Be Added Next

### Evaluation

For now, the system is evaluated manually by a human (me), checking whether the tracking, score updates, and notifications look correct during sample match recordings.

For a more formal evaluation, the system could be tested on a small custom dataset (for proof of concept) and later on a larger annotated dataset for full-scale validation. Possible metrics include:

- **Event Accuracy:** How often the detected events (e.g., game won) match true events.  
- **Scoreboard Text Accuracy:** Correctness of the score progression the system reconstructs.  
- **Label Switching Rate:** Number of times the tracker incorrectly swaps Player A and Player B.  
- **mIoU for Player Bounding Boxes:** Overlap between predicted and manually annotated player locations.  
- **Tracking Completeness:** Percentage of frames where both players are successfully detected.  
- **ID Stability:** How long each player ID persists without unnecessary resets.  
- **Trajectory Smoothness:** Detecting unusually large jumps in player positions indicating instability.  
- **Notification Correctness:** Whether generated notifications are correct and appear at the right moment.

These metrics allow structured evaluation once a small labeled dataset is created, and they scale naturally to larger datasets when the system becomes more mature.

### Potential Extensions

- **Refactoring of the point tracking system** Add more tennis rules to lower the number of operations needed and speed up process
- **Improve player detection** Finetune YOLO model
- **Doubles Support:** Extend tracking from 2 players to 4 players for doubles matches.  
- **Set Notifications:** Add alerts for set completion, not just game wins.  
- **Match Notifications:** Notify when the full match ends with final scores.  
- **Custom Event Alerts:** Allow notifications for break points, streaks, or long rallies.  
- **Event Delivery System:** Send events through sockets/webhooks for real-time updates.  
- **Set Summary via LLM:** Use the point history of a set to generate an automatic commentator-style recap.  
- **Score Progression Insights:** Highlight momentum shifts, comebacks, or scoring streaks.  
