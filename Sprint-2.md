# Implemented Business Questions

**Type 2: How many users find the product they want (by click the publication) through the search bar vs. browsing categories?**

> This is a type 2 question because compare efficiency of key interaction methods and directly improves user experience by reducing friction in the search process and optimizing navigation paths, with this we can check which of the 2 tools we should up first (upper) the home feed.


**Type 4: How many clicks do university club items receive, and what is the potential for an "official store" feature?**
> This is a type 3 question because estimate viability of a new functionality for clubs and analyzes current interest to decide investment in a new feature development.

**Type 5: What category of products are the most searched for?**
> This a type 5(*) question because it connects user experience and retention with aggregated internal data to generate external value. Users can be recommended popular categories through notifications (type 2), encouraging them to explore and enhancing their browsing experience. Furthermore, this information reveals which products are most searched for, making it valuable both for us and for other companies to guide commercial strategies and partnerships (type 4). 

**Type 1: In average, how long does the app take to launch??**
> This is a type 1 question because it measures technical performance through objective telemetry, focusing on the app’s average launch time to assess efficiency and user experience.

**Type 4: What are the peak buying and selling periods during the semester??**
> This is a type 4 question because identify temporal patterns for campaigns and promotions and use aggregated data to generate strategic benefits through market timing insights.

**Type 3: What percentage of users actively use the search filter system (by price, category, status)??**
> This is a Type 3 question because it measures the adoption and utility of an existing feature. If usage is low, the team might consider updating the feature to be more prominent or user-friendly, or even deprecating it if it's not providing value.


# Analytics Pipeline Diagram
## Diagram
<img width="1141" height="300" alt="Analytics Pipeline" src="https://github.com/user-attachments/assets/4853182d-1a25-4601-b884-823f1c5fdf73" />

https://www.canva.com/design/DAGz1UPCYTo/MdOmBaT0FoK724QNKvPxZA/edit?utm_content=DAGz1UPCYTo&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

## Description

**Type 2: How many users find the product they want (by clicking the publication) through the search bar vs. browsing categories?**

To answer this question, we instrumented two event streams in Firestore:

* **product_click_events** → logs each time a user clicks a product after using the **search bar** (contains `userId`, `timestamp`, `productId`, and context).
* **product_search_events** → logs discovery via **category browsing** (contains `userId`, `timestamp`, `selectedCategory`, and context).

Our Analytics API retrieves both collections and filters by a time window (7 days, 30 days, or all-time) using the `timestamp`. The events are loaded into a pandas DataFrame to compute, per channel:

* **Unique users** (distinct `userId` per channel).
* **Total clicks** (number of events).

Results are exposed via the `/search_vs_browse_success` endpoint and visualized in Power BI with:

* A **table** comparing `unique_users`, `total_clicks`, and `avg_clicks_per_user` for **search_bar** vs **category_chip**.
* A **clustered bar chart** to contrast volumes across channels.
* An optional **combo chart** (columns = users, line = avg clicks/user) to show reach and intensity.

This is a **Type 2** question because it measures user behavior to explain **how** users successfully discover products through different in-app pathways:

* **For users:** informs UX improvements (e.g., emphasize the channel that drives more successful discovery, refine copy and entry points).
* **For product & growth teams:** clarifies which channel has greater reach (unique users) and engagement depth (avg clicks/user), guiding navigation, search tuning, and homepage layout.
* **For internal analytics:** establishes a repeatable KPI for discovery effectiveness by channel, trackable over time and across releases.

---

**Type 4: How many clicks do university club items receive, and what is the potential for an "official store" feature?**
To answer this question, we instrumented the app to log product interactions through the product_click_events collection in Firestore. Each time a user views the detail screen of a product (i.e., when the product is clicked), an event is stored. This event includes metadata such as the productId, timestamp, and the corresponding category name.

The backend API exposes an endpoint /clicks_by_category, which aggregates these events by category. Events can be filtered by a time window (last 7 days, last 30 days, or all-time). After filtering, the backend groups the events by category using a pandas DataFrame, counting how many clicks each category received. The final result is a JSON array showing click counts per category.

This allows us to directly quantify how many users are interacting with products labeled as "University Club", compared to other categories. Since this category is meant to showcase club merchandise and event-related items, it gives insight into:
* Whether there's organic demand for club-related products
* How visible and attractive these listings are to users
* The potential viability of launching an "Official Store" feature for university clubs

This question is classified as Type 5 because it uses internal behavioral data (click logs) to create external value:
For users: High click-through rates suggest interest, which could justify personalizing the app by featuring these items more prominently (Type 2 usage).
For student clubs: Aggregated engagement data can help pitch a more scalable and official marketplace space (Type 4 implications).
For the product team: This serves as a validation point for exploring a dedicated "Official Store" feature, potentially monetizable or brand-enhancing.

---

**Type 5: What category of products are the most searched for?**

To answer this question, we collected user search behavior by logging every search interaction performed in the app. Each time a user selected a category chip, an event was recorded in the `product_search_events` collection within Firestore. These events included metadata such as the `userId`, the exact `timestamp`, the `query` string (if any), the `selectedCategory`, and a session ID.

To process this data, our API retrieves all events and filters them by time window (7 days, 30 days, or all-time), based on the `timestamp` field. The raw events are loaded into a pandas DataFrame, where we perform a grouped aggregation by the `selectedCategory` field to compute the number of times each category was searched within the specified window.

This question is classified as **Type 5** because it leverages **aggregated internal behavioral data** to create **external value**:

* For **users**, this information can be used to personalize their experience by recommending trending categories through **notifications** or curated landing pages (Type 2 question usage).
* For **product teams and partners**, it reveals which types of products are gaining attention over time, guiding **commercial strategies**, **feature prioritization**, and potential **category partnerships** (Type 4 implications).
* For **internal analytics**, it enables the tracking of content trends and the effectiveness of search UX.
---

**Type 1: In average, how long does the app take to launch?**

To answer this question, we track the app's launch time by recording a timestamp when the app starts (in `main.dart`) and another one after the first screen fully renders. The difference gives us the launch duration in milliseconds, which we store in a Firestore collection called `start-time` along with basic info like userId, sessionId, and timestamp.

Our Analytics API (built with FastAPI by the analytics team) queries this collection and calculates the average launch time. The `/average_start_time` endpoint accepts a time filter—either 7 days, 30 days, or all-time—and returns the average launch time in milliseconds for that period.

In Power BI, we visualize this with a simple bar chart showing the average launch time for each time window (7d, 30d, all-time), making it easy to see if the app is getting faster or slower over time.

This is a Type 1 question because it measures technical performance:

- **For developers**: helps spot if a new update made the app slower and needs optimization.
- **For product teams**: sets a baseline for acceptable performance and user experience.
- **For analytics**: creates a simple metric we can track over time to ensure the app stays fast.
---

**Type 4: What are the peak buying and selling periods during the semester?**

To answer this question, we aggregate weekly sales from Firestore:

* **sales** → one doc per sale (contains `created_at` (Timestamp), `price` (number), `status`, `buyer_ref`, `seller_ref`, `post_ref`).  
 
Our Analytics API filters by a time window (7 days, 30 days, **6 months**, or all-time) using `created_at`, then buckets by **full ISO weeks (Mon–Sun)** to compute per week:

* **sales** (number of sales)
* **total_revenue** (sum of `price`)

Results are exposed via the **`/weekly_sales_series?window=7d|30d|6m|all&status=all|completed|pending`** endpoint. Example row:
* `{"week":"2025-09-29-2025-10-05","sales":12,"total_revenue":3410000.0}`

Visualized in Power BI with:

* A **combo chart** — columns = `sales` (weekly volume), line = `total_revenue` (weekly revenue).
* A **table** — `week`, `sales`, `total_revenue`.

This is a **Type 4** question because it uncovers **temporal patterns** that guide strategy:

* **For growth & marketing:** time promos and campaigns around peak weeks; add boosters in slow weeks.
* **For operations:** plan inventory and moderation capacity during high-demand periods.
* **For analytics:** track seasonality across semesters/releases and quantify lift from interventions.

---

**Type 3: What percentage of users actively use the search filter system (by price, category)?**

To answer this question we instrumented one event stream in Firestore:

- **`filter_usage_events`** → an event every time a user applies a filter in search/browse.  
  **Fields:** `userId`, `timestamp`, `filter_used` (e.g., `price`, `category`), `sessionId`.

**Active users (baseline / denominator)**  
We divide by **active users in the same window**, defined as the **distinct `userId` values found in the `start-time` collection** (i.e., users who launched the app during the window). This is what’s implemented today.

**Endpoint**

```
GET /filter_usage_share?window=7d|30d|6m|all
```

- `window` (default `6m`) trims both the baseline (`start-time`) and `filter_usage_events` by `timestamp`.

**Output (row-based, Power BI friendly)**

Each row contains:

- `filter` — filter name (e.g., `price`, `category`, or `any_filter`)
- `users` — unique users who used that filter in the window
- `active_users` — total active users in the window (from `start-time`)
- `percentage` — `users / active_users * 100`

We also return a row for **`any_filter`** (users who applied at least one filter) to show overall adoption.

**Example response**

```json
[
  {"filter":"price","users":42,"active_users":200,"percentage":21.0},
  {"filter":"category","users":30,"active_users":200,"percentage":15.0},
  {"filter":"any_filter","users":60,"active_users":200,"percentage":30.0}
]
```

**Visualizations in Power BI**

- **Bar chart:** `filter` on X-axis, `percentage` on Y-axis (adoption by filter type).
- **Table:** columns `filter`, `users`, `active_users`, `percentage` to show raw counts and the computed percentage.

---

# Architectural Design
## Domain Model
<img width="1994" height="1457" alt="image" src="https://github.com/user-attachments/assets/e9dd00ff-00df-4e4a-86e7-2088f1418057" />

## Firebase Collections

<img width="473" height="676" alt="image" src="https://github.com/user-attachments/assets/d0881236-59e8-4b5d-a2f7-d6405f3f0d0e" />

---
## Deployment Diagram

<img width="3098" alt="deployment diagram" src="https://github.com/user-attachments/assets/3ca13380-b136-46a7-982e-bc2f4462549b" />


This diagram shows two interaction paths: analytics users working with dashboards, and end users using the mobile app.

Analytics path. Analysts access Power BI dashboards on their workstations. The dashboards call FastAPI endpoints over HTTP to retrieve metrics. FastAPI runs on an Ubuntu cloud server and hosts the analytics engine, which queries a PostgreSQL Analytics DB over TCP/IP. That database is populated from Firebase—using data stored in Firestore/Database and assets in Firebase Storage—so the dashboards can answer the defined business questions.

Mobile app path. Real users interact with the Mercandes mobile app on iOS/Android (built with Flutter/Kotlin). Within the app, View, ViewModel, and Model components orchestrate UI and logic. The app uses the Firebase SDK to access Authentication, Database/Firestore, and Storage services over TCP/IP. It also uses a Bluetooth library and a Coordinates (location) library to enable context-aware features (e.g., identifying on-campus sellers and nearby exchanges).

Protocols. External service communication occurs over TCP/IP (and HTTP for FastAPI), while Bluetooth is used locally on the device.


---
## Components Diagram
### Kotlin
<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/34cf1b19-8ee4-42cd-a908-3013aebd90f0" />

This diagram documents the architecture of our Kotlin Android app implemented with the MVVM (Model–View–ViewModel) pattern. The system is organized into three horizontal layers. The View layer (blue) comprises all Compose screens—e.g., LoginScreen, SignUpScreen, ProfileScreen, ProductScreen, PostScreen, CategoryScreen, CategoryFeedScreen, and ChatScreen. Navigation across these screens is managed by AppNavHost, which centralizes routing and bottom-bar behavior. Views are light: they render UI and forward user intents to their ViewModels.

The ViewModel layer (green) holds the presentation logic for each feature—LoginAuthViewModel, SignUpAuthViewModel, ProfileViewModel, SellerViewModel, HomeViewModel, ProductViewModel, PostViewModel, CategoriesViewModel, CategoryFeedViewModel, and ChatViewModel. Each ViewModel exposes state and handles events from its corresponding screen, but never touches data sources directly. Instead, it invokes use cases defined in the Model layer, keeping UI code testable and organized.

The Model layer (purple) encapsulates the app’s domain logic and data access. Use cases (yellow boxes) express concrete actions—e.g., ExecuteSignIn, ExecuteSignUp, GetCurrentUser, GetUserProfile, UpdateUserProfile, GetSellerInfo, GetProducts, GetProductById, CreatePost, GetSellerProducts, GetCategories, GetProductsByCategory, SendMessage, GetMessages, and GetChatList. These use cases delegate to repositories (pink): AuthRepository, UserRepository, ProductRepository, PostRepository, CategoryRepository, and ChatRepository, which abstract the underlying services.

Finally, external services (dark blue) represent the infrastructure the repositories talk to. Authentication flows through Firebase Auth; user, product, post, category, and chat data are stored in Firebase Firestore; media assets are stored in Firebase Storage. This directional dependency—View → ViewModel → Use Case → Repository → External Service is enforced throughout the code, preserving separation of concerns, improving testability, and allowing features to evolve independently.

### Flutter
<img width="1000" height="arquitectura_mvvm" alt="arquitectura_mvvm" src="https://github.com/user-attachments/assets/99f31f2b-9eaf-4153-925b-8a5b9b3b4494" />

This diagram documents the architecture of our Flutter app implemented with the MVVM (Model–View–ViewModel) pattern. The system is organized into three horizontal layers. The View layer (blue) comprises all screens—LoginScreen, SignupScreen, HomeScreen, ProfileScreen, CreatePostScreen, ProductDetailScreen, CategoriesScreen, CategoryProductsScreen, ChatScreen, MessagesScreen, and SalesScreen. Each screen is responsible solely for rendering UI and forwarding user interactions to its corresponding ViewModel. Navigation between screens is handled by Flutter's routing system, keeping the view logic lightweight and declarative.

The ViewModel layer (yellow) holds the presentation logic for each feature—LoginViewModel, SignupViewModel, HomeViewModel, ProfileViewModel, CreatePostViewModel, ProductDetailViewModel, CategoriesViewModel, CategoryProductsViewModel, ChatViewModel, MessagesViewModel, and SalesViewModel. Each ViewModel exposes state through reactive streams (using ChangeNotifier or similar) and handles events from its screen. ViewModels never access data sources directly; instead, they delegate all data operations to repositories in the Model layer, ensuring the UI remains testable and decoupled from business logic.

The Model layer (pink/purple) encapsulates the app's domain logic and data access. Repositories—AuthRepository, UserRepository, PostRepository, CategoryRepository, ChatRepository, SaleRepository, and StorageRepository—abstract the underlying infrastructure and provide a clean API for ViewModels. These repositories delegate to services (red): AuthService manages Firebase Authentication; FirestoreService handles all Firestore database operations; StorageService manages Firebase Storage for media uploads; and ChatService orchestrates real-time messaging. Data models (User, Post, Category, Chat, Sale) define the domain entities used throughout the application.

Finally, the Firebase Backend (Firestore) serves as the single source of truth for all persistent data. This unidirectional dependency flow—View → ViewModel → Repository → Service → Firebase—is enforced throughout the codebase, preserving separation of concerns, improving testability, and allowing features to scale independently as the marketplace grows.

## Design Patterns

### Kotlin
#### Repository
<img width="388" height="624" alt="Diagrama en blanco - Patterns" src="https://github.com/user-attachments/assets/a227453e-e05f-414f-abea-23420d57abd9" />

The project adopts the Repository Pattern to create a clear separation between the data access layer and the business logic. In this case, the `LocationRepository` interface defines the contract for handling location-related operations through methods like `getCurrentLocation()` and `isInCampus(location: Location)`. This abstraction allows the UI layer (e.g., `HomeScreen`) to access context-aware features such as checking if a user is on campus, without depending on how the location data is retrieved or processed.

``` kotlin
class LocationRepositoryImpl(private val context: Context) : LocationRepository {

    private val fusedLocationClient: FusedLocationProviderClient by lazy {
        LocationServices.getFusedLocationProviderClient(context)
    }

    @SuppressLint("MissingPermission")
    override suspend fun getCurrentLocation(): Location? = suspendCancellableCoroutine { ... }

    override fun isInCampus(location: Location?): Boolean { ... }
}
```

The concrete implementation, `LocationRepositoryImpl`, handles the specifics of accessing the device’s GPS, managing permissions, and calculating whether a given location falls within the campus boundaries. This shields the rest of the application from low-level location logic and makes the system more modular. This pattern brings several benefits to the project. By encapsulating the location logic in a repository, it becomes easier to swap out or mock location providers (e.g., using a mock location service for testing).

---

#### Observer

<img width="388" height="624" alt="observer_diagram" src="https://github.com/user-attachments/assets/0b387d63-42ef-415b-be96-9d54c4e042e1" />


The project applies the **Observer Pattern** through the interaction between `ViewModel` classes and the UI layer built with Jetpack Compose. In this architecture, the `ViewModel` acts as the *Subject* that holds and exposes application state, while the Compose `Screen` functions act as the *Observers* that automatically update their UI when the state changes.

For example, in the login feature, `LoginAuthViewModel` manages the authentication process and communicates results to the UI using callbacks such as `onSuccess` and `onError`. The `LoginScreen` observes these changes and reacts by either navigating to the next view, displaying an error message, or showing a loading indicator.

```kotlin
// ViewModel (Subject)
@HiltViewModel
class LoginAuthViewModel @Inject constructor(
    private val auth: FirebaseAuth
) : ViewModel() {
    fun signIn(email: String, password: String, onSuccess: () -> Unit, onError: (String) -> Unit) {
        viewModelScope.launch {
            try {
                auth.signInWithEmailAndPassword(email, password).await()
                onSuccess()
            } catch (ex: Exception) {
                onError("Login failed")
            }
        }
    }
}

// Screen (Observer)
@Composable
fun LoginScreen(
    onLogin: (String, String, (Boolean) -> Unit) -> Unit,
    errorMessage: String? = null
) {
    var isLoading by remember { mutableStateOf(false) }

    Button(
        onClick = { onLogin("user@uniandes.edu.co", "password") { loading -> isLoading = loading } }
    ) {
        if (isLoading) CircularProgressIndicator() else Text("Sign In")
    }

    errorMessage?.let {
        Text(text = it, color = MaterialTheme.colorScheme.error)
    }
}
```

This pattern ensures a reactive flow: when the state in the `ViewModel` changes, the UI layer updates automatically without needing direct queries or manual refreshes. The Observer pattern makes the system more maintainable, decoupled, and testable, since the UI does not need to know the internal details of authentication or other logic.

---

#### Factory Method

<img width="388" height="624" alt="factory_diagram" src="https://github.com/user-attachments/assets/518c1a67-48de-4827-9e93-6e7582f103d2" />


The **Factory Method Pattern** is applied in the transformation of raw Firestore documents into domain entities. Instead of creating `PostEntity` objects directly in multiple places, the repository encapsulates this logic in a dedicated factory method, `mapToEntity()`.

This approach centralizes the construction of entities, ensuring consistency and avoiding code duplication. It also makes the system more resilient to schema changes in Firestore, since only the factory method needs to be updated if the data model evolves.

```kotlin
class FirestorePostsRepository(
    private val db: FirebaseFirestore
) : PostsRepository {

    override suspend fun getNewPosts(limit: Int): List<PostEntity> {
        val qs = db.collection("posts")
            .whereGreaterThanOrEqualTo("created_at", Timestamp(Date()))
            .limit(limit.toLong())
            .get()
            .await()

        return qs.documents.map { snap -> mapToEntity(snap) }
    }

    // Factory Method
    private fun mapToEntity(snap: DocumentSnapshot): PostEntity {
        val data = snap.data ?: emptyMap<String, Any?>()
        return PostEntity(
            id = snap.id,
            title = data["title"] as? String ?: "",
            description = data["description"] as? String ?: "",
            price = (data["price"] as? Number)?.toLong() ?: 0L,
            images = (data["images"] as? List<*>)?.mapNotNull { it as? String } ?: emptyList(),
            userRef = data["user_ref"] as? String ?: "",
            status = data["status"] as? String ?: "",
            createdAt = (data["created_at"] as? Timestamp)?.toDate()
        )
    }
}
```

By using a factory method, the repository ensures that `PostEntity` instances are always created in a controlled and consistent manner. This makes the codebase easier to maintain, test, and extend, as all entity creation logic is centralized and decoupled from the UI or business logic layers.

### Flutter
### Strategy
<img width="1668" height="490" alt="image" src="https://github.com/user-attachments/assets/e003728c-62a3-4c81-a080-4e831db6de7f" />

The project applies the Strategy Pattern through the interaction between the FiltersContext and various FilterService implementations. In this architecture, the FiltersContext acts as the Context that holds a reference to a strategy and delegates the filtering logic, while the FilterService subclasses act as the Concrete Strategies that encapsulate different filtering algorithms for posts.

For example, in the product filtering feature, FiltersContext manages the overall filtering process and communicates results to the UI layer (e.g., in category_products_screen.dart). The screen can set different strategies based on user selection (e.g., price ascending, newest, or price range) by calling setFilterService with the appropriate concrete strategy, allowing dynamic switching of filtering behavior without altering the context's interface.

``` dart
// Context
class FiltersContext {
  // ...existing code...
  void setFilterService(FilterService filterService) {
    _filterService = filterService;
  }

  Future<List<Post>> filter() async {
    // ...existing code...
    final categoryRef = db.collection('categories').doc(categoryId);
    await _filterService!.filter(postsCollection, categoryRef);
    final posts = await _filterService!.getPosts();
    // ...existing code...
    return posts;
  }
}

// Concrete Strategy
class PriceAscendingFilterService extends FilterService {
  @override
  Future<void> filter(CollectionReference<Map<String, dynamic>> postsReference,
      DocumentReference<Map<String, dynamic>> categoryRef) async {
    final snapshot = await postsReference
        .where('category_id', isEqualTo: categoryRef)
        .orderBy('price', descending: false)
        .get();
    this.snapshot = snapshot;
  }
}
```

This pattern ensures flexible and extensible filtering: when the user selects a different filter option, the context switches the strategy seamlessly without modifying the client code. The Strategy pattern makes the system more maintainable and adheres to the Open-Closed Principle, as new filtering strategies (e.g., for ratings or location) can be added by creating new subclasses of FilterService without changing existing code. It also promotes better testability, since each strategy can be unit-tested independently.

### Singleton

<img width="1236" height="604" alt="image" src="https://github.com/user-attachments/assets/5f9633ff-8921-4283-ba86-a6e87c56a0ca" />

```dart
// lib/services/auth_service.dart
class AuthService {
  AuthService._internal();

  static final AuthService _instance = AuthService._internal();

  factory AuthService() => _instance;
}
```

The diagram illustrates how both AuthService and StorageService act as singletons by private constructors. Every screen that requires authentication or storage tasks reuses the same initialized resources, which keeps Firebase session state consistent, avoids redundant setup work, and streamlines dependency management across the UI flows.

