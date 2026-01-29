# TradingView Watchlist Alert - Strong Move + Historical Level Check

A Pine Script indicator that detects strong price moves and validates them against historical price levels. Designed for watchlist scanning via TradingView alerts.

## How It Works

### Step 1: Detect Strong Move
The indicator monitors for significant price moves using one of two methods:

**ATR Method (Default):**
- Calculates the Average True Range (ATR)
- Triggers when the candle body or range exceeds ATR × multiplier (default 1.5x)

**Volume+Move Method:**
- Calculates volume moving average
- Triggers when volume exceeds the SMA × multiplier AND the candle shows clear directional movement

### Step 2: Historical Level Validation
Once a strong move is detected:
- Gets the current closing price
- Checks daily timeframe data over a configurable lookback period (default 30 days)
- Verifies if ANY daily candle closed at or beyond this price level
- Only triggers an alert if no daily close touched this level in the lookback period

### Step 3: Alert
If both conditions are met:
- Visual marker appears on chart (triangle up/down)
- Background color highlights the signal bar
- Alert condition triggers for watchlist scanning

## Installation

1. Open TradingView and go to the Pine Editor (bottom panel)
2. Create a new indicator script
3. Delete any default code and paste the contents of `strong_move_alert.pine`
4. Click "Save" and give it a name
5. Click "Add to Chart"

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| **Detection Method** | ATR | Choose between "ATR" or "Volume+Move" detection |
| **Direction Filter** | Both | Filter for "Upside", "Downside", or "Both" signals |
| **Lookback Days** | 30 | Minimum days since price was at this level |
| **Price Buffer %** | 0.1 | Buffer zone around price level (accounts for minor differences) |

### ATR Method Settings
| Setting | Default | Description |
|---------|---------|-------------|
| **ATR Period** | 14 | Period for ATR calculation |
| **ATR Multiplier** | 1.5 | Candle must exceed ATR × this value |

### Volume+Move Method Settings
| Setting | Default | Description |
|---------|---------|-------------|
| **Volume SMA Period** | 20 | Period for volume SMA calculation |
| **Volume Multiplier** | 2.0 | Volume must exceed SMA × this value |
| **Min Body % of Range** | 0.5 | Minimum candle body as % of total range |

### Visual Settings
| Setting | Default | Description |
|---------|---------|-------------|
| **Show Background Highlight** | true | Highlight signal bars with background color |
| **Upside Signal Color** | Green | Color for bullish signals |
| **Downside Signal Color** | Red | Color for bearish signals |

## Setting Up Alerts

### Single Symbol Alert
1. Add the indicator to your chart
2. Right-click on the indicator name in the chart's indicator list
3. Select "Add Alert on Strong Move + Historical Level Alert..."
4. Choose your condition:
   - **Strong Move Upside** - Only bullish signals
   - **Strong Move Downside** - Only bearish signals
   - **Strong Move Any Direction** - Both directions
5. Configure alert settings (notifications, expiration, etc.)
6. Click "Create"

### Watchlist Alert (Multiple Symbols)
1. Create alerts as above for each symbol in your watchlist
2. Or use TradingView's "Any alert()" function on a watchlist:
   - Add the indicator to a chart
   - Create an alert with "Any alert()" condition
   - Apply to your watchlist

## Understanding the Info Table

The indicator displays a small info table in the top-right corner showing:
- **Detection**: Current detection method
- **ATR**: Current ATR value
- **Vol Ratio**: Current volume vs SMA ratio
- **Daily Bars**: Number of daily bars stored for lookback
- **Lookback**: Configured lookback period
- **Direction**: Current direction filter

## Repainting Prevention

The indicator uses `barstate.isconfirmed` to only generate signals on confirmed (closed) bars. This prevents repainting and ensures alerts are reliable.

## Limitations

- Pine Script has a maximum lookback of ~500 bars; this is sufficient for the default 30-day lookback on daily data
- Historical level checking begins once enough daily data has been collected (equal to lookback period)
- Multi-timeframe data requests may have slight delays on initial load

## Example Use Cases

1. **Breakout Detection**: Find stocks breaking to new price levels with strong momentum
2. **Reversal Scanning**: Identify symbols making strong moves into historically untouched territory
3. **Volume Spike Alerts**: Catch unusual volume events combined with price breakouts

## Troubleshooting

**No signals appearing:**
- Ensure you have enough historical data loaded
- Check that your direction filter matches the market movement
- Try lowering the ATR multiplier or volume multiplier for more sensitivity

**Too many signals:**
- Increase the ATR multiplier or volume multiplier
- Increase the lookback days to require more "fresh" levels
- Narrow the direction filter

**Signals appearing on every bar:**
- Increase the price buffer percentage
- This indicates the lookback period may be too short or buffer too tight

## License

This script is provided under the Mozilla Public License 2.0.
