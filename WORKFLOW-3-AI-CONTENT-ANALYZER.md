# 🧠 Workflow 3: AI-Powered Content Analysis System
## Intelligent News Processing & Sentiment Analysis

### 🎯 **Objective**
Create an advanced AI-driven workflow that fetches trending news, performs sentiment analysis, categorizes content, detects trending topics, and generates intelligent insights. This showcases modern AI integration in data pipelines.

---

## 🏗️ **Workflow Architecture**

```
Cron Trigger → HTTP (News) → Split in Batches → HTTP (AI API) → Merge → Code → Set (Report)
     ↓            ↓              ↓               ↓          ↓     ↓         ↓
  Schedule    Fetch News      Process         Sentiment   Combine Analyze  Generate
              Articles        Each Item       Analysis    Results Trends   Insights
```

---

## 📋 **Step-by-Step Instructions**

### **Step 1: Create Scheduled Trigger**
1. Add a "Cron" trigger node
2. Configure:
   - **Mode**: `Every Hour`
   - **Hour**: `*/2` (every 2 hours)
   - Or use **Expression**: `0 */2 * * *`

**💡 Learning Point:** Cron triggers enable sophisticated scheduling for automated intelligence!

---

### **Step 2: Fetch News Data**
1. Connect Cron to "HTTP Request" node
2. Configure for NewsAPI (free tier):
   - **Method**: `GET`
   - **URL**: `https://newsapi.org/v2/top-headlines?country=us&category=technology&apiKey=YOUR_FREE_API_KEY`
   
   **Alternative (No API Key Required):**
   - **URL**: `https://jsonplaceholder.typicode.com/posts`
   - We'll simulate news data for learning purposes

3. For real news (optional), get free API key at: https://newsapi.org/register

**💡 Learning Point:** Many AI services offer free tiers perfect for learning!

---

### **Step 3: Simulate News Data (Set Node)**
If using the JSONPlaceholder API, add a "Set" node to simulate news format:
1. Connect HTTP Request to "Set" node
2. Transform the data:
   - **Name**: `articles`
   - **Value**: `{{ $json.map(item => ({
     title: item.title,
     body: item.body,
     publishedAt: new Date(Date.now() - Math.random() * 86400000).toISOString(),
     source: { name: "Tech News " + Math.floor(Math.random() * 10) },
     url: "https://example.com/article/" + item.id
   })) }}`

**💡 Learning Point:** Data transformation enables working with any API format!

---

### **Step 4: Split Articles for Processing**
1. Connect to "Split in Batches" node
2. Configure:
   - **Batch Size**: `1`
   - **Options**: Check "Reset"
   - **Input Data**: `{{ $json.articles }}`

**💡 Learning Point:** Batch processing enables handling large datasets efficiently!

---

### **Step 5: AI Sentiment Analysis (Code Node)**
1. Connect Split to "Code" node
2. Select **"Python"** as the programming language  
3. Add advanced AI simulation code:

```python
import re
from datetime import datetime
from collections import Counter

# Get the current article
article = items[0]['json']

def perform_sentiment_analysis(text):
    """Simulate advanced AI sentiment analysis"""
    title = text['title'].lower()
    body = text['body'].lower()
    combined_text = title + " " + body
    
    # Define sentiment word lists
    positive_words = ['good', 'great', 'amazing', 'excellent', 'breakthrough', 'innovation', 'success', 'growth', 'improve', 'advanced']
    negative_words = ['bad', 'terrible', 'crisis', 'problem', 'issue', 'decline', 'fail', 'error', 'critical', 'concern']
    neutral_words = ['report', 'update', 'announce', 'release', 'discuss', 'analyze', 'review', 'study']
    
    # Count sentiment indicators
    positive_score = sum(1 for word in positive_words if word in combined_text)
    negative_score = sum(1 for word in negative_words if word in combined_text)
    neutral_score = sum(1 for word in neutral_words if word in combined_text)
    
    # Calculate overall sentiment
    sentiment = 'neutral'
    confidence = 0.5
    
    if positive_score > negative_score and positive_score > neutral_score:
        sentiment = 'positive'
        confidence = min(0.95, 0.6 + (positive_score * 0.1))
    elif negative_score > positive_score and negative_score > neutral_score:
        sentiment = 'negative'
        confidence = min(0.95, 0.6 + (negative_score * 0.1))
    else:
        confidence = min(0.8, 0.4 + (neutral_score * 0.05))
    
    return {
        'sentiment': sentiment,
        'confidence': confidence,
        'positive_score': positive_score,
        'negative_score': negative_score,
        'neutral_score': neutral_score
    }

def categorize_content(text):
    """Perform content categorization"""
    title = text['title'].lower()
    body = text['body'].lower()
    combined_text = title + " " + body
    
    categories = {
        'artificial_intelligence': ['ai', 'artificial intelligence', 'machine learning', 'neural network', 'deep learning'],
        'blockchain': ['blockchain', 'crypto', 'bitcoin', 'ethereum', 'nft', 'web3'],
        'cybersecurity': ['security', 'hack', 'breach', 'vulnerability', 'privacy', 'encryption'],
        'mobile_tech': ['mobile', 'smartphone', 'app', 'ios', 'android', 'tablet'],
        'cloud_computing': ['cloud', 'aws', 'azure', 'google cloud', 'serverless', 'kubernetes'],
        'data_science': ['data', 'analytics', 'big data', 'visualization', 'database', 'statistics']
    }
    
    detected_categories = []
    
    for category, keywords in categories.items():
        matches = sum(1 for keyword in keywords if keyword in combined_text)
        if matches > 0:
            detected_categories.append({
                'category': category,
                'confidence': min(0.95, matches * 0.3),
                'keyword_matches': matches
            })
    
    return detected_categories if detected_categories else [{'category': 'general_tech', 'confidence': 0.5, 'keyword_matches': 0}]

def extract_topics(text):
    """Extract key topics from text"""
    combined_text = (text['title'] + " " + text['body']).lower()
    # Extract words longer than 3 characters
    words = [word for word in re.findall(r'\b\w+\b', combined_text) if len(word) > 3]
    
    # Count word frequency
    word_freq = Counter(words)
    
    # Return top 5 topics
    return [{'topic': word, 'frequency': count} for word, count in word_freq.most_common(5)]

# Perform all AI analysis
sentiment_analysis = perform_sentiment_analysis(article)
categories = categorize_content(article)
topics = extract_topics(article)

# Calculate article importance score
importance_score = (
    (sentiment_analysis['confidence'] * 0.3) +
    (categories[0]['confidence'] if categories else 0.5) * 0.4 +
    (min(1, topics[0]['frequency'] * 0.1) if topics else 0) * 0.3
)

# Determine insights
is_trending = importance_score > 0.7
requires_attention = sentiment_analysis['sentiment'] == 'negative' and sentiment_analysis['confidence'] > 0.8

if importance_score > 0.6:
    content_quality = 'high'
    recommended_action = 'feature_article' if importance_score > 0.7 else 'standard_publish'
elif importance_score > 0.4:
    content_quality = 'medium'
    recommended_action = 'standard_publish'
else:
    content_quality = 'low'
    recommended_action = 'archive'

return [{
    'json': {
        # Original article data
        'original_article': article,
        
        # AI Analysis Results
        'ai_analysis': {
            'sentiment': sentiment_analysis,
            'categories': categories,
            'key_topics': topics,
            'importance_score': f"{importance_score:.3f}",
            'processing_timestamp': datetime.now().isoformat()
        },
        
        # Actionable insights
        'insights': {
            'is_trending': is_trending,
            'requires_attention': requires_attention,
            'content_quality': content_quality,
            'recommended_action': recommended_action
        }
    }
}]
```

**💡 Learning Point:** Python's rich ecosystem makes it perfect for AI/ML workflows - from text processing to advanced analytics!

---

### **Step 6: Aggregate Results (Merge Node)**
1. Add a "Merge" node after the Code node
2. Configure:
   - **Mode**: `Append`
   - **Output**: `Input 1`
   - Connect both the Code node and the trigger path

**💡 Learning Point:** Merge nodes combine batch processing results!

---

### **Step 7: Generate Intelligence Report (Code Node)**
1. Connect Merge to another "Code" node
2. Select **"Python"** as the programming language
3. Add comprehensive analysis code:

```python
from datetime import datetime
from collections import defaultdict

# Collect all analyzed articles
all_articles = [item['json'] for item in items]

# Generate sentiment overview
positive_articles = len([a for a in all_articles if a['ai_analysis']['sentiment']['sentiment'] == 'positive'])
negative_articles = len([a for a in all_articles if a['ai_analysis']['sentiment']['sentiment'] == 'negative'])
neutral_articles = len([a for a in all_articles if a['ai_analysis']['sentiment']['sentiment'] == 'neutral'])

# Calculate average confidence
total_confidence = sum(a['ai_analysis']['sentiment']['confidence'] for a in all_articles)
average_confidence = round(total_confidence / len(all_articles), 3) if all_articles else 0

# Aggregate trending topics
topic_counts = defaultdict(int)
for article in all_articles:
    for topic in article['ai_analysis']['key_topics']:
        topic_counts[topic['topic']] += topic['frequency']

# Sort and get top 10 topics
trending_topics = [
    {'topic': topic, 'total_mentions': count}
    for topic, count in sorted(topic_counts.items(), key=lambda x: x[1], reverse=True)[:10]
]

# Calculate category distribution
category_counts = defaultdict(int)
for article in all_articles:
    for category in article['ai_analysis']['categories']:
        category_counts[category['category']] += 1

# Get featured articles (trending ones sorted by importance)
trending_articles = [a for a in all_articles if a['insights']['is_trending']]
featured_articles = sorted(trending_articles, 
                          key=lambda x: float(x['ai_analysis']['importance_score']), 
                          reverse=True)[:3]

featured_articles_summary = [
    {
        'title': a['original_article']['title'],
        'sentiment': a['ai_analysis']['sentiment']['sentiment'],
        'importance': a['ai_analysis']['importance_score'],
        'categories': [c['category'] for c in a['ai_analysis']['categories']]
    }
    for a in featured_articles
]

# Calculate alerts
high_negative_sentiment = len([
    a for a in all_articles 
    if a['ai_analysis']['sentiment']['sentiment'] == 'negative' and a['ai_analysis']['sentiment']['confidence'] > 0.8
])

trending_count = len([a for a in all_articles if a['insights']['is_trending']])
requires_attention_count = len([a for a in all_articles if a['insights']['requires_attention']])

# Generate recommendations
high_quality_count = len([a for a in all_articles if float(a['ai_analysis']['importance_score']) > 0.6])
content_strategy = ("Focus on high-quality content - trending topics detected" 
                   if high_quality_count > 3 
                   else "Standard content schedule - monitor for emerging trends")

# Sentiment action recommendation
negative_ratio = negative_articles / len(all_articles) if all_articles else 0
if negative_ratio > 0.6:
    sentiment_action = "Monitor negative sentiment trends closely"
elif negative_ratio > 0.4:
    sentiment_action = "Balanced sentiment - continue monitoring"
else:
    sentiment_action = "Positive sentiment environment - good time for announcements"

# Build comprehensive report
report = {
    'analysis_summary': {
        'total_articles_processed': len(all_articles),
        'analysis_timestamp': datetime.now().isoformat(),
        'processing_duration': "2-3 seconds"  # Simulated
    },
    
    'sentiment_overview': {
        'positive_articles': positive_articles,
        'negative_articles': negative_articles,
        'neutral_articles': neutral_articles,
        'average_confidence': average_confidence
    },
    
    'trending_topics': trending_topics,
    
    'category_distribution': dict(category_counts),
    
    'featured_articles': featured_articles_summary,
    
    'alerts': {
        'high_negative_sentiment': high_negative_sentiment,
        'trending_articles': trending_count,
        'requires_attention': requires_attention_count
    },
    
    'recommendations': {
        'content_strategy': content_strategy,
        'sentiment_action': sentiment_action
    }
}

return [{'json': {'intelligence_report': report, 'processed_articles': all_articles}}]
```

---

### **Step 8: Final Report Generation (Set Node)**
1. Connect to final "Set" node
2. Create executive summary:
   - **Name**: `executive_summary`
   - **Value**: `{{ "📊 AI CONTENT ANALYSIS COMPLETE\n🔍 Processed: " + $json.intelligence_report.analysis_summary.total_articles_processed + " articles\n📈 Trending: " + $json.intelligence_report.alerts.trending_articles + " articles\n⚠️ Alerts: " + $json.intelligence_report.alerts.requires_attention + " requiring attention\n💡 Strategy: " + $json.intelligence_report.recommendations.content_strategy }}`

3. Add key insights:
   - **Name**: `key_insights`
   - **Value**: `{{ $json.intelligence_report.trending_topics.slice(0,3).map(t => "🔥 " + t.topic + " (" + t.total_mentions + " mentions)").join("\n") }}`

---

## 🧪 **Testing Your Advanced Workflow**

1. Execute the workflow to see AI analysis in action
2. Check each node's processing results
3. Review the intelligence report structure
4. Test with different data to see analysis variations

---

## 🚀 **Real-World AI Applications**

This workflow demonstrates:
- **Content Management Systems**: Automated content curation
- **Social Media Platforms**: Trend detection and content ranking
- **News Organizations**: Editorial decision support
- **Marketing Platforms**: Campaign content optimization
- **Research Tools**: Academic paper analysis
- **Business Intelligence**: Market sentiment monitoring

---

## 🎓 **AI & Data Science Concepts Mastered**

### **Natural Language Processing:**
- ✅ Sentiment analysis algorithms
- ✅ Text classification and categorization
- ✅ Topic extraction and frequency analysis
- ✅ Content importance scoring

### **Machine Learning Concepts:**
- ✅ Feature extraction from text
- ✅ Classification confidence scoring
- ✅ Ensemble decision making
- ✅ Automated insight generation

### **Business Intelligence:**
- ✅ Trend detection and analysis
- ✅ Executive summary generation
- ✅ Actionable recommendation systems
- ✅ Alert and notification logic

---

## 📊 **Expected Intelligence Report**

```json
{
  "executive_summary": "📊 AI CONTENT ANALYSIS COMPLETE\n🔍 Processed: 10 articles\n📈 Trending: 3 articles\n⚠️ Alerts: 1 requiring attention\n💡 Strategy: Focus on high-quality content",
  "key_insights": "🔥 innovation (15 mentions)\n🔥 technology (12 mentions)\n🔥 artificial (8 mentions)",
  "intelligence_report": {
    "trending_topics": [
      {"topic": "innovation", "total_mentions": 15},
      {"topic": "technology", "total_mentions": 12}
    ],
    "recommendations": {
      "content_strategy": "Focus on high-quality content - trending topics detected"
    }
  }
}
```

---

**🧠 Outstanding Achievement!** You've built a professional AI-powered content intelligence system!

*This completes your journey from basic automation to advanced AI integration in n8n!* 🎓✨