[Source of truth](https://refactoring.guru/es/design-patterns/singleton)

### Proxy

The project applies the Proxy Pattern through the interaction between ChatApi (the Proxy) and the existing static ChatService (the Real Subject). In this architecture, the UI screens (MessagesScreen and ChatScreen) call ChatApi, which exposes the same interface as ChatService, adds debug logging + timing, and then forwards each call to ChatService without changing its behavior.

<img width="1600" height="670" alt="image" src="https://github.com/user-attachments/assets/a68072c2-05b2-4eb9-9eb5-b68eb570e8d4" />

```dart
// lib/services/chat_api.dart
class ChatApi {
  Future<String> getOrCreateProductChat(String productId, String sellerId) =>
      ChatService.getOrCreateProductChat(productId, sellerId);

  Stream<List<ProductChat>> streamUserChats() =>
      ChatService.streamUserChats();

  Future<void> sendMessage({required String chatId, String? text, String? imageUrl}) =>
      ChatService.sendMessage(chatId: chatId, text: text, imageUrl: imageUrl);
}
```


In the messaging feature, MessagesScreen (conversations list) and ChatScreen (single thread) depend on ChatApi instead of calling ChatService directly. ChatApi mirrors ChatService’s methods (getOrCreateProductChat, getChatInfo, message streams, sendMessage, markMessagesAsRead) and wraps each call with lightweight observability (debug-only logs and latency measurement), then delegates to ChatService, which continues to handle Firestore/Storage operations exactly as before.

```dart
// lib/screens/chat_screen.dart
class _ChatScreenState extends State<ChatScreen> {
  final ChatApi _chat = ChatApi();
  String? _chatId;

  @override
  void initState() { super.initState(); _init(); }

  Future<void> _init() async {
    _chatId = widget.chatId.isEmpty
        ? await _chat.getOrCreateProductChat(widget.productId, widget.sellerId)
        : widget.chatId;
  }

  Future<void> _send(String text) =>
      _chat.sendMessage(chatId: _chatId!, text: text.trim());
}
```

```dart
// lib/screens/messages_screen.dart  (list conversations)
class _MessagesScreenState extends State<MessagesScreen> {
  final ChatApi _chat = ChatApi();
  @override
  void initState() {
    super.initState();
    _sub = _chat.streamUserChats().listen((c) => setState(() => _chats = c));
  }
}
```

This pattern provides transparent observability and safer evolution: the UI calls a single proxy (ChatApi) that forwards to ChatService while adding debug-only logging and timing, without modifying client code. The Proxy pattern keeps the system maintainable and adheres to the Open-Closed Principle, since cross-cutting concerns (e.g., retries, caching, analytics) can be added in the proxy without changing screens or the core service. It also improves testability, as ChatApi can be mocked in widget tests to isolate Firestore and network effects.

#### 3
# Implemented Features
## a. Functionality that uses at least one sensor in the phone
For the sensor-based functionality, we integrated the device camera to let users capture item photos directly from the app. From the “Add more photos” action, users can choose Camera or Gallery; selecting Camera opens the system camera to take a picture, which is then securely stored via a FileProvider URI and added to the post as a thumbnail. The feature supports multiple images, inline deletion (small “X” on each thumbnail), and placeholders to guide the user before any photo is added. Leveraging the camera sensor streamlines listing creation—users don’t need to leave the app or pre-save images—resulting in faster, more trustworthy posts with up-to-date, authentic photos.
## b. Functionality that answers type 2 questions

For Type-2 information needs, we implemented a category search page and a search bar that let students quickly locate posts by topic or keyword. When a user taps a category chip or submits a query, the app filters the catalog and surfaces relevant listings, effectively answering questions like “What’s available in this category?” or “Where can I find this specific item?”. Logging these interactions also supports later analysis and personalization while keeping the experience organized and fast.

## c. Functionality that is context aware
For the context-aware functionality, we implemented a feature that, based on the user’s location, determines whether the seller or vendor is within the university campus. This improves the user experience by providing clearer and more relevant information when browsing posts, as students can immediately identify if the exchange can take place on campus. By highlighting sellers that are nearby, the app increases convenience and trust, helping users decide more efficiently where and with whom to engage in transactions.
## d. Functionality that is considered as a smart feature
For the smart feature functionality, we implemented Bluetooth connectivity between devices to confirm a purchase. This allows the buyer and seller to establish a secure, device-to-device connection at the moment of the transaction, ensuring that both parties are physically present. By confirming the purchase through Bluetooth, the app adds an extra layer of trust and reliability, minimizing the risk of fraud and creating a seamless experience for finalizing exchanges.
## e. Functionality that allows users authentication

For authentication, we implemented account creation and login with institutional email verification so only members of the university community can access the platform. This controlled onboarding increases trust and safety across transactions, while session management ensures a smooth return experience. By restricting access to verified users, the app preserves a secure environment tailored to campus dynamics.

## f. Functionality that uses external services

For external services, we integrated a recommendation system that uses recorded user interactions—such as clicks on products and category selections—to generate personalized suggestions on the home screen. By processing these signals with a backend service, the app highlights items that align with each student’s interests, improving discovery and engagement while continuously adapting to evolving browsing behavior.

# Ethics Video

[Video Here](https://uniandes-my.sharepoint.com/:v:/g/personal/n_casasi_uniandes_edu_co/EWtsAfPGSYxBgs0gIiXpdrcBYXH1tcjM44ijdCXqiuRvGQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=VsE7dy)

# Link to releases

[Group 23 Flutter](http://github.com/ISIS3510-MOVILES-TEAM23/Team-23-Flutter/releases/tag/2.0.0)

[Group 23 Kotlin](https://github.com/ISIS3510-MOVILES-TEAM23/Team-23-Kotlin/releases/tag/v.2.0.0)



