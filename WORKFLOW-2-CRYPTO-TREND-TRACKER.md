# 📈 Workflow 2: Cryptocurrency Trend Tracker
## Real-Time Market Intelligence System

### 🎯 **Objective**
Build an advanced workflow that monitors cryptocurrency markets, calculates trends, detects significant price movements, and generates intelligent alerts. This introduces API data processing, mathematical calculations, and conditional logic.

---

## 🏗️ **Workflow Architecture**

```
Interval Trigger → HTTP Request → Set Node → Code Node → IF Node → Set Node (Alert)
     ↓              ↓            ↓         ↓         ↓           ↓
   Every 5min    Fetch Prices   Process   Calculate  Check      Generate
                                           Trends    Threshold   Report
```

---

## 📋 **Step-by-Step Instructions**

### **Step 1: Create Interval Trigger**
1. Add an "Interval" trigger node
2. Configure:
   - **Interval**: `5 minutes`
   - **Run immediately**: `Yes`

**💡 Learning Point:** Interval triggers enable automated, scheduled workflows!

---

### **Step 2: Fetch Cryptocurrency Data**
1. Connect Interval to "HTTP Request" node
2. Configure:
   - **Method**: `GET`
   - **URL**: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum,cardano,solana,polygon&vs_currencies=usd,mxn&include_24hr_change=true&include_market_cap=true`
   - **Headers**: Add header
     - **Name**: `Accept`
     - **Value**: `application/json`

**💡 Learning Point:** CoinGecko API provides comprehensive crypto data without authentication!

---

### **Step 3: Process Raw Data (Set Node)**
1. Connect HTTP Request to "Set" node
2. Add values to structure the data:
   - **Name**: `timestamp`
   - **Value**: `{{ $now.format('YYYY-MM-DD HH:mm:ss') }}`
3. Add Bitcoin data:
   - **Name**: `bitcoin_usd`
   - **Value**: `{{ $json.bitcoin.usd }}`
4. Add Bitcoin change:
   - **Name**: `bitcoin_24h_change`
   - **Value**: `{{ $json.bitcoin.usd_24h_change }}`
5. Add Ethereum data:
   - **Name**: `ethereum_usd`
   - **Value**: `{{ $json.ethereum.usd }}`
6. Add all cryptos array:
   - **Name**: `all_cryptos`
   - **Value**: `{{ $json }}`

**💡 Learning Point:** Structure complex API responses into manageable data formats!

---

### **Step 4: Advanced Market Analysis (Code Node)**
1. Connect Set node to "Code" node
2. Select **"Python"** as the programming language
3. Select "Run Once for All Items"
4. Add this comprehensive analysis code:

```python
from datetime import datetime

# Get the current data
data = items[0]['json']
cryptos = data['all_cryptos']

# Define crypto IDs for analysis
crypto_ids = ['bitcoin', 'ethereum', 'cardano', 'solana', 'polygon']

# Analyze each cryptocurrency
analysis = []
for crypto_id in crypto_ids:
    crypto = cryptos[crypto_id]
    
    # Calculate trend strength
    change_24h = crypto.get('usd_24h_change', 0)
    trend_strength = 'neutral'
    trend_direction = 'stable'
    
    if abs(change_24h) > 10:
        trend_strength = 'strong'
    elif abs(change_24h) > 5:
        trend_strength = 'moderate'
    elif abs(change_24h) > 1:
        trend_strength = 'weak'
    
    if change_24h > 0:
        trend_direction = 'bullish'
    elif change_24h < 0:
        trend_direction = 'bearish'
    
    # Market cap analysis
    market_cap = crypto.get('usd_market_cap', 0)
    market_size = 'small'
    if market_cap > 100_000_000_000:  # >100B
        market_size = 'mega'
    elif market_cap > 50_000_000_000:  # >50B
        market_size = 'large'
    elif market_cap > 10_000_000_000:  # >10B
        market_size = 'medium'
    
    # Determine risk level and alert status
    abs_change = abs(change_24h)
    risk_level = 'high' if abs_change > 15 else 'medium' if abs_change > 8 else 'low'
    alert_worthy = abs_change > 8
    
    analysis.append({
        'name': crypto_id,
        'price_usd': crypto['usd'],
        'price_mxn': crypto.get('mxn', 0),
        'change_24h': change_24h,
        'market_cap': market_cap,
        'trend_strength': trend_strength,
        'trend_direction': trend_direction,
        'market_size': market_size,
        'alert_worthy': alert_worthy,
        'risk_level': risk_level
    })

# Generate market summary
total_change = sum(abs(crypto['change_24h']) for crypto in analysis)
avg_volatility = total_change / len(analysis)
alert_count = sum(1 for crypto in analysis if crypto['alert_worthy'])

# Find strongest and weakest performers
strongest_performer = max(analysis, key=lambda x: x['change_24h'])
weakest_performer = min(analysis, key=lambda x: x['change_24h'])

# Determine market mood
if avg_volatility > 8:
    market_mood = 'volatile'
elif avg_volatility > 4:
    market_mood = 'active'
else:
    market_mood = 'calm'

market_summary = {
    'timestamp': data['timestamp'],
    'total_cryptos_analyzed': len(analysis),
    'average_volatility': round(avg_volatility, 2),
    'alert_count': alert_count,
    'market_mood': market_mood,
    'strongest_performer': strongest_performer,
    'weakest_performer': weakest_performer
}

return [{
    'json': {
        'raw_data': data,
        'crypto_analysis': analysis,
        'market_summary': market_summary,
        'generated_at': datetime.now().isoformat()
    }
}]
```

**💡 Learning Point:** Python code nodes enable sophisticated data science calculations with clean, readable syntax perfect for financial analysis!

---

### **Step 5: Alert Logic (IF Node)**
1. Connect Code node to "IF" node
2. Configure condition:
   - **Value 1**: `{{ $json.market_summary.alert_count }}`
   - **Operation**: `larger`
   - **Value 2**: `0`

**💡 Learning Point:** IF nodes create conditional workflows based on your data!

---

### **Step 6: Generate Alert Report (Set Node - True Branch)**
1. Connect the "true" output of IF node to a new "Set" node
2. Configure alert data:
   - **Name**: `alert_type`
   - **Value**: `Market Alert`
3. Add alert message:
   - **Name**: `alert_message`
   - **Value**: `{{ "🚨 CRYPTO ALERT: " + $json.market_summary.alert_count + " cryptocurrencies showing significant movement! Market mood: " + $json.market_summary.market_mood.toUpperCase() }}`
4. Add detailed report:
   - **Name**: `detailed_report`
   - **Value**: `{{ "📈 Best: " + $json.market_summary.strongest_performer.name + " (+" + $json.market_summary.strongest_performer.change_24h.toFixed(2) + "%)\n📉 Worst: " + $json.market_summary.weakest_performer.name + " (" + $json.market_summary.weakest_performer.change_24h.toFixed(2) + "%)\n📊 Avg Volatility: " + $json.market_summary.average_volatility + "%" }}`
5. Add specific alerts:
   - **Name**: `high_risk_cryptos`
   - **Value**: `{{ $json.crypto_analysis.filter(c => c.risk_level === 'high').map(c => c.name + ": " + c.change_24h.toFixed(2) + "%").join(", ") }}`

---

### **Step 7: No Alert Path (Set Node - False Branch)**
1. Connect the "false" output of IF node to another "Set" node
2. Configure normal report:
   - **Name**: `status`
   - **Value**: `Normal Market Activity`
3. Add summary:
   - **Name**: `summary`
   - **Value**: `{{ "✅ All cryptocurrencies showing normal volatility. Average change: " + $json.market_summary.average_volatility + "%. Market mood: " + $json.market_summary.market_mood }}`

---

## 🧪 **Testing Your Workflow**

1. Click "Execute Workflow" to test immediately
2. Check the data flow through each node
3. Verify both alert and no-alert paths work
4. Let it run for a few cycles to see real market data

---

## 🎓 **Advanced Features & Extensions**

### **Easy Enhancements:**
1. Add more cryptocurrencies to monitor
2. Include Mexican Peso (MXN) prices in alerts
3. Add historical comparison (compare to yesterday's data)

### **Medium Enhancements:**
1. Store historical data in a database
2. Create trend charts and visualizations
3. Add email/webhook notifications for alerts

### **Advanced Enhancements:**
1. Implement technical indicators (RSI, MACD)
2. Add predictive analysis using moving averages
3. Create a web dashboard with real-time updates

---

## 🔍 **Data Science Concepts Applied**

### **Statistical Analysis:**
- ✅ Percentage change calculations
- ✅ Average volatility measurement
- ✅ Trend classification algorithms
- ✅ Risk assessment scoring

### **Business Intelligence:**
- ✅ Automated alert systems
- ✅ Threshold-based decision making
- ✅ Market sentiment analysis
- ✅ Performance ranking and comparison

### **Real-Time Processing:**
- ✅ Continuous data ingestion
- ✅ Stream processing concepts
- ✅ Event-driven architecture
- ✅ Automated monitoring systems

---

## 🚀 **Real-World Applications**

This workflow demonstrates concepts used in:
- **Trading Platforms**: Automated trading alerts
- **Portfolio Management**: Risk assessment systems  
- **Financial Analytics**: Market monitoring dashboards
- **Investment Apps**: User notification systems
- **Research Platforms**: Market trend analysis

---

## 📊 **Expected Output Structure**

### Alert Scenario:
```json
{
  "alert_type": "Market Alert",
  "alert_message": "🚨 CRYPTO ALERT: 2 cryptocurrencies showing significant movement! Market mood: VOLATILE",
  "detailed_report": "📈 Best: solana (+12.45%)\n📉 Worst: bitcoin (-9.23%)\n📊 Avg Volatility: 8.76%",
  "high_risk_cryptos": "solana: 12.45%, bitcoin: -9.23%"
}
```

### Normal Scenario:
```json
{
  "status": "Normal Market Activity",
  "summary": "✅ All cryptocurrencies showing normal volatility. Average change: 2.34%. Market mood: calm"
}
```

---

## 🛠️ **Production Considerations**

1. **API Rate Limits**: CoinGecko allows 10-30 calls/minute
2. **Error Handling**: Add try/catch for API failures
3. **Data Storage**: Consider persistent storage for historical analysis
4. **Scaling**: Monitor multiple markets and timeframes
5. **Alerts**: Integrate with Slack, Discord, or email systems

---

**🎉 Excellent Work!** You've built a professional-grade market monitoring system!

*Next up: Workflow 3 - AI-Powered Content Analysis* 🧠✨
