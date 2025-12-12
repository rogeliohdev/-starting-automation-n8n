# 📚 N8N Student Quick Reference Guide
## Essential Cheat Sheet for Your Automation Journey

### 🚀 **Getting Started Checklist**

#### **Environment Setup**
- [ ] Docker and Docker Compose installed
- [ ] Copy `.env.student` to `.env` 
- [ ] Run `docker-compose up -d`
- [ ] Access n8n at `http://localhost:5678`
- [ ] Login with `student` / `automation2025`

#### **First Steps in n8n**
- [ ] Create your first workflow
- [ ] Understand the node connection system
- [ ] Learn basic expressions `{{ }}`
- [ ] Test workflows with "Execute Workflow" button

---

## 🧩 **Essential Node Types**

### **Triggers (How workflows start)**
| Node | Purpose | When to Use |
|------|---------|-------------|
| **Manual Trigger** | Start manually | Testing, one-time runs |
| **Interval** | Run every X minutes/hours | Regular data collection |
| **Cron** | Complex scheduling | Specific times/dates |
| **Webhook** | HTTP endpoint trigger | External system integration |

### **Data Sources**
| Node | Purpose | Example |
|------|---------|---------|
| **HTTP Request** | Fetch from APIs | `GET https://api.example.com/data` |
| **RSS Read** | Read RSS feeds | News, blog updates |
| **Google Sheets** | Read/write spreadsheets | Data storage, reporting |

### **Data Processing**
| Node | Purpose | When to Use |
|------|---------|-------------|
| **Set** | Transform/structure data | Clean up API responses |
| **Code** | Custom JavaScript | Complex calculations, logic |
| **IF** | Conditional logic | Branch workflows based on data |
| **Split in Batches** | Process large datasets | Handle arrays of data |
| **Merge** | Combine data streams | Aggregate batch results |

---

## 💡 **Expression Syntax Quick Guide**

### **Basic Data Access**
```javascript
{{ $json.property_name }}          // Access JSON property
{{ $json["property with spaces"] }} // Property with spaces
{{ $json.array[0] }}               // First array item
{{ $json.nested.deep.property }}   // Nested properties
```

### **Common Functions**
```javascript
{{ $now.format('YYYY-MM-DD') }}           // Current date
{{ $now.format('YYYY-MM-DD HH:mm:ss') }}  // Current datetime
{{ $json.text.length }}                   // String length
{{ $json.number.toFixed(2) }}            // Round to 2 decimals
{{ $json.array.length }}                  // Array length
```

### **String Manipulation**
```javascript
{{ $json.text.toLowerCase() }}        // Make lowercase
{{ $json.text.toUpperCase() }}        // Make uppercase
{{ $json.text.split(' ') }}           // Split into array
{{ $json.text.includes('word') }}     // Check if contains word
{{ $json.text.replace('old', 'new') }} // Replace text
```

### **Mathematical Operations**
```javascript
{{ $json.price * 1.16 }}              // Add 16% tax
{{ Math.round($json.number) }}        // Round number
{{ Math.abs($json.change) }}          // Absolute value
{{ Math.max($json.a, $json.b) }}      // Maximum of two values
```

---

## 🔧 **Common Workflow Patterns**

### **Pattern 1: API → Process → Store**
```
HTTP Request → Set Node → Database/Storage
```
**Use for:** Data collection, ETL pipelines

### **Pattern 2: Trigger → Fetch → Analyze → Alert**
```
Interval → HTTP Request → Code Node → IF → Email/Webhook
```
**Use for:** Monitoring systems, automated alerts

### **Pattern 3: Batch Processing**
```
Trigger → HTTP → Split in Batches → Process → Merge → Report
```
**Use for:** Processing large datasets, bulk operations

---

## 🐛 **Troubleshooting Guide**

### **Expression Errors**
| Error | Cause | Solution |
|-------|-------|----------|
| `Cannot read property 'x'` | Property doesn't exist | Check JSON structure, use `|| 'default'` |
| `Unexpected token` | Syntax error | Check brackets `{{ }}`, quotes |
| `undefined is not a function` | Wrong function name | Check function spelling |

### **HTTP Request Issues**
| Problem | Cause | Solution |
|---------|-------|---------|
| 401 Unauthorized | Missing/wrong API key | Check authentication |
| 429 Too Many Requests | Rate limiting | Add delays between requests |
| Network error | Internet/server issue | Check URL, try again later |

### **Workflow Problems**
| Problem | Cause | Solution |
|---------|-------|---------|
| Workflow doesn't run | Missing trigger | Ensure first node is a trigger |
| No data flowing | Disconnected nodes | Check all connections |
| Wrong output | Data format issue | Check each node's output |

---

## 📊 **Data Science Best Practices**

### **Data Validation**
- Always check if data exists before using it
- Use default values: `{{ $json.value || 0 }}`
- Validate data types and formats

### **Error Handling**
- Add IF nodes to handle empty responses
- Use try/catch in Code nodes
- Plan for API failures and timeouts

### **Performance**
- Limit batch sizes for large datasets
- Use efficient expressions
- Avoid unnecessary API calls

---

## 🔗 **Useful APIs for Learning**

### **No Authentication Required**
| API | Purpose | URL |
|-----|---------|-----|
| Chuck Norris Jokes | Text processing | `https://api.chucknorris.io/jokes/random` |
| JSONPlaceholder | Mock data | `https://jsonplaceholder.typicode.com/posts` |
| Cat Facts | Random data | `https://catfact.ninja/fact` |
| Public IP | Utilities | `https://httpbin.org/ip` |

### **Free Tier (Registration Required)**
| API | Purpose | Free Limit |
|-----|---------|------------|
| CoinGecko | Cryptocurrency | 10-30 calls/min |
| NewsAPI | News articles | 1000 requests/day |
| OpenWeatherMap | Weather data | 1000 calls/day |


## 📞 **Support Resources**

- **Class Discord/Slack**: Ask classmates and instructor
- **n8n Community**: https://community.n8n.io/
- **Documentation**: https://docs.n8n.io/
- **YouTube Tutorials**: "n8n workflows" + your use case
- **GitHub Examples**: https://github.com/n8n-io/n8n

---

**Remember:** The best way to learn n8n is by building! Start simple, experiment often, and don't be afraid to break things. Every error is a learning opportunity! 🎓✨
