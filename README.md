# Basketball PCA Analytics

A Python-based basketball analytics project that uses Principal Component Analysis (PCA) and machine learning techniques to analyze NBA player statistics and SportVu tracking data.

## Overview

This project provides tools for:
- Analyzing NBA player statistics using PCA to find similar players
- Processing and visualizing SportVu player tracking data
- Calculating shot difficulty based on defender positioning
- Creating basketball court animations showing player and ball movement
- Using Hidden Markov Models to classify ball states (possession, pass, shoot)
- Calculating team possession rates from tracking data

## Features

### Player Similarity Analysis
- Uses PCA to reduce player statistics to 2D/3D space
- Finds similar players based on their statistical profiles
- Calculates distance metrics between players in PCA space
- Computes "clique scores" to identify groups of similar players

### SportVu Data Analysis
- Fetches real-time tracking data from NBA Stats API
- Tracks ball and player positions throughout game moments
- Calculates ball handler and defender proximity
- Determines shot difficulty using logistic regression

### Visualization
- 2D and 3D scatter plots of player statistics
- Basketball court overlay animations
- Player movement heatmaps
- Ball trajectory tracking

### Advanced Analytics
- Hidden Markov Models for ball state classification
- Team possession rate calculations
- Shot difficulty prediction based on:
  - Defender distance
  - Shot distance from basket
  - Shot clock time
  - Ball handler identity

## Data Files

- `nba_players.json` - NBA player statistics and metadata
- `data.csv` / `opponent_data.csv` - Player statistical data
- `players.p` - Pickled player dictionary
- `encoder.p` - OneHotEncoder for categorical features
- `classifier.p` - Trained logistic regression model for shot difficulty
- `playtypes/*.json` - Play type classifications (isolation, pick and roll, etc.)
- `fullcourt.png` / `fullcourt.svg` - Basketball court image for visualizations

## Requirements

```python
requests
numpy
matplotlib
scikit-learn
hmmlearn
scipy
pandas
pickle
```

## Installation

```bash
# Clone the repository
git clone <repository-url>
cd basketballPCA

# Install dependencies
pip install numpy matplotlib scikit-learn hmmlearn scipy pandas requests
```

## Usage

### Finding Similar Players

```python
import pandas as pd
import json
from sklearn.decomposition import PCA

# Load player data
myjsonresp = json.loads(open('nba_players.json').read())
myheaders = myjsonresp['resultSets'][0]['headers']
actual_data = myjsonresp['resultSets'][0]['rowSet']
player_df = pd.DataFrame(actual_data, columns=myheaders)

# Perform PCA
player_stats = np.array(player_df[['PTS','REB','AST','STL','BLK','TOV','FTA','FG3M']])
player_pca = PCA(n_components=3)
skt = player_pca.fit_transform(player_stats)

# Find similar players
def find_n_closest(player1, n):
    # Returns n most similar players to player1
    pass
```

### Analyzing Ball Movement

```python
from nbamovelib import getBallData, getRawData

# Fetch ball tracking data for a specific game event
GameID = '0021400931'
EventID = 187
ball_data = getBallData(GameID, EventID)

# Get full raw data including player positions
raw_data = getRawData(GameID, EventID)
```

### Calculating Shot Difficulty

```python
import pickle
from nbamovelib import getShotDifficulty

# Load trained model and encoder
encoder = pickle.load(open('encoder.p', 'rb'))
classifier = pickle.load(open('classifier.p', 'rb'))

# Calculate shot difficulty for a sequence of moments
shot_difficulty = getShotDifficulty(shots_possible, encoder, classifier)
```

## Project Structure

```
basketballPCA/
├── README.md
├── nbamovelib.py           # Core library functions
├── Untitled.ipynb          # Player PCA analysis notebook
├── Untitled1.ipynb         # Additional analysis
├── Untitled2.ipynb         # SportVu tracking and animation
├── hello.ipynb             # Test notebook
├── nba_players.json        # Player data
├── data.csv                # Statistical data
├── opponent_data.csv       # Opponent statistical data
├── players.p               # Player dictionary (pickled)
├── encoder.p               # Feature encoder (pickled)
├── classifier.p            # Shot difficulty classifier (pickled)
├── fullcourt.png           # Court image for visualization
├── fullcourt.svg           # Court SVG
├── basic_animation.mp4     # Example animation output
└── playtypes/             # Play type JSON files
    ├── isolation.json
    ├── PRBallHandler.json
    ├── PRRollMan.json
    ├── cut.json
    ├── handoff.json
    ├── misc.json
    ├── offrebound.json
    ├── offscreen.json
    ├── postup.json
    └── transition.json
```

## Key Functions (nbamovelib.py)

- `getBallData(GameID, EventID)` - Fetches ball position tracking data
- `getRawData(GameID, EventID)` - Fetches complete game moment data
- `getShotDifficulty(shots, encoder, classifier)` - Calculates shot difficulty
- `distance(p1, p2)` - Calculates Euclidean distance between two points
- `prepareBallData(ballData)` - Prepares ball tracking data for visualization

## Data Sources

- NBA Stats API (stats.nba.com)
- SportVu player tracking data
- NBA play-by-play event data

## Example Use Cases

1. **Find players similar to LeBron James**
   - Use PCA to identify players with similar statistical profiles

2. **Analyze possession sequences**
   - Track ball handler changes during a play
   - Calculate possession rates by team/player

3. **Evaluate shot quality**
   - Predict shot difficulty based on defensive pressure
   - Analyze shot selection patterns

4. **Create play visualizations**
   - Generate animated basketball court videos
   - Visualize player movement and spacing

## Notes

- This project uses Python 2.x syntax (some print statements without parentheses)
- NBA Stats API endpoints may change over time
- Some API requests may require headers or rate limiting
- SportVu data is only available for games from specific seasons

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

This project is provided as-is for educational and research purposes.

## Author

@epinnock
