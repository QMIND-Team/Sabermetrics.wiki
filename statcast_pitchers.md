## Inputs
**start_day**: First day in query range

Format: String, YYYY-MM-DD

**last_day**: Last day in query range

Format: String, YYYY-MM-DD

**playerID**: MLBAM player ID

Format: Integer

## Outputs

**pitch_type**: Type of pitch (Fastball, Slider etc) in 2 letter code (Ex. FT = Two seam fastball)

**game_date**: date game took place

**release_speed**: velocity out of pitcher's hand

**release_pos_x, release_pos_z**: coordinates of pitch out of pitcher's hand

**player_name**: name of player

**batter**: MLBAM batter ID

**pitcher**: MLBAM pitcher ID

**events**: String of outcome, null if ball or strike or foul, Ex. single, double, walk, strikeout, field_out

**description**: more detailed version of events, includes balls and strikes

**spin_dir**: deprecated, always null for most years

**spin_rate_deprecated**: deprecated, always null for most years

**break_angle_deprecated**: deprecated, always null for most years

**break_length_deprecated**: deprecated, always null for most years

**zone**: MLBAM Gameday strike zone position, numbered 1-14

**des**: Even more detailed version of description, but only on hits, strikeouts and walks

**game_type**: 1-letter code for regular season, preseason, playoffs

**stand**: L or R batter stance

**p_throws**: pitcher throwing arm

**home_team**: 3-letter code for home team name

**away_team**: 3-letter code for away team name








