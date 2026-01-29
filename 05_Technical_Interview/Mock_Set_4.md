# Technical Interview - Mock Set 4

## Focus: System Design Basics & Project Discussion

---

### Q1: Explain the SDLC phases.

**Answer:**
1. **Requirement Analysis**: Gather requirements
2. **Design**: System architecture, database design
3. **Implementation**: Coding
4. **Testing**: Unit, integration, system testing
5. **Deployment**: Release to production
6. **Maintenance**: Bug fixes, updates

---

### Q2: What is REST API?

**Answer:**
REST (Representational State Transfer) principles:
- Stateless communication
- Resource-based URLs
- HTTP methods (GET, POST, PUT, DELETE)
- JSON/XML response format

```
GET    /api/users      - Get all users
GET    /api/users/1    - Get user 1
POST   /api/users      - Create user
PUT    /api/users/1    - Update user 1
DELETE /api/users/1    - Delete user 1
```

---

### Q3: Explain microservices vs monolithic architecture.

**Answer:**
| Aspect | Monolithic | Microservices |
|--------|------------|---------------|
| Structure | Single unit | Independent services |
| Scaling | Entire app | Individual services |
| Deployment | All at once | Independent |
| Tech stack | Single | Can vary |
| Complexity | Lower initial | Higher |
| Failure | Affects all | Isolated |

---

### Q4: What is caching? Types of caching?

**Answer:**
Caching stores frequently accessed data for faster retrieval.

**Types:**
- **Browser cache**: Client-side
- **CDN cache**: Edge servers
- **Application cache**: In-memory (Redis, Memcached)
- **Database cache**: Query results

**Strategies:** Cache-aside, Write-through, Write-behind

---

### Q5: Explain load balancing.

**Answer:**
Distributes traffic across multiple servers.

**Algorithms:**
- Round Robin: Sequential
- Least Connections: Least busy server
- IP Hash: Same client to same server
- Weighted: Based on server capacity

---

### Q6: What is Git? Common Git commands?

**Answer:**
Git is a distributed version control system.

```bash
git init          # Initialize repo
git clone <url>   # Clone repo
git add .         # Stage changes
git commit -m ""  # Commit changes
git push          # Push to remote
git pull          # Pull from remote
git branch        # List branches
git merge <branch># Merge branch
git checkout -b   # Create new branch
```

---

### Q7: Explain Agile methodology.

**Answer:**
Agile is iterative development approach.

**Key principles:**
- Individuals over processes
- Working software over documentation
- Customer collaboration over contracts
- Responding to change over following plan

**Scrum roles:** Product Owner, Scrum Master, Dev Team
**Ceremonies:** Sprint Planning, Daily Standup, Review, Retrospective

---

### Q8: Walk me through your project.

**Answer Template:**
"I built a [Project Name] - a [type] application.

**Tech Stack:** [Languages, frameworks, database]

**Key Features:**
1. [Feature 1]
2. [Feature 2]
3. [Feature 3]

**My Contribution:** [What you specifically did]

**Challenges:** [Problem faced and how you solved it]

**Outcome:** [What you learned, metrics if any]"

---

### Q9: What design patterns do you know?

**Answer:**
**Creational:**
- Singleton: One instance only
- Factory: Create objects without specifying class
- Builder: Step-by-step construction

**Structural:**
- Adapter: Interface compatibility
- Decorator: Add behavior dynamically

**Behavioral:**
- Observer: Notify dependents of changes
- Strategy: Algorithm selection at runtime

---

### Q10: Explain Singleton pattern with code.

**Answer:**
```java
public class Singleton {
    private static volatile Singleton instance;
    
    private Singleton() {}
    
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

---

### Q11: What is CI/CD?

**Answer:**
- **Continuous Integration (CI)**: Automatically build and test on code commit
- **Continuous Delivery (CD)**: Automatically deploy to staging
- **Continuous Deployment**: Automatically deploy to production

**Tools:** Jenkins, GitHub Actions, GitLab CI

---

### Q12: Explain Docker basics.

**Answer:**
Docker packages applications in containers.

**Key concepts:**
- **Image**: Template (like class)
- **Container**: Running instance (like object)
- **Dockerfile**: Build instructions
- **Docker Compose**: Multi-container apps

```dockerfile
FROM openjdk:11
COPY app.jar /app.jar
CMD ["java", "-jar", "/app.jar"]
```

---

### Q13: How would you handle a million users?

**Answer:**
1. **Horizontal scaling**: Multiple servers
2. **Load balancing**: Distribute traffic
3. **Caching**: Redis for frequent data
4. **Database**: Read replicas, sharding
5. **CDN**: Static content delivery
6. **Async processing**: Message queues
7. **Monitoring**: Track performance

---

### Q14: What challenges did you face in your project?

**Answer (STAR):**
"**Situation:** During my e-commerce project, API response times were slow.

**Task:** Optimize to under 500ms.

**Action:** Analyzed bottlenecks, added database indexing, implemented caching for product catalog.

**Result:** Response time reduced from 2s to 200ms."

---

### Q15: Where do you want to improve technically?

**Answer:**
"I want to strengthen my:
1. System design skills for large-scale applications
2. Cloud platforms (AWS/Azure)
3. DevOps practices

I'm actively learning through online courses and building personal projects."

---

*Prepare your project story thoroughly with specific examples!*
