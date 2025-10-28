# Implemented Features
### Sprint 2
1. Use the phone’s **camera** so users can capture item photos directly from the app and attach them to new listings.
1. In the **search screen**, a query field and category chips let users quickly find items by keyword or topic.
1. On the **map/route view**, the app shows the **walking path to the pickup point inside campus**, guiding users to where the exchange happens.
1. A **smart checkout** step uses **Bluetooth** between buyer and seller to confirm the transaction when they meet.
1. **Login and register** screens with institutional email verification so only university members can create accounts and keep their session data.
1. A **home recommendations section** highlights products the user might like based on past clicks and category interactions.
1. **Firebase Firestore** persists users, posts, analytics events, and other app data used to list, filter, and locate items.
1. **Firebase Storage** hosts the images for product listings and user profiles.
1. 
1. 



### Sprint 3
1. 
1. 
1. 


# Implemented Business Questions
**Type 2: How does sending a notification when a new item is published in a user’s frequently searched category impact the rate of product views and purchases?**

**How many times and when does the app crash across different sessions and devices?**

**What is the average time that products remain in a user’s wishlist before being purchased or removed?**

**What percentage of users utilize the wishlist/favorites feature, and how does it impact their purchase behavior?**

**Type 4: What patterns can be identified in the most searched categories across majors, and how could this aggregated data be leveraged for partnerships with bookstores or electronics retailers?**

# Eventual Connectivity Strategies
## Kotlin
### **Post Screen**
Event Description | The user tries to create a new post but has no internet connection.
-- | --
System Response | The system saves the post as a local draft and shows a message confirming it was stored offline. Once the device reconnects to the internet, the app automatically uploads the pending post to Firestore.
Possible Antipatterns | #2 Silent Data Loss, #4 Lack of Offline Handling
Caching + Retrieving Strategy | Save the post data as a JSON draft file in local storage when offline, and automatically retrieve and upload it when connectivity is restored.
Storage Type | Local file storage (/files/draft_post.json)
Stored Data Type | Post metadata (title, description, price, category ID/name, image URIs)
Rationale | Creating a post requires network access to store data and upload images. To prevent data loss during offline conditions, the app caches the entire post locally and synchronizes it later when connectivity is detected. This ensures a seamless user experience and maintains data consistency without requiring manual re-entry.


## Flutter

# Local Storage Strategy
What is saved? | Why is it saved? | Where is it saved?
-- | -- | --
Draft posts (title, description, price, category, and image URIs) | To prevent data loss when users create a post without internet connection, allowing automatic upload once connectivity is restored. | Local file storage as a JSON file (/data/data/com.example.team_23_kotlin/files/draft_post.json)
Recent search queries entered in the search bar | To improve user experience by showing quick suggestions and letting users re-access previous searches easily. | SharedPreferences under a key like "recent_searches"

## Kotlin
In **Mercandes**, a lightweight **local file storage** strategy is used to save post drafts when the user attempts to create a post without an internet connection. This ensures that all post data — including title, description, price, category, and image URIs — is safely preserved and later synchronized automatically once connectivity is restored.

The implementation centers around the `PostViewModel`, which defines two main functions: `saveDraftLocally(context)` and `syncDraftIfNeeded(context)`.

* **`saveDraftLocally`** serializes the current `PostState` into a JSON object and writes it to a file in the app’s internal storage.
* **`syncDraftIfNeeded`** checks if the file exists and the device has regained connection; if both conditions are met, it reads and uploads the draft post to Firestore before deleting the file.

```kotlin
private fun saveDraftLocally(context: Context) {
    val s = _state.value
    val json = JSONObject().apply {
        put("title", s.title)
        put("description", s.description)
        put("price", s.price)
        put("categoryId", s.categoryId ?: "")
        put("categoryName", s.categoryName ?: "")
        put("photoTokens", s.photoTokens.joinToString(","))
    }
    val file = File(context.applicationContext.filesDir, "draft_post.json")
    file.writeText(json.toString())
    Log.d("LocalStorage", "Draft saved at: ${file.absolutePath}")
}
```

When connectivity is detected again, the draft file is automatically uploaded using:

```kotlin
fun syncDraftIfNeeded(context: Context) {
    val file = File(context.applicationContext.filesDir, "draft_post.json")
    if (!file.exists() || !isOnline(context)) return
    val json = JSONObject(file.readText())
    val post = Post(
        title = json.optString("title"),
        description = json.optString("description"),
        price = json.optString("price").toLong(),
        category = FirebaseFirestore.getInstance().document("/categories/${json.optString("categoryId")}")
    )
    repository.createPost(post, emptyList())
    file.delete()
}
```

The draft file (`draft_post.json`) is stored in the app’s **internal storage directory** (`/data/data/com.example.team_23_kotlin/files/`), ensuring security and privacy since only the app can access it. JSON serialization allows flexible handling of structured data like lists and text fields without needing a full local database.

A **local file** was chosen over alternatives because the data volume is small and temporary, and the goal is resilience rather than persistence. This design ensures that even in offline conditions, users never lose progress when creating posts, reinforcing trust and continuity in the marketplace experience.

## Flutter

# Multi-threading/concurrency strategy
## Kotlin
## Flutter

# Caching Strategy
## Kotlin
## Flutter

# Ethics Video