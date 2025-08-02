### 📸 Instagram Feed Manager – DSA Project

This Java project simulates a simplified version of an **Instagram-like feed system**, built as part of the CMPE250 Data Structures and Algorithms course at Boğaziçi University.

It models a social media environment with users, posts, likes, and feeds. The system supports:

- 📇 User creation and follow/unfollow functionality  
- 📝 Post creation with unique IDs and content  
- ❤️ Like and unlike mechanics (with toggle support)  
- 📰 Feed generation personalized for each user based on post popularity and viewing history  
- 📊 Post sorting based on like count and lexicographical post IDs  
- 🔁 Feed scrolling with like interactions

#### 💡 Key Data Structures
- `HashMap` and `HashSet` for managing user and post lookups efficiently
- `Heap` (priority queue) to optimize feed generation and top-liked post retrieval
- Custom classes like `User` and `Post` to encapsulate relevant behaviors and relationships

#### 📂 File Overview
- `Main.java` – Parses input commands and handles control flow  
- `User.java` – Represents a social media user with posts, followers, and history  
- `Post.java` – Stores post data and interaction stats  
- `Heap.java`, `HashMap.java`, `HashSet.java` – Custom-built data structures optimized for performance in large-scale scenarios  

This project demonstrates the use of algorithmic thinking and data structures in real-world inspired applications, and emphasizes performance, modularity, and correctness.
