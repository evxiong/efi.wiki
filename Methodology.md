# EFI (v1.0)

European Football Index, v1.0

EFI is based on FiveThirtyEight’s now-deprecated
[club soccer predictions model](https://fivethirtyeight.com/methodology/how-our-club-soccer-predictions-work/).

v1.0 supports the Big Five European leagues: Premier League (England),
Bundesliga (Germany), La Liga (Spain), Serie A (Italy), and Ligue 1 (France).

## Methodology

Much of the methodology remains similar to FiveThirtyEight’s SPI model as
outlined
[in this article](https://fivethirtyeight.com/methodology/how-our-club-soccer-predictions-work/).

### Key Components

Like FiveThirtyEight’s SPI model, each club has an offensive (OFF) rating and a
defensive (DEF) rating. When combined, these ratings yield an overall EFI
rating.

In v1.0, all ratings are **league-specific**, as relative league strengths have
not been incorporated into the model yet. To avoid confusion, EFI is called
**LFI** (League Football Index) in v1.0.

#### OFF rating

> expected goals scored against average opponent on neutral field, higher is
> better

#### DEF rating

> expected goals conceded against average opponent on neutral field, lower is
> better

#### EFI rating (_LFI_ in v1.0)

> expected percent of points taken against average opponent on neutral field,
> higher is better (0-100)

$$\text{EFI} = 3 * P(\text{Skellam}(\text{OFF}, \text{DEF}) \geq 1) + P(\text{Skellam}(\text{OFF}, \text{DEF}) = 0)$$

### Data

Match data is taken from [FBref](https://fbref.com) and
[FotMob](https://www.fotmob.com/). FBref has xG data on all matches in the
supported leagues from the 2017-18 or 2018-19 season to present. Transfer value
data is taken from [Transfermarkt](https://www.transfermarkt.com/).

### Matches Considered

All non-league matches are currently ignored when computing EFI. This includes
European and domestic cup matches.

> **Why?** Non-league matches usually include clubs from unsupported leagues.
> The model does not have enough data on these unincluded clubs to make the
> match results useful. Furthermore, non-league matches often involve squad
> rotation depending on match importance and relative team strength; to use
> these matches, the model will have to take these factors into account first
> (perhaps in a future version).

### Initialization

Clubs must start a season with initial values for their OFF and DEF ratings.
These initial values depend on their performance in the previous season, as well
as the total preseason market value of the club’s squad.

In the very first season:

- If the club was in the league the previous season, these ratings are
  determined ⅔ by their average goals scored and goals against from the previous
  season, and ⅓ by their preseason transfer values.
- If the club was NOT in the league the previous season, these ratings are
  determined entirely by their preseason transfer values.

In all following seasons:

- If the club was in the league the previous season, these ratings are
  determined ⅔ by their end-of-season OFF and DEF ratings, and ⅓ by their
  preseason transfer values.
- If the club was NOT in the league the previous season, these ratings are
  determined entirely by their preseason transfer values.

For each league, we use simple linear regression on historical data to relate
preseason offensive and defensive market values to end-of-season average goals
for and goals against, respectively. These parameters are then used in the
calculation of initial OFF and DEF ratings.

### Match Predictions

To predict match results, the model first computes the projected goals scored by
each club. It then uses the Skellam distribution with these projected goals as
mean rates to get the match outcome probabilities.

The projected goals scored is equal to the number of goals that would keep the
club’s current OFF rating exactly the same. This number depends on the club’s
recent performances as well as the opponent’s DEF rating, and takes into account
home advantage.

### Match Performance

A club&rsquo;s match performance is dependent on two metrics: adjusted goals
(aG) and expected goals (xG). The actual match score is not directly used.

#### Adjusted goals (aG)

> goals scored, adjusted by match conditions

- After the 70th minute, goals scored when a club is leading have linearly
  decreasing weight from 1 to 0.5 (90+)
- Goals scored when a club has a man advantage count as 0.8x
- All other goals have equally increased weight (1.05) such that total adjusted
  goals roughly equals total goals scored over historical data

#### Expected goals (xG)

> estimated goals that should have been scored from shots taken, provided by
> Opta

#### Composite scores

> average of adjusted goals and expected goals

- For club A in a match between clubs A and B:
  - composite offensive score:
    $\text{Comp}_\text{A\_OFF} = \cfrac{\text{aG}_\text{A} + \text{xG}_\text{A}}{2}$
  - composite defensive score:
    $\text{Comp}_\text{A\_DEF} = \cfrac{\text{aG}_\text{B} + \text{xG}_\text{B}}{2}$

### Updating Ratings

After each match, the club’s OFF and DEF ratings are updated based on how well
they actually performed in comparison to their projected performance. Ratings
consider the club’s performance in the 25 most recent matches **in the current
season only**.

#### Recentness factor

> weight assigned to a match based on how many matches ago it was played
> (decreases linearly from 1 to 0)

The most recent match has a weight of 1, the previous match has a weight of
0.96, and so on until the 25th most recent match has a weight of 0.04. Older
matches do not contribute to the team’s current OFF and DEF ratings.

#### Match performance

$$
\text{MP}_\text{A\_OFF} = \cfrac{\text{Comp}_\text{A\_OFF} - \text{DEF}_\text{B}}{\text{DEF}_\text{B} * 0.424 + 0.548} * (\text{AB} * 0.424 + 0.548) + \text{AB} \pm \text{HA}
$$

- Analogous for defense
- $\text{AB}$ is the league avg goals scored per team per match based on
  historical data
- $\text{HA}$ is the league avg home advantage based on historical data;
  positive if home and computing $\text{MP}_\text{DEF}$ or away and computing
  $\text{MP}_\text{OFF}$; negative otherwise

#### OFF and DEF ratings

$$\text{OFF} = \sum\limits_{i=1}^{25} (\text{MP}_{\text{OFF\_}i} * \text{rf}_i) \div \sum\limits_{i=1}^{25}(\text{rf}_i)$$

$$\text{DEF} = \sum\limits_{i=1}^{25} (\text{MP}_{\text{DEF\_}i} * \text{rf}_i) \div \sum\limits_{i=1}^{25}(\text{rf}_i)$$

### Season Projections

After every match, each league’s remaining matches are simulated 10,000 times to
project finishing positions.

## Implementation

Model data is stored in a DuckDB file locally. An update script
`model/src/efi/update.py` is run daily to retrieve new scores, run the model,
and make new predictions and projections. Updated data is written to a MongoDB
database in the cloud, which the [EFI website](https://plfi.vercel.app) pulls
from.