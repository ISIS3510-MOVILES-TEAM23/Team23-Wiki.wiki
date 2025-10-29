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

### Chat Screen
Event Description | The user sends a message while being offline or with unstable internet.
-- | --
System Response | The message is temporarily stored in Firestore’s local cache and displayed immediately in the chat with the label “🕓 Sending…”. When connectivity is restored, Firestore automatically synchronizes the pending message with the server, and the message state updates to “✔ Sent” in real time.
Possible Antipatterns | #3 Non-Informative Message, #5 No Result Feedback
Caching + Retrieving Strategy | Network-first with Firestore’s built-in offline persistence. Messages are first written to the local cache and then synced to the cloud when available, with live updates provided via snapshot listeners.
Storage Type | Firestore local cache (persistent storage handled by the SDK).
Stored Data Type | Message content (content, sender_id, sent_at, read status).
Rationale | Chat communication requires real-time responsiveness even under intermittent connectivity. By leveraging Firestore’s local writes and metadata (hasPendingWrites), the app provides immediate visual feedback and automatically updates delivery status when the network returns — preventing confusion or silent failures and avoiding antipattern #3 (generic or missing feedback).

### **Home Screen**
Event Description | The user loses internet while browsing the home feed.
-- | --
System Response | A snackbar informs “Connection lost. Showing saved posts.” The UI displays cached posts. When connectivity returns, another snackbar announces the refresh and the ViewModel pulls the latest data from Firestore.
Possible Antipatterns | #2 Silent Data Loss, #5 No Result Feedback
Caching + Retrieving Strategy | Persist the feed snapshot (active + recent posts) in `SharedPreferences`; on network failure fall back to that snapshot, and replace it after a successful fetch.
Storage Type | `SharedPreferences` (`posts_cache_storage`)
Stored Data Type | `PostEntity` list (id, title, description, price, images, pickup details, seller info).
Rationale | Keeps the feed usable offline and clearly communicates connectivity changes, preventing empty states or silent stale data.

### **Product Screen**
Event Description | The user opens a previously viewed product detail without internet.
-- | --
System Response | The detail loads fully from the local cache (including seller name). Once the connection is back, the repository refreshes the Firestore data and overwrites the cached entry.
Possible Antipatterns | #4 Lack of Offline Handling, #5 No Result Feedback
Caching + Retrieving Strategy | Store each `PostEntity` detail (plus cached seller name) after every successful fetch and reuse it on errors or offline states.
Storage Type | `SharedPreferences` (`posts_cache_storage`)
Stored Data Type | Full `PostEntity` (copy, media, pricing, category, pickup info, sellerId) and seller display name.
Rationale | Guarantees the product view remains accessible and informative offline, while automatically reconciling with Firestore when connectivity returns.

### **Categories Screen**
Event Description | The user searches for items from the categories screen while offline.
-- | --
System Response | The app relies on the cached post list to filter and present results locally. When the network recovers, subsequent searches hit Firestore again.
Possible Antipatterns | #3 Non-Informative Message, #4 Lack of Offline Handling
Caching + Retrieving Strategy | Share the home feed cache (active/new posts) and perform client-side filtering whenever remote queries fail.
Storage Type | `SharedPreferences` (`posts_cache_storage`)
Stored Data Type | Cached `PostEntity` list with all fields required for search and display.
Rationale | Prevents empty or broken search results during outages and reuses already downloaded data to maintain continuity.

## Flutter

# Local Storage Strategy
What is saved? | Why is it saved? | Where is it saved?
-- | -- | --
Draft posts (title, description, price, category, and image URIs) | To prevent data loss when users create a post without internet connection, allowing automatic upload once connectivity is restored. | Local file storage as a JSON file (/data/data/com.example.team_23_kotlin/files/draft_post.json)
Recent search queries entered in the search bar | To improve user experience by showing quick suggestions and letting users re-access previous searches easily. | SharedPreferences under a key like "recent_searches"
Logged-in user profile (uid, email, display name, photo URL, verification flag) | Mantener la sesión activa y reutilizar datos básicos sin depender de la red en cada arranque. | SharedPreferences user_session_prefs gestionado por UserSessionStorage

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

----

## Session Storage Strategy

In **Mercandes** we rely on a lightweight **SharedPreferences-based storage** to persist the signed-in user after a successful login. This lets the app restore the session and jump straight into Home even if it restarts without connectivity.

### Key Components

- **`UserSessionStorage`** encapsulates persistence duties. It exposes `save`, `get`, and `clear`, and logs every operation to Logcat so the flow can be verified quickly during development.
- **`LoginAuthViewModel`** governs the session lifecycle: it keeps the user only when the email is verified, clears the data otherwise, and logs that the user has been stored locally.

```24:34:app/src/main/java/com/example/team_23_kotlin/data/local/UserSessionStorage.kt
fun save(user: StoredUser) {
    prefs.edit()
        .putString(KEY_UID, user.uid)
        .putString(KEY_EMAIL, user.email)
        .putString(KEY_DISPLAY_NAME, user.displayName)
        .putString(KEY_PHOTO_URL, user.photoUrl)
        .putBoolean(KEY_IS_EMAIL_VERIFIED, user.isEmailVerified)
        .apply()
    Log.d(TAG, "Sesión guardada para uid=${user.uid}, email=${user.email}")
}
```

```53:61:app/src/main/java/com/example/team_23_kotlin/presentation/auth/LoginAuthViewModel.kt
userSessionStorage.save(
    StoredUser(
        uid = user.uid,
        email = user.email,
        displayName = user.displayName,
        photoUrl = user.photoUrl?.toString(),
        isEmailVerified = user.isEmailVerified
    )
)
Log.d(TAG, "Usuario persistido localmente con uid=${user.uid}")
```

### Data Scope & Location

- **What we store:** `uid`, email, display name, photo URL, and the email-verification flag.
- **Where it lives:** the `SharedPreferences` file named `user_session_prefs`, under the app’s internal directory (`/data/data/com.example.team_23_kotlin/shared_prefs/` on a device).
- **Why SharedPreferences:** the payload is tiny, requires instant and secure access, and must survive app restarts without needing a full database.

With this setup, the session is rehydrated on app launch, log statements confirm the status, and the marketplace experience remains smooth even when offline.


## Flutter

# Multi-threading/concurrency strategy
## Kotlin

The Kotlin app uses **two concurrency strategies** — **multithreading** and **coroutines**.
Coroutines are lightweight blocks of code that can run concurrently, allowing asynchronous execution without blocking the main thread. Unlike traditional threads, coroutines are **not bound to any specific thread**, which means they can be **suspended** and **resumed** on different threads as needed.

Android’s coroutine framework provides three main thread contexts (dispatchers) where coroutines can be executed:

* **Main:** handles UI updates and user interactions.
* **IO:** optimized for network calls, file operations, or database access.
* **Default:** used for CPU-intensive or long-running tasks.

By switching between these contexts using the `Dispatchers` class (e.g., `Dispatchers.Main`, `Dispatchers.IO`), the app can perform heavy or blocking operations in background threads while keeping the UI thread responsive. This combination of **structured concurrency** and **thread-based parallelism** allows the application to **maximize performance, prevent ANRs (Application Not Responding)**, and maintain a smooth user experience.

In the following image, the `startAsServer` function creates a **manual thread** using the `Thread` class to handle Bluetooth connections in the background.
This prevents the blocking operation `serverSocket.accept()` from freezing the main thread while it waits for an incoming connection.

```kotlin
override suspend fun startAsServer(): Result<Unit> = suspendCancellableCoroutine { continuation ->
    Thread {
        try {
            _bluetoothState.value = BluetoothState.CONNECTING
            serverSocket = bluetoothAdapter?.listenUsingRfcommWithServiceRecord(SERVICE_NAME, APP_UUID)
            val socket = serverSocket?.accept() // blocking operation
            socket?.let {
                connectedSocket = it
                _bluetoothState.value = BluetoothState.CONNECTED
                startMessageListener(it)
                continuation.resume(Result.success(Unit))
            }
        } catch (e: IOException) {
            continuation.resume(Result.failure(e))
        }
    }.start()
}
```

This implementation uses **multithreading** explicitly to separate the Bluetooth connection logic from the main UI thread, ensuring the app remains responsive while the socket waits for a peer device.

In the following image, the `getCurrentLocation` function uses a **suspending coroutine** via `suspendCancellableCoroutine` to obtain the user’s location asynchronously.
This allows the function to wait for the Google Play Services callback without blocking the current thread.

```kotlin
@SuppressLint("MissingPermission")
override suspend fun getCurrentLocation(): Location? = suspendCancellableCoroutine { cont ->
    fusedLocationClient.lastLocation
        .addOnSuccessListener { location ->
            cont.resume(location)
        }
        .addOnFailureListener {
            cont.resume(null)
        }
}
```

Here, the coroutine is **suspended** while the system retrieves the GPS data on a separate thread.
Once the result is ready, the coroutine **resumes automatically**, continuing execution on the original dispatcher (usually the Main thread).

In the following image, the `loadChat` function uses the **`viewModelScope.launch`** builder to start a coroutine.
The coroutine performs multiple Firestore network calls asynchronously using `.await()`, which suspends execution without blocking.

```kotlin
fun loadChat(chatId: String) {
    viewModelScope.launch {
        _state.value = _state.value.copy(isLoading = true)

        val chatDoc = firestore.collection("chats").document(chatId).get().await()
        val peerDoc = firestore.collection("users").document(peerId).get().await()
        val productDoc = firestore.collection("posts").document(productId).get().await()

        _state.value = _state.value.copy(isLoading = false)
    }
}
```

All these coroutines are **tied to the lifecycle of the ViewModel** through `viewModelScope`, which ensures that they are automatically cancelled when the ViewModel is cleared — preventing memory leaks and unnecessary background work.

In the following image, the `listenToMessages` function sets up a **real-time listener** using Firestore’s asynchronous callback API.
This function runs concurrently with other app operations, updating the chat UI whenever new messages arrive.

```kotlin
private fun listenToMessages(chatId: String) {
    firestore.collection("chats")
        .document(chatId)
        .collection("messages")
        .orderBy("sent_at")
        .addSnapshotListener { snapshot, e ->
            val messages = snapshot?.documents?.map { ... } ?: emptyList()
            _state.value = _state.value.copy(messages = messages)
        }
}
```

This demonstrates **reactive concurrency**, where external data changes (from Firestore) trigger UI updates without manual thread management.



## Flutter

# Caching Strategy
## Kotlin
## Flutter

# Ethics Video