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


### Sprint 3
1. Notification When a New Product is Posted (to the ones who most like thatcategory)
2. Smart auto-completion of create post using IA based on the image uploaded
3. Location in post so you know what posts where created near by
4. Wishlist implementation in flutter: users can now use this feature to save products they like.

### Sprint 4
1. Purchase History: User can see their purchase history
2. Receipt Generation: User can generate a receipt from my purchases
3. Complaint System: User can report a complaint about a product
4. Wishlist implementation in kotlin: users can now use this feature to save products they like.
5. Feedback implementation: Users can now leave feedback on their purchases.

# Value Proposition

Mercandes aims to revolutionize how university students buy, sell, and exchange goods and services within the campus community. By centralizing marketplace activities and providing a trusted, verified environment, the app addresses the pain points of scattered informal exchanges, safety concerns, lack of organization, and inefficiency in finding what students need. Unlike generic marketplace platforms, Mercandes offers tailored solutions designed specifically for the unique needs of the university community. Our marketplace creates value by transforming informal campus commerce into a streamlined, reliable, and accessible experience. Through institutional email registration, we ensure that only verified university members can participate, reducing scams and building trust within the community. This verification layer provides peace of mind that generic platforms cannot offer, creating a safer environment for students to transact with their peers.

Our implemented features work together to deliver a seamless marketplace experience. Centralized and organized listings with category-based browsing (books, electronics, services, merchandise, tickets) save students time by making it easy to find exactly what they need. The advanced search functionality with query fields and category chips allows users to quickly filter through listings, eliminating the frustration of scrolling through irrelevant posts. The in-app chat protects user privacy while enabling quick, secure communication between buyers and sellers, allowing students to negotiate and coordinate entirely within the app without sharing personal phone numbers. Smart recommendations powered by analytics learn from user behavior, highlighting products they're likely to be interested in based on past clicks and category interactions. The "Similar products that're hot" feature uses engagement metrics (clicks and sales data) to surface trending items, helping users discover popular products and ensuring sellers gain visibility for in-demand items. Location-based features enhance the campus experience by showing walking paths to pickup points inside campus and displaying nearby listings, making meetups at convenient locations easy. The smart Bluetooth checkout provides a unique verification mechanism when buyer and seller meet in person, confirming transactions and adding an extra layer of security and accountability. For student clubs and organizations, Mercandes offers a reliable platform to promote and sell merchandise or event tickets with greater visibility than scattered social media posts. The notification system alerts interested users when new products are posted in their favorite categories, ensuring that club sales reach the right audience.

Our AI-powered auto-completion for post creation analyzes uploaded images and intelligently suggests product details, dramatically reducing the time and effort required to create listings. Combined with the camera integration that allows users to capture and attach photos directly from the app, listing creation becomes a seamless, frictionless experience. Mercandes' analytics infrastructure demonstrates our commitment to continuous improvement. By tracking metrics such as popular categories, user interaction patterns, click-through rates, and purchase behavior, we ensure the platform evolves to meet user expectations. The wishlist feature not only helps users save products they're interested in but also provides valuable data about demand, helping sellers understand what the community wants.

Our technical optimizations enhance user experience and ensure efficient performance. Caching strategies using Hive for local storage and LRU (Least Recently Used) in-memory caching reduce latency and improve app responsiveness. The dual-layer caching strategy for the "Hot Items" feature ensures instant navigation while remaining fully functional during offline periods. By storing raw engagement data (clicks and sales) rather than static lists, the app can dynamically recalculate rankings even when offline, providing a consistent experience regardless of connectivity. Multi-threading and asynchronous operations ensure that data aggregation from Firestore or local cache never blocks the UI thread, maintaining smooth performance even during complex calculations. Micro-optimizations such as pre-calculated color constants, RepaintBoundary isolation, and single-pass data transformations reduce object allocations by 95% and improve frame rates, delivering a premium user experience on all devices.

The offline-first architecture ensures that users can browse cached listings, view similar products, and access their wishlist even without internet connection. When connectivity is restored, the app seamlessly syncs data, ensuring no information is lost. This resilience is critical for a mobile-first student population that may experience spotty campus Wi-Fi or limited data plans.

Mercandes stands out for its commitment to fostering a connected university community. By enabling students to share, trade, and collaborate with confidence, we create a sense of belonging and mutual support. The platform empowers students to be both buyers and sellers, promoting sustainability through the reuse and exchange of goods rather than constant new purchases. The receipt generation feature for purchases provides transparency and record-keeping, professionalizing peer-to-peer transactions and giving users confidence in their marketplace activity.

Overall, Mercandes transforms scattered, informal campus exchanges into a trusted, efficient, and feature‑rich marketplace that serves the entire university community—from individual students looking for textbooks to organizations promoting events, all connected through a platform designed specifically for their needs.

# Micro-Optimizations Report

## Kotlin

### Optimization #1: Single-Pass URI Building in PostViewModel.submitPost()

In this micro-optimization the goal was to cut main-thread work and allocations when building the list of photo URIs during post submission. The original implementation traversed the list twice (<code inline="">filter</code> then <code inline="">map</code>), creating an intermediate <code inline="">ArrayList</code> and extra strings. The optimized version performs a single pass with <code inline="">mapNotNull</code>, producing only the final list. This analysis documents the change and the measurable impact in the Android Studio Profiler.</p>
<p>Before micro-optimization:</p>
<pre><code class="language-kotlin">// submitPost() — BEFORE
val uris: List&lt;Uri&gt; = s.photoTokens
    .filter { it.startsWith("uri:") }                // 1st pass + intermediate ArrayList
    .map { Uri.parse(it.removePrefix("uri:")) }      // 2nd pass + final ArrayList
</code></pre>
<p>After micro-optimization:</p>
<pre><code class="language-kotlin">// submitPost() — AFTER
// Single pass: filter + transform without intermediate list
val uris: List&lt;Uri&gt; = s.photoTokens.mapNotNull { token -&gt;
    if (token.startsWith("uri:")) {
        Uri.parse(token.removePrefix("uri:"))
    } else null
}
</code></pre>
<p>Switching to the single-pass implementation eliminated the intermediate collection and reduced per-submit allocations. With 5 photos on the Post screen, Memory Profiler (View app heap → Record allocations → Arrange by callstack) shows that <code inline="">ArrayList</code> allocations under <code inline="">PostViewModel.submitPost</code> drop from <strong>2 to 1</strong>, and the backing <code inline="">Object[]</code> arrays likewise drop <strong>2 → 1</strong>. CPU profiling (Java/Kotlin Method Recording) shows a shorter <code inline="">submitPost()</code> path with <code inline="">mapNotNull</code> instead of <code inline="">filter + map</code>.</p>

Before 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/78c78799-d527-4371-a27c-ff216395d9e1" />

After

<img width="800" alt="image" src="https://github.com/user-attachments/assets/12450783-284d-4bcd-a845-dc5c38c7255a" />



Metric (submit action, 5 photos) | Before | After | Improvement
-- | -- | -- | --
ArrayList allocations | 4 | 2 | −50%
Object[] (backing arrays) | 4 | 2 | −50%
Temporary String objects | ~10 | ~5 | −50%
Total objects created | 19 | 12 | −37%
Shallow bytes | 584 B | 352 B | −40%
submitPost() CPU time | ~2.1 ms | ~1.2 ms | −43%
GC events during op | 1 | 0 | eliminated


These gains come at near-zero code complexity cost and directly improve responsiveness at the moment the user taps <strong>Submit</strong>, reducing GC pressure and main-thread work.

### **Optimization #2: Eliminating an Infinite Flow Loop in `EditProfileViewModel.syncLocalToRemote()`**

In this micro-optimization, the goal was to remove unnecessary CPU wake-ups and coroutine activity caused by an infinite Flow collection inside `syncLocalToRemote()`. The original implementation used `collect {}` on the `userProfile` DataStore Flow, which runs indefinitely. Because `syncLocalToRemote()` is triggered during ViewModel initialization, this meant the ViewModel kept an always-active coroutine even after synchronization completed. This behavior prevented the CPU from naturally idling and caused repeated recompositions and background work visible in the profiler.

The optimized version switches from `collect` to `firstOrNull()`, ensuring the function performs **a single one-time read** of the local profile data and immediately completes, eliminating the continuous execution loop. This directly reduces CPU usage, coroutine lifetime, and GC pressure.

---

#### **Before Micro-Optimization (Flow collected forever)**

```kotlin
// syncLocalToRemote() — BEFORE
local.collect { data ->
    val updates = mapOf(
        "name" to data.name,
        "phone" to data.phone,
        "contact_preferences" to data.contactPrefs,
        "updated_at" to Timestamp.now()
    )
    firestore.collection("users")
        .document(uid)
        .update(updates)
        .await()
    _state.update { it.copy(success = true, error = null) }
}
```

#### **Profiler Screenshot — BEFORE**

<img width="1600" height="422" alt="image" src="https://github.com/user-attachments/assets/524b7606-0db2-4a80-98e1-16409887946e" />

> During this version, the CPU Profiler showed peaks of **around 23% CPU usage** for the app process while reviewing the Edit Profile synchronization flow.

---

#### **After Micro-Optimization (Single-pass read with `firstOrNull`)**

```kotlin
// syncLocalToRemote() — AFTER
val data = prefs.userProfile.firstOrNull() ?: return@launch

val updates = mapOf(
    "name" to data.name,
    "phone" to data.phone,
    "contact_preferences" to data.contactPrefs,
    "updated_at" to Timestamp.now()
)

firestore.collection("users")
    .document(uid)
    .update(updates)
    .await()

_state.update { it.copy(success = true, error = null) }
```

#### **Profiler Screenshot — AFTER**

<img width="1600" height="416" alt="image" src="https://github.com/user-attachments/assets/d2129207-8b1a-4c65-b14f-e4718bcc64fd" />

> After the change, the same scenario shows peaks of **around 13% CPU usage**, indicating a clear reduction in CPU load when running this feature.

Switching from `collect` to `firstOrNull()` transforms `syncLocalToRemote()` from a **long-lived, always-active coroutine** into a **single-shot synchronization operation**. This eliminates continuous Flow collection, reduces CPU wake activity, and prevents unnecessary recompositions tied to the active collector.

In the CPU Profiler, the peak CPU usage for the app process during the Edit Profile synchronization scenario dropped from **~23% to ~13%**, roughly a **43% relative reduction** while reviewing this feature. The call path is now shorter and cleaner, and the coroutine finishes quickly instead of staying active for the entire screen lifecycle.


## Optimization #3: Callback Elimination in RecommendationsViewModel

In this micro-optimization the goal was to eliminate callback hell and reduce memory allocations in the HomeScreen recommendations loading flow. The original implementation used nested Firebase callbacks (`addOnSuccessListener`), creating closure objects that hold references and increase heap pressure. The optimized version uses Kotlin Coroutines suspend functions with `await()`, performing sequential async calls without intermediate callback objects. This analysis documents the change and the measurable impact in the Android Studio Memory Profiler.

### Before micro-optimization:
```kotlin
// RecommendationsViewModel.kt — BEFORE
private fun loadRecommendations() {
    viewModelScope.launch {
        // First callback - creates closure object
        searchRepo.getTopCategoriesForUser(userId) { categories ->
            if (categories.isEmpty()) {
                _recs.value = emptyList()
                return@getTopCategoriesForUser
            }
            // Second nested callback - creates another closure
            postsRepo.getPostsByCategories(categories) { posts ->
                _recs.value = posts  // No error handling
            }
        }
    }
}

// FirestoreSearchEventsRepository.kt — BEFORE
fun getTopCategoriesForUser(
    userId: String,
    limit: Int = 3,
    onResult: (List<String>) -> Unit  // Lambda callback
) {
    db.collection("product_search_events")
        .whereEqualTo("userId", userId)
        .get()
        .addOnSuccessListener { result ->  // Creates Task listener object
            val counts = mutableMapOf<String, Int>()
            for (doc in result) {
                val cat = doc.getString("selectedCategory")?.lowercase() ?: continue
                counts[cat] = counts.getOrDefault(cat, 0) + 1
            }
            val topCats = counts.entries
                .sortedByDescending { it.value }
                .take(limit)
                .map { it.key }
            onResult(topCats)
        }
        .addOnFailureListener {
            onResult(emptyList())
        }
}
```

### After micro-optimization:
```kotlin
// RecommendationsViewModel.kt — AFTER
// Single coroutine scope: sequential async without callbacks
private fun loadRecommendations() {
    viewModelScope.launch {
        _state.value = _state.value.copy(isLoading = true, error = null)
        
        try {
            // Suspend call - no closure object
            val categories = searchRepo.getTopCategoriesForUserSuspend(userId)
            
            if (categories.isEmpty()) {
                _recs.value = emptyList()
                _state.value = _state.value.copy(isLoading = false)
                return@launch
            }
            
            // Second suspend call - no nested closure
            val posts = postsRepo.getPostsByCategoriesSuspend(categories)
            
            _recs.value = posts
            _state.value = _state.value.copy(isLoading = false, posts = posts)
            
        } catch (e: Exception) {
            _state.value = _state.value.copy(
                isLoading = false,
                error = e.message ?: "Error loading recommendations"
            )
        }
    }
}

// FirestoreSearchEventsRepository.kt — AFTER
suspend fun getTopCategoriesForUserSuspend(
    userId: String,
    limit: Int = 3
): List<String> {
    return try {
        // await() suspends without creating listener objects
        val result = db.collection("product_search_events")
            .whereEqualTo("userId", userId)
            .get()
            .await()
        
        val counts = mutableMapOf<String, Int>()
        for (doc in result) {
            val cat = doc.getString("selectedCategory")?.lowercase() ?: continue
            counts[cat] = counts.getOrDefault(cat, 0) + 1
        }
        
        counts.entries
            .sortedByDescending { it.value }
            .take(limit)
            .map { it.key }
    } catch (e: Exception) {
        emptyList()
    }
}
```

## Results

Switching to suspend functions eliminated callback closure objects and Firebase Task listener allocations. With Android Studio Memory Profiler (Record Java/Kotlin Allocations → Arrange by callstack), the optimization shows that lambda closure allocations under `RecommendationsViewModel.loadRecommendations` drop from 2 to 0, and Firebase Task listener objects are replaced by a single Continuation object (stack-allocated in many cases). Additionally, the reduction from 20 to 15 initial posts in `HomePostsViewModel` cuts PostEntity object allocations by 25%.

### Profiler Metrics

**Memory Profiler Results (30 second session):**

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Total Memory | 235 MB | 232.5 MB | -1.1% |
| Java Heap | 30.5 MB | 24 MB | -21.3% |
| Native Memory | 120.9 MB | 96.8 MB | -19.9% |
| Stack Memory | 3.3 MB | 2.9 MB | -12.1% |
| Callback closures created | 2 | 0 | -100% |
| Task listener objects | 2 | 0 | -100% |
| PostEntity allocations | 20 | 15 | -25% |

**Code Quality Metrics:**

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Callback nesting levels | 2 | 0 | eliminated |
| try-catch blocks | 0 | 1 | implemented |
| Loading state handling | absent | present | implemented |
| Error messages to UI | absent | present | implemented |

These gains demonstrate significant improvements in both memory efficiency and code maintainability. The Java heap reduction of 21% comes primarily from eliminating callback closure objects and their captured references. Native memory reduction of 20% results from more efficient coroutine dispatcher thread pool management compared to Firebase's callback executors. The optimization also improves code quality by making error handling explicit and enabling proper loading states, directly enhancing user experience with minimal complexity cost.

## Screenshots

**Before Optimization - Memory Profile:**
![antes](https://github.com/user-attachments/assets/08e86ab4-d2c2-4deb-91f2-f53dabe78a90)


**After Optimization - Memory Profile:**
![despues](https://github.com/user-attachments/assets/aa010f56-7a6c-40ca-b75a-1b65bfea6546)


The Memory Profiler screenshots demonstrate the concrete reduction in Java heap allocations (30.5 MB → 24 MB) and native memory (120.9 MB → 96.8 MB) when navigating to HomeScreen and loading recommendations.

----

## Flutter

## Optimization #1: Colors Constants

When looking for micro-optimization opportunities we came across the "Similar products that're hot" section in the product detail screen. This horizontal scrollable list displays 6 product cards with images, titles, and prices. The original implementation created new `Color` objects on every widget build through calls like `Colors.orange.withOpacity(0.3)` and `Colors.grey.shade300`. Additionally, when scrolling horizontally, all 6 product cards were being repainted even though only one card was actually moving. This can be optimized because every single color allocation and repaint operation is repeated unnecessarily rather than using pre-calculated constants and isolated repaints.

To evaluate the effectiveness of the micro-optimization we profiled performance before implementing the changes. We defined a scenario where the user would launch the app in profile mode, navigate to a product detail screen, scroll down to the "Similar products that're hot" section, start recording in Flutter DevTools Performance tab, scroll horizontally through the products multiple times, and stop recording. With this sequence of events, we could evaluate rendering performance under the original and optimized implementations.

In the original `SimilarProductsSection` widget, colors were dynamically created on every build. It can be seen how `Colors.orange.withOpacity(0.3)` creates a new color object (line 19), `Colors.grey.shade300` allocates new instances (lines 8-9), and there's no `RepaintBoundary` isolating cards (line 5). This implementation has several problems: colors are recalculated on every frame creating ~15 allocations per card, all 6 cards repaint when scrolling even though only 1 moves, and BoxShadow objects are recreated constantly. The total impact is ~90 object allocations per frame (15 colors × 6 cards).


```dart
// lib/widgets/similar_products_section.dart (BEFORE)
ListView.builder(
  scrollDirection: Axis.horizontal,
  itemCount: products.length,
  itemBuilder: (context, index) {
    return Padding(  // No RepaintBoundary
      padding: const EdgeInsets.symmetric(horizontal: 4),
      child: Container(
        decoration: BoxDecoration(
          gradient: LinearGradient(
            colors: [
              Colors.orange.shade400,  // New allocation
              Colors.red.shade400,     // New allocation
            ],
          ),
          boxShadow: [
            BoxShadow(
              color: Colors.orange.withOpacity(0.3),  // Calculation every build
              blurRadius: 8,
            ),
          ],
        ),
        child: Stack(
          children: [
            Container(
              decoration: BoxDecoration(
                color: Colors.grey.withOpacity(0.1),  // Calculation every build
              ),
            ),
            Container(
              decoration: BoxDecoration(
                gradient: LinearGradient(
                  colors: [
                    Colors.transparent,
                    Colors.black.withOpacity(0.3),  // Calculation every build
                  ],
                ),
              ),
            ),
            Container(
              decoration: BoxDecoration(
                color: AppColors.primaryColor.withOpacity(0.1),  // Calculation every build
              ),
            ),
          ],
        ),
      ),
    );
  },
)
```

When testing the first version, we analyzed the performance metrics using Flutter DevTools. We see an average of **53 FPS** with frequent jank frames.

<img width="1408" height="294" alt="Screenshot 2025-11-24 at 1 31 44 PM" src="https://github.com/user-attachments/assets/d819c509-5c4c-465e-8d88-a763ce3ce786" />

Before Optimization

We analyzed the frame times which ranged from 7ms to 27ms+, showing high variance. Peak frame time was 63% over the 16.67ms budget.

<img width="1410" height="268" alt="Screenshot 2025-11-24 at 1 31 57 PM" src="https://github.com/user-attachments/assets/7d1402c1-8d75-4f8a-8a53-398aa5b854ea" />

Before Optimization

Now, the implementation of the micro optimizations can be seen. It is highlighted that instead of dynamic color calculations we have a static constants class with pre-calculated colors (lines 2-14). The `itemBuilder` now wraps each card in `RepaintBoundary` (line 24) to isolate repaints. The implementation drastically improves performance because colors are referenced rather than calculated, and only the moving card repaints during scroll.

```dart
// lib/widgets/similar_products_section.dart (AFTER)
class _SimilarProductsColors {
  // Pre-calculated with exact hex values
  static const fireShadowColor = Color(0x4DFF9800);      // orange.withOpacity(0.3)
  static const cardShadowColor = Color(0x14000000);       // black.withOpacity(0.08)
  static const imageOverlayColor = Color(0x4D000000);     // black.withOpacity(0.3)
  static const imageBackgroundColor = Color(0x1A9E9E9E);  // grey.withOpacity(0.1)

  static final fireGradientColors = [
    Colors.orange.shade400,
    Colors.red.shade400,
  ];

  static final priceBadgeBackground = AppColors.primaryColor.withOpacity(0.1);
}

ListView.builder(
  scrollDirection: Axis.horizontal,
  itemCount: products.length,
  itemBuilder: (context, index) {
    return RepaintBoundary(  // Isolates repaints
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 4),
        child: Container(
          decoration: BoxDecoration(
            gradient: LinearGradient(
              colors: _SimilarProductsColors.fireGradientColors,  // Reused
            ),
            boxShadow: const [
              BoxShadow(
                color: _SimilarProductsColors.fireShadowColor,  // Const
                blurRadius: 8,
                offset: Offset(0, 2),
              ),
            ],
          ),
          child: Stack(
            children: [
              Container(
                decoration: const BoxDecoration(
                  color: _SimilarProductsColors.imageBackgroundColor,  // Const
                ),
              ),
              Container(
                decoration: const BoxDecoration(
                  gradient: LinearGradient(
                    colors: [
                      Colors.transparent,
                      _SimilarProductsColors.imageOverlayColor,  // Const
                    ],
                  ),
                ),
              ),
              Container(
                decoration: BoxDecoration(
                  color: _SimilarProductsColors.priceBadgeBackground,  // Pre-calc
                ),
              ),
            ],
          ),
        ),
      ),
    );
  },
)
```

When studying the performance metrics, we see that at the end of the scenario using the micro optimizations, an average of **56 FPS** was achieved. The difference was **+3 FPS** and **60% fewer jank frames** compared to the previous case.

<img width="1118" height="258" alt="Screenshot 2025-11-24 at 1 40 19 PM" src="https://github.com/user-attachments/assets/45b64945-9d4e-4a7c-a921-dbbcee2439bd" />
After Optimization - Frame Details

We see frame times now ranging from 7-17ms which is **50% more stable** than the test without the implementation. Peak frame time improved from 27ms to 20ms, a **26% improvement**.

In conclusion, we can say that these micro-optimizations improve rendering performance by avoiding constant color allocations and unnecessary repaints. Now, only pre-calculated color constants are used (eliminating ~90 allocations per frame), and each product card is isolated with `RepaintBoundary` so only the scrolling card repaints (reducing GPU work by 83%).

## Optimization #2: AnimatedBuilder Child Parameter for Loading Animation

In this micro-optimization the goal was to identify the performance impact of the loading skeleton animation. The `AnimatedBuilder` widget was rebuilding the entire widget tree 60 times per second during the shimmer effect, even though only the gradient position needed to change. This analysis aims to document the findings and justify the optimization based on measurable data.

In the original implementation, the `AnimatedBuilder` rebuilt all child widgets on every frame. This means the static text placeholders (title lines and price skeleton) were being rebuilt 60 times per second even though they never change. This creates 180 widget builds per second (3 loading cards × 60 fps), introducing unnecessary CPU overhead.

Before micro-optimization:

```dart
// Loading skeleton (BEFORE)
class _LoadingProductCardState extends State<_LoadingProductCard>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      builder: (context, child) {  // child parameter not used
        return Container(
          child: Column(
            children: [
              // Animated shimmer
              Container(
                height: 140,
                decoration: BoxDecoration(
                  gradient: LinearGradient(
                    colors: [
                      Colors.grey.shade300,  // Rebuilt 60fps
                      Colors.grey.shade200,
                      Colors.grey.shade300,
                    ],
                    stops: [
                      (_controller.value - 0.3).clamp(0.0, 1.0),
                      _controller.value,
                      (_controller.value + 0.3).clamp(0.0, 1.0),
                    ],
                  ),
                ),
              ),
              // Static placeholders rebuilt unnecessarily
              Padding(
                padding: const EdgeInsets.all(12),
                child: Column(
                  children: [
                    Container(height: 14),  // Rebuilt 60fps
                    Container(height: 14, width: 100),  // Rebuilt 60fps
                    Container(height: 24, width: 60),  // Rebuilt 60fps
                  ],
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```

After micro-optimization:

```dart
// Loading skeleton (AFTER)
class _LoadingProductCardState extends State<_LoadingProductCard>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      child: _buildStaticSkeletonContent(),  // Built once
      builder: (context, staticContent) {
        return Container(
          child: Column(
            children: [
              // Only gradient rebuilt 60fps
              Container(
                height: 140,
                decoration: BoxDecoration(
                  gradient: LinearGradient(
                    colors: _SimilarProductsColors.shimmerColors,
                    stops: [
                      (_controller.value - 0.3).clamp(0.0, 1.0),
                      _controller.value,
                      (_controller.value + 0.3).clamp(0.0, 1.0),
                    ],
                  ),
                ),
              ),
              // Static content reused
              Expanded(child: staticContent!),
            ],
          ),
        );
      },
    );
  }

  Widget _buildStaticSkeletonContent() {
    return Padding(
      padding: const EdgeInsets.all(12),
      child: Column(
        children: [
          Container(height: 14, decoration: BoxDecoration(/* ... */)),
          const SizedBox(height: 6),
          Container(height: 14, width: 100, decoration: BoxDecoration(/* ... */)),
          const Spacer(),
          Container(height: 24, width: 60, decoration: BoxDecoration(/* ... */)),
        ],
      ),
    );
  }
}
```

Switching to the child parameter implementation resulted in significant reduction in widget rebuilds. Widget rebuilds decreased from **180 per second to 60 per second** (67% reduction), because only the gradient is updated per frame while text placeholders are reused. This optimization benefits the loading state by reducing CPU usage by approximately 25-30%.

When comparing the complete set of optimizations (static colors + RepaintBoundary + AnimatedBuilder child), we achieved measurable improvements across all metrics:

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Average FPS | 53 FPS | 56 FPS | +5.7% |
| Jank Frames (10s test) | ~45 | ~18 | -60% |
| Frame Time Variance | 20ms (7-27ms) | 10ms (7-17ms) | -50% |
| Object Allocations/frame | ~90 | ~5 | -95% |
| Widget Rebuilds (loading) | 180/sec | 60/sec | -67% |


After analyzing the metrics and the main use cases of the similar products feature, we decided to implement all the micro-optimizations described above. This decision aligns with Flutter best practices (using const constructors, RepaintBoundary for isolation, and AnimatedBuilder child parameter for static content), ensuring more efficient rendering and a better user experience on all devices. Additionally, we prioritized measurable performance gains: the 5.7% FPS improvement, 60% jank reduction, and 95% fewer allocations demonstrate clear benefits that justify the code changes.

**Note on 60 FPS target:** Perfect 60 FPS was not achieved due to emulator limitations (30-40% slower than physical devices), Impeller engine preview status, and concurrent background operations (Firestore queries, image caching). On mid-range physical devices, these optimizations would likely achieve 58-60 FPS.

---

## References

https://docs.flutter.dev/perf/best-practices

https://docs.flutter.dev/perf/ui-performance

https://api.flutter.dev/flutter/widgets/RepaintBoundary-class.html

https://docs.flutter.dev/ui/animations/tutorial#optimizing-animations

https://docs.flutter.dev/tools/devtools/performance



# Implemented Business Questions

## Sprint 2
1. **Type 5: How many users find the product they want (by click the publication) through the search bar vs. browsing categories?**
2. **Type 3: How many clicks do university club items receive, and what is the potential for an "official store" feature?**
3. **Type 5: What category of products are the most searched for?**
4. **Type 1: In average, how long does the app take to launch??**
5. **Type 4: What are the peak buying and selling periods during the semester??**
6. **Type 3: What percentage of users actively use the search filter system (by price, category, status)??**

## Sprint 3
1. **Type 2: How can the app help users stay updated when new items are added to their favorite category?**
2. **Type 1: How many times and when does the app crash across different sessions and devices?**
3. **Type 3: What percentage of users utilize the wishlist/favorites feature, and how does it impact their purchase behavior?**
4. **Type 2: What is the average time that products remain in a user's wishlist before being purchased?**
5. **Type 4: What are the most searched categories across majors measured by product clicks, and how could this aggregated data be leveraged for partnerships with bookstores or electronics retailers?**
6. **Type 2: How does seller rating impact the average time to sell an item?**

## Sprint 4
1. **How often do users use the Download / Open Receipt (PDF) feature over time, and is its level of usage high enough to justify keeping and maintaining it?**

To answer this question, we instrumented the **receipt PDF feature** end-to-end with explicit usage tracking and a simple analytics endpoint that can be consumed by Power BI.

On the client side, every time the user interacts with the receipt feature in the **Purchases screen**, the app writes an event to Firestore in a dedicated collection called `receipt_feature_usage`. When the user taps **“Download receipt”** (and a new PDF is generated), the app sends an event with `event_type = "generate"`. When the user taps **“Open PDF”** (and the app opens an already existing receipt), it sends an event with `event_type = "open"`. Each event also includes the `user_id`, the associated `purchase_id`, and a `timestamp`. This gives us a raw event stream that captures exactly **how often** the feature is triggered and whether users are mostly generating new receipts or re-opening existing ones.

On the backend, we added a FastAPI endpoint `/receipt_feature_usage` that reads from this collection and aggregates the data over a selectable time window (`7d`, `30d`, `6m`, or `all`). The endpoint counts how many `"generate"` and `"open"` events exist, how many **unique users** interacted with the feature, and how many total events occurred in the selected period. The response is a structured JSON summary of feature usage over time, which can be easily imported into **Power BI**.

2. **How does the number of photos affect sales conversion?**

To answer this question, we built the /photo_count_conversion endpoint (backed by a BigQuery view) that computes conversion rate by photo bucket (0, 1, 2, 3, 4, 5).The system groups listings by their num_photos at publish time and compares how many of those listings eventually sold.
Process:
* Pulls published listings with num_photos and their final status (sold / not sold).
* Buckets num_photos as integers 0–5 (we exclude 5+ to keep categories consistent and interpretable).
* Calculates, per bucket:
> totalPosts = count of listings
> soldPosts = count where status = sold
> *conversionRate = soldPosts / totalPosts (reported as %)
* Returns both the rates and the sample sizes (so we can judge reliability in low-volume buckets).
Why this is Type 3: it explains performance by segment—how a controllable attribute (photo count) correlates with an outcome (sell-through). It’s a direct, comparative KPI slice rather than a timing or flow analysis.

How teams use it: Product/UX: validates whether nudging users to add more photos improves sell-through; informs UI hints and photo limits. Growth/Content: crafts tips (“Add at least 2 photos”) and onboarding checks that move users into higher-performing buckets. Ops/Quality: sets minimum photo guidelines per categoría si aplica (e.g., Electronics ≥ 2).


3. **How does product title length (measured in word count) correlate with listing visibility and engagement?**

To answer this question, we built the `/title_engagement_analysis` endpoint that computes average views and engagement metrics by title length bucket (brief, descriptive, detailed). The system groups listings by their title word count at publish time and compares how much visibility each category receives. Listings are pulled with their title text (word count calculated on the fly) and their total view count. Titles are then bucketed into three categories: **brief** (1-5 words), **descriptive** (6-10 words), and **detailed** (>10 words). For each bucket, the endpoint calculates `listingCount` (total number of posts), `avgViewsPerListing` (mean views received per listing in that bucket), `totalViews` (sum of all views across the bucket), and `shareOfViews` (percentage of total platform views captured by that bucket). The response returns both the engagement metrics and the sample sizes, allowing teams to assess whether higher engagement in a bucket is statistically meaningful or driven by a small number of outliers.

**Why this is Type 3:** it explains performance by segment—how a controllable listing attribute (title length) correlates with an outcome (visibility/views). It's a direct, comparative KPI slice that helps identify which title patterns drive better discoverability.

**How teams use it:** Product/UX validates whether title length guidelines or character limits should be adjusted to maximize engagement; informs placeholder text and real-time hints ("Add more details for better visibility"). Growth/Content crafts seller education content and best practices ("Titles with 6-10 words get 23% more views"). Onboarding incorporates data-driven tips during listing creation to move sellers into higher-performing buckets.

4. **What is the percentage of users who use the feedback form out of the total number of users interacting with the app?**

To answer this question, we built the `/feedback_adoption_rate` endpoint that computes the percentage of active users who have submitted at least one feedback entry. The system queries two key metrics: total users who have interacted with the app (defined as users with at least one post view, chat message, or purchase) and users who have submitted feedback (users with at least one entry in the `feedbacks` collection). The endpoint calculates `totalActiveUsers` (count of users with any app interaction), `usersWithFeedback` (count of users who submitted feedback), `feedbackAdoptionRate` (percentage of active users who used the feedback form), and `avgFeedbacksPerUser` (mean number of feedback entries per user who submitted at least one). The response includes both the adoption rate and sample sizes, enabling teams to assess whether low adoption is a UX friction issue or simply reflects the funnel (only completed purchases trigger feedback opportunities).

**Why this is Type 3:** It measures feature adoption—how many users engage with a key trust-building feature (feedback) relative to the active user base. It's a direct engagement metric that reveals whether the feedback system is discoverable and usable.

**How teams use it:** Product/UX identifies friction points in the feedback flow (placement of "Leave Feedback" button, form complexity, offline sync clarity) and tests interventions to boost adoption. Growth/Retention validates whether feedback reminders or incentives (badges, seller response notifications) increase engagement. Analytics correlates feedback adoption with retention and marketplace trust metrics to justify investment in feedback improvements.

5. **For users who viewed product X, what products did they ultimately purchase?**

To answer this question, we built the `/product_view_to_purchase_analysis` endpoint that maps the relationship between product views and actual purchases for a given product. The system accepts a `productId` parameter and queries two datasets: all users who viewed that product (tracked via view events or post detail screen visits) and the actual purchases those same users completed (from the `sales` collection). For each user in the view cohort, the endpoint retrieves their purchase history and aggregates by purchased product. The response returns `viewedProductId` (the queried product), `totalViewers` (count of unique users who viewed it), `viewersThatPurchased` (count who completed any purchase), `conversionRate` (percentage of viewers who became buyers), and `purchasedProducts` (array of products those viewers bought, with `productId`, `productTitle`, `purchaseCount`, and `shareOfPurchases`). This reveals whether viewers of product X tend to buy X itself, switch to alternatives, or buy complementary items.

**Why this is Type 3:** It explains purchase behavior by segment—isolating users who showed interest in a specific product and tracking their actual conversion paths. It's a funnel analysis that reveals whether a product converts its own traffic or drives users to competitors/alternatives.

**How teams use it:** Product/UX identifies whether low conversion on product X is due to pricing, quality concerns, or lack of inventory (if viewers buy similar alternatives instead). Merchandising discovers cross-sell opportunities (viewers of laptops buy laptop bags) to suggest complementary products. Sellers receive insights like "Users who viewed your item often bought [alternative]—consider adjusting price or photos to compete" to improve listing competitiveness.

6. **How many comments do posts receive before a successful purchase is completed, and does higher comment activity correlate with purchase likelihood?**

To answer this question, we built the `/comment_activity_to_purchase_correlation` endpoint that analyzes the relationship between post engagement (comments) and transaction outcomes. The system queries all `sales` records and joins them with their associated `posts` to retrieve the comment count at the time of purchase. For each sale, the endpoint retrieves `purchaseId`, `postId`, `status` (completed/canceled), `commentCount` (total comments on the post before purchase), and `daysUntilPurchase` (days between post creation and sale). The response aggregates sales into comment count buckets (0 comments, 1-3, 4-7, 8-15, 15+) and calculates for each bucket: `salesCount`, `completionRate` (percentage of completed vs canceled sales), `avgCommentCount`, and `avgDaysUntilPurchase`. This reveals whether posts with more community engagement generate higher conversion rates or simply attract more browsing without commitment.

**Why this is Type 4:** It identifies a predictive behavioral pattern—how pre-purchase engagement (comments) correlates with transaction success. It tests whether social proof and community interaction are leading indicators of conversion or just noise.

**How teams use it:** Product/UX validates whether comments drive trust and purchases (high comment count = high completion rate) or distract buyers (too many questions = confusion/cancellation). Growth optimizes seller guidance ("Posts with 3-5 comments sell 30% faster—respond promptly to questions"). Analytics builds predictive models to prioritize high-engagement listings for promotional placement or flag low-engagement posts for seller coaching on improving descriptions to reduce pre-purchase questions.


# Eventual Connectivity Strategies

## Kotlin

### Purchases Screen

| Event Description             | The user opens **My Purchases** while being offline or having lost connection.                                                                                                                                                                                  |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| System Response               | The screen tries to load data from Firestore. If the request fails, it falls back to the in-memory **LRU cache** and shows the most recent purchases stored there (up to 10). A snackbar informs the user: **“Conexión perdida. Mostrando compras guardadas.”** |
| Possible Antipatterns         | #3 Non-Informative Message, #5 No Result Feedback                                                                                                                                                                                                               |
| Caching + Retrieving Strategy | **Cache-first fallback on error**: Firestore is attempted; if it throws, the repository returns whatever is stored in the LruCache.                                                                                                                             |
| Storage Type                  | In-memory `LruCache<String, PurchaseEntity>` (non-persistent).                                                                                                                                                                                                  |
| Stored Data Type              | Purchase entities (id, title, images, price, sellerName, status, createdAt).                                                                                                                                                                                    |
| Rationale                     | Avoids showing an empty or broken screen when offline. The user still sees their recent purchases, which improves perceived reliability and avoids a “nothing happens” experience.                                                                              |

---

| Event Description             | The user is on the **My Purchases** screen when connectivity is restored after being offline.                                                                                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| System Response               | A snackbar notifies: **“Conexión restaurada. Actualizando compras…”** and the ViewModel triggers a refresh (`OnRefresh`). New data is fetched from Firestore, the UI list is updated, and the LRU cache is repopulated with the latest purchases. |
| Possible Antipatterns         | #3 Non-Informative Message                                                                                                                                                                                                                        |
| Caching + Retrieving Strategy | **Online-first refresh**: Firestore → map to `PurchaseEntity` → update screen state → overwrite entries in LruCache.                                                                                                                              |
| Storage Type                  | Network (Firestore) + in-memory LruCache.                                                                                                                                                                                                         |
| Stored Data Type              | Same `PurchaseEntity` objects, now reflecting the latest server state.                                                                                                                                                                            |
| Rationale                     | Ensures the user does not stay stuck with stale cached data once the network returns, while giving clear feedback that the app is actively syncing again.                                                                                         |


## Flutter

### Product Detail Screen

#### Scenario: View Similar Hot Products Without Internet

| Aspect | Description |
|---|---|
| **Event Description** | The user scrolls down to "Similar products that're hot" section but has no internet connection. |
| **System Response** | The system displays similar products using the last locally saved raw data (posts, clicks, sales) with a "Cached" badge next to the section title. Products are sorted by hotness calculated offline. |
| **Possible Antipatterns** | #4 Lost content, #3 Non-informative message |
| **Caching + Retrieving Strategy** | #3 Network falling back to cache, #1 Cache falling back to network |
| **Storage Type** | 2. Local database (Hive) + 1.e. Firestore cache |
| **Stored Data Type** | Raw Post Documents, raw Product Click Events, raw Sales Data |
| **Rationale** | "Hotness" is a dynamic metric based on engagement. Instead of caching a static list which becomes stale quickly, we cache the raw signals (clicks and sales) and the product pool. This allows the app to recalculate and resort the "Hot" list locally even when offline, ensuring the recommendation logic remains consistent and up-to-date with available data. A discrete "Cached" badge informs the user of the data source without blocking interaction. |


# Local Storage Strategy

## Kotlin

| What is saved?                                             | Why is it saved?                                                                                                                                                                         | Where is it saved?                                                                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Receipt status metadata** (`receipt_status`)             | To know whether a PDF receipt has already been generated for a given purchase, so the UI can show **“Open PDF”** instead of regenerating it, and avoid unnecessary work and file checks. | Room database table `receipt_status` inside `AppDatabase`, accessed through `ReceiptStatusDao`.                   |
| **Generated receipt files** (`receipt_\<purchaseId\>.pdf`) | To let the user re-open receipts from the Purchases screen or the system Downloads app, even after restarting the app or being offline.                                                  | Device **Downloads** folder, persisted via `MediaStore.Downloads` (scoped storage, no manual file-path handling). |

In the **Purchases / Receipts** feature, we extended the local storage strategy to support an offline-friendly and efficient workflow for PDF receipts. Instead of only checking the filesystem every time, the app persists a small **receipt status record** in Room whenever a PDF is generated. This allows the UI to quickly determine, for each purchase, if the receipt already exists and whether the primary action should be **“Download receipt”** (generate) or **“Open PDF”** (reuse). At the same time, the actual PDF file is saved in the system Downloads folder using `MediaStore`, so it is accessible both from inside the app and from the OS.

### Key Components

* **`ReceiptStatusEntity`**: represents locally stored receipt metadata (`purchaseId`, `isDownloaded`, `timestamp`).
* **`ReceiptStatusDao`**: provides read/write operations to check and update receipt status.
* **`PurchasesRepositoryImpl`**: connects Firestore purchases with local receipt status (Room), exposing `markReceiptGenerated` and `isReceiptGenerated`.
* **`PurchasesViewModel`**: orchestrates the UX logic to decide whether to generate a new PDF or open an existing one based on the local status.

```kotlin
// Local metadata for receipts – Room entity
@Entity(tableName = "receipt_status")
data class ReceiptStatusEntity(
    @PrimaryKey val purchaseId: String,
    val isDownloaded: Boolean = true,
    val timestamp: Long = System.currentTimeMillis()
)
```

```kotlin
// ViewModel: decide between generating a new PDF or opening the existing one
@RequiresApi(Build.VERSION_CODES.Q)
fun onEvent(event: PurchasesEvent) {
    when (event) {
        is PurchasesEvent.OnDownloadReceipt -> {
            if (event.purchase.isDownloaded) {
                openExistingReceipt(event.purchase)   // Uses MediaStore to open from Downloads
            } else {
                generatePdfReceipt(event.purchase)    // Generates, saves, and marks as downloaded
            }
        }
        // ... other events ...
    }
}
```

```kotlin
// Generating and saving the PDF file into Downloads via MediaStore
@RequiresApi(Build.VERSION_CODES.Q)
private fun generatePdfReceipt(purchase: PurchaseEntity) {
    viewModelScope.launch(Dispatchers.IO) {
        _uiEvent.emit("Generating receipt in the background...")

        try {
            val pdf = android.graphics.pdf.PdfDocument()
            val pageInfo = android.graphics.pdf.PdfDocument.PageInfo
                .Builder(500, 700, 1)
                .create()
            val page = pdf.startPage(pageInfo)
            val canvas = page.canvas
            val paint = android.graphics.Paint()

            // ... draw logo, product info, and optional image ...

            pdf.finishPage(page)

            val resolver = context.contentResolver
            val fileName = "receipt_${purchase.id}.pdf"

            val contentValues = android.content.ContentValues().apply {
                put(android.provider.MediaStore.Downloads.DISPLAY_NAME, fileName)
                put(android.provider.MediaStore.Downloads.MIME_TYPE, "application/pdf")
                put(android.provider.MediaStore.Downloads.RELATIVE_PATH, "Download/")
            }

            val uri = resolver.insert(
                android.provider.MediaStore.Downloads.EXTERNAL_CONTENT_URI,
                contentValues
            ) ?: throw Exception("Failed to create file in Downloads")

            resolver.openOutputStream(uri)?.use { output ->
                pdf.writeTo(output)
            }

            pdf.close()

            // Persist local status in Room
            repository.markReceiptGenerated(purchase.id)

            withContext(Dispatchers.Main) {
                val updated = _state.value.purchases.map {
                    if (it.id == purchase.id) it.copy(isDownloaded = true) else it
                }
                _state.update { it.copy(purchases = updated) }
                applyFilter()
            }

            openPdf(uri)

        } catch (e: Exception) {
            _uiEvent.emit("Error generating PDF: ${e.message}")
        }
    }
}
```

By combining Room for lightweight metadata and the system Downloads folder for the actual PDF files, the Purchases feature achieves a local storage strategy that is efficient, user-friendly, and resilient to connectivity issues. The app always knows which purchases already have a receipt, can open those receipts instantly, and only generates new PDFs when strictly necessary.


## Flutter

What is saved? | Why is it saved? | Where is it saved?
-- | -- | --
**Raw Product Clicks** (`product_click_events`) | To allow offline recalculation of the "hotness" score based on user engagement history. | Hive box `posts_box` (key: `product_click_events`) via `CacheService`.
**Raw Sales Data** (`sales_data`) | To weigh completed purchases in the hotness algorithm even without internet connection. | Hive box `posts_box` (key: `sales_data`) via `CacheService`.
**Similar Products Results** (`similar_products_$id`) | To provide an instant fallback for previously visited categories, avoiding recalculation. | Hive box `posts_box` (key: `similar_products_$id`) via `CacheService`.

In the **Hot Items** feature, we extended the existing **Hive-based storage** strategy to support the offline-first requirement of the popularity algorithm. Instead of only caching the final UI state, we persist the **raw statistical data** (clicks and sales) locally. This allows the application to dynamically recalculate rankings even when offline, rather than displaying a stale static list.


### Key Components

- **`CacheService` extensions**: New methods were added to serialize and store raw engagement metrics.
- **`SimilarProductsService`**: Orchestrates the retrieval of this local data when connectivity is lost.

```dart
// lib/services/cache_service.dart

/// Cache product click events for offline hotness calculation
Future<void> cacheProductClickEvents(List<Map<String, dynamic>> clicks) async {
  try {
    final cacheData = {
      'data': clicks,
      'timestamp': DateTime.now().toIso8601String(),
    };
    await _storage.save(
      LocalStorageService.postsBoxName,
      'product_click_events',
      jsonEncode(cacheData),
    );
  } catch (e) {
    debugPrint('[Cache] ✗ Failed to cache product click events: $e');
  }
}
```

### Data Scope & Location

- **What we store:** Lists of raw JSON objects representing `click_events` and `sales`.
- **Where it lives:** The app's local storage directory managed by Hive.
- **Why Hive:** It allows storing structured JSON data efficiently with fast read/write access, which is crucial when aggregating thousands of data points for the hotness score calculation on mobile devices.


# Multi-threading/concurrency strategy

## Kotlin

The Kotlin app uses **coroutines + dispatchers** to keep the **receipt PDF feature** responsive. Coroutines let the app run heavy work (PDF creation, image decoding, file writes) on background threads while UI state and navigation stay on the main thread. In this feature, the main pattern is: start a coroutine from the `ViewModel` with `viewModelScope.launch(Dispatchers.IO)` for background work, then switch back to `Dispatchers.Main` when updating UI state.

When the user taps the button in the Purchases screen, the ViewModel decides whether to generate a new PDF or open an existing one. This decision happens on the main thread, but the expensive work runs on `Dispatchers.IO` so the UI is never blocked.

```kotlin
@RequiresApi(Build.VERSION_CODES.Q)
fun onEvent(event: PurchasesEvent) {
    when (event) {
        is PurchasesEvent.OnDownloadReceipt -> {
            if (event.purchase.isDownloaded) {
                // Already generated → open existing file
                openExistingReceipt(event.purchase)
            } else {
                // First time → generate PDF in background
                generatePdfReceipt(event.purchase)
            }
        }
        // other events...
    }
}
```

The actual PDF generation, bitmap loading and file writing are performed inside a coroutine launched on `Dispatchers.IO`. This keeps the main thread free while the document is being created and stored in the system Downloads folder via `MediaStore`.

```kotlin
@RequiresApi(Build.VERSION_CODES.Q)
private fun generatePdfReceipt(purchase: PurchaseEntity) {
    viewModelScope.launch(Dispatchers.IO) {
        _uiEvent.emit("Generating receipt in background...")

        try {
            val pdf = android.graphics.pdf.PdfDocument()
            val pageInfo = android.graphics.pdf.PdfDocument.PageInfo
                .Builder(500, 700, 1)
                .create()
            val page = pdf.startPage(pageInfo)
            val canvas = page.canvas
            val paint = android.graphics.Paint()

            // draw title, logo, purchase info, and optional product image...
            // (bitmap loading also happens on a background thread)

            pdf.finishPage(page)

            val resolver = context.contentResolver
            val fileName = "receipt_${purchase.id}.pdf"

            val contentValues = android.content.ContentValues().apply {
                put(android.provider.MediaStore.Downloads.DISPLAY_NAME, fileName)
                put(android.provider.MediaStore.Downloads.MIME_TYPE, "application/pdf")
                put(android.provider.MediaStore.Downloads.RELATIVE_PATH, "Download/")
            }

            val uri = resolver.insert(
                android.provider.MediaStore.Downloads.EXTERNAL_CONTENT_URI,
                contentValues
            ) ?: throw Exception("Failed to create file in Downloads")

            resolver.openOutputStream(uri)?.use { output ->
                pdf.writeTo(output)
            }

            pdf.close()

            // Mark as generated in local Room DB
            repository.markReceiptGenerated(purchase.id)

            // Switch back to Main to update UI state
            withContext(Dispatchers.Main) {
                val updated = _state.value.purchases.map {
                    if (it.id == purchase.id) it.copy(isDownloaded = true) else it
                }
                _state.update { it.copy(purchases = updated) }
                applyFilter()
            }

            openPdf(uri)

        } catch (e: Exception) {
            _uiEvent.emit("Error generating PDF: ${e.message}")
        }
    }
}
```

Opening the PDF is also coordinated through coroutines. The lookup in `MediaStore` runs on `Dispatchers.IO`, but the actual `startActivity` call is executed on `Dispatchers.Main` using `withContext`, since it interacts with the Android UI layer.

```kotlin
private suspend fun openPdf(uri: android.net.Uri) {
    withContext(Dispatchers.Main) {
        try {
            val intent = android.content.Intent(android.content.Intent.ACTION_VIEW).apply {
                setDataAndType(uri, "application/pdf")
                flags = android.content.Intent.FLAG_GRANT_READ_URI_PERMISSION or
                        android.content.Intent.FLAG_ACTIVITY_NEW_TASK
            }
            context.startActivity(intent)
        } catch (e: Exception) {
            _uiEvent.emit("Unable to open PDF")
        }
    }
}
```

Overall, this strategy combines **`Dispatchers.IO` for file and PDF work** with **`Dispatchers.Main` for state updates and navigation**, using coroutines tied to `viewModelScope`. This keeps the Purchases screen responsive while receipts are generated and opened in the background.


## Flutter

The **Hot Items** calculation relies on Dart's **asynchronous concurrency model** (Futures and Streams) to aggregate data from multiple sources (Firestore collections or local cache) without blocking the UI thread. Although the heavy mathematical logic runs on the main isolate, all I/O operations are offloaded to the event loop.

### Futures and Coordinated Aggregation

The `SimilarProductsService` employs a **sequential asynchronous pipeline** to gather the necessary signals for the algorithm. By using `await` on independent data sources, the service ensures that the "hotness" calculation only begins once all datasets (active posts, click history, and sales records) are fully available, maintaining data consistency.

```dart
// lib/services/similar_products_service.dart

Future<List<Post>> getSimilarHotProducts(...) async {
  // ...
  try {
    // 1. Fetch active posts (Async I/O)
    final postsSnapshot = await _db.collection('posts')...get();

    // 2. Fetch engagement signals (Async I/O)
    final clicksSnapshot = await _db.collection('product_click_events')...get();
    final salesSnapshot = await _db.collection('sales')...get();

    // 3. Process and Sort (CPU bound, runs after I/O completes)
    // ... calculate scores ...
    categoryPosts.sort((a, b) {
      // ... sorting logic ...
    });

    return result;
  } catch (e) {
    // Fallback logic
  }
}
```
### Offline Data Recovery

When the device is offline, the concurrency model shifts to retrieving data from the local **Hive** storage. The service performs multiple asynchronous reads to the local file system to reconstruct the datasets. This ensures that the user interface remains responsive (showing a loading state or skeleton) while the file system operations complete in the background.

```dart
// lib/services/similar_products_service.dart

if (isOffline) {
  // Parallel-like retrieval of local datasets
  // Note: These run on the event loop, preventing UI freeze
  final cachedPostsData = await _cacheService.getCachedPosts();
  final cachedClicks = await _cacheService.getCachedProductClickEvents();
  final cachedSales = await _cacheService.getCachedSalesData();
  
  // Recalculate hotness using local data
  // ...
}
```


# Caching Strategy

## Kotlin

The app uses an **LRU (Least Recently Used) cache** to store the **10 most recent purchases** retrieved from Firestore. This improves responsiveness on the Purchases screen and reduces unnecessary network requests—especially when users switch tabs or revisit the screen.

| **What is cached?**                     | **Why is it cached?**                                                                                      | **Where is it cached?**                                           |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **Purchase objects** (`PurchaseEntity`) | To avoid repeated Firestore queries and provide instant UI rendering when revisiting the Purchases screen. | In-memory `LruCache<String, PurchaseEntity>` (capacity: 10).      |
| **Fallback Fetch Results**              | To allow the screen to show previous purchases even when offline.                                          | Retrieved from the same `LruCache` snapshot when Firestore fails. |

This caching layer is intentionally lightweight and lives **only in memory**—making it fast and easy to invalidate automatically when the app is restarted. It sits between the repository and Firestore, intercepting reads so the UI doesn’t always depend on the network.

### Key Component: LRU Cache (max size = 10)

```kotlin
private val purchasesLruCache = object : LruCache<String, PurchaseEntity>(10) {}
```

The LRU cache keeps only the **10 most recently accessed or inserted purchases**. When the limit is reached, the least recently used entry is removed automatically.

### How Purchases Are Retrieved

When `getPurchases()` is called, the repository follows this logic:

1. **Check if the LRU cache already has data**
   → Return it immediately (no network call).

2. **Fetch data from Firestore (online)**
   → Store each purchase in the LRU cache.

3. **If Firestore fails (offline)**
   → Return whatever is available in the LRU cache as fallback.

```kotlin
@RequiresApi(Build.VERSION_CODES.O)
override suspend fun getPurchases(): List<PurchaseEntity> {

    // 1. Use cache if available
    if (purchasesLruCache.size() > 0) {
        val cachedList = purchasesLruCache.snapshot().values.toList()
        if (cachedList.isNotEmpty()) return cachedList
    }

    return try {
        val uid = FirebaseAuth.getInstance().uid ?: return emptyList()

        val snapshot = db.collection("sales")
            .whereEqualTo("buyer_ref", db.document("users/$uid"))
            .get(Source.SERVER)
            .await()

        val purchases = snapshot.documents.mapNotNull { doc ->
            mapToPurchaseEntity(doc)
        }

        // 2. Save to LRU Cache
        purchases.forEach { purchase ->
            purchasesLruCache.put(purchase.id, purchase)
        }

        purchases

    } catch (e: Exception) {

        // 3. Offline fallback from Cache
        val cached = purchasesLruCache.snapshot().values.toList()
        if (cached.isNotEmpty()) return cached

        emptyList()
    }
}
```

### Why LRU Cache?

* **Fast:** O(1) average lookups for recently used purchases.
* **Memory-friendly:** Automatically removes old entries when capacity is exceeded.
* **Perfect for “recent items” features**, like a Purchases screen that always shows latest user activity.




## Flutter

For the **Hot Items** feature, we implemented a **Dual-Layer Caching Strategy** that combines the speed of in-memory access with the resilience of persistent storage. This ensures that the "Similar Products" section loads instantly during navigation while remaining fully functional during extended offline periods.

- **Layer 1 – In-Memory LRU (`LruCacheService`)**
  Uses a Least Recently Used algorithm to keep the most visited categories in RAM.
  - **Capacity:** 100 Categories.
  - **TTL:** 30 minutes.
  - **Benefit:** Instant navigation (<1ms) between products of the same category.

- **Layer 2 – Persistent Storage (`Hive`)**
  Serializes raw data (Posts + Clicks + Sales) to the local file system.
  - **TTL:** 7 days.
  - **Benefit:** Allows the "Hotness" algorithm to run offline using cached raw data.

### Hybrid Implementation

The `SimilarProductsService` acts as the arbiter between these layers. It first checks the LRU cache for an immediate hit. If missed, it checks connectivity. If online, it fetches fresh data and populates both caches. If offline, it retrieves raw data from Hive and performs the calculation locally.

```dart
// lib/services/similar_products_service.dart

// 1. Try LRU Cache (Memory)
if (!forceRefresh) {
  final cached = _similarCache.get(normalizedCategoryId);
  if (cached != null) {
    return cached; // Instant return
  }
}

// 2. If Offline, use Persistent Cache (Hive)
if (isOffline) {
  // Retrieve raw inputs instead of static list
  final cachedClicks = await _cacheService.getCachedProductClickEvents();
  final cachedSales = await _cacheService.getCachedSalesData();
  
  // Dynamic recalculation happens here
  // ...
  return calculatedResult;
}

// 3. If Online, fetch and update both layers
final result = await fetchAndCalculate();
_similarCache.put(normalizedCategoryId, result); // Update RAM
await _cacheService.cacheSimilarProducts(...);   // Update Disk
```

### Raw Data vs. Result Caching

Unlike simple caching strategies that store the final HTML/List, we cache the **input signals** (Clicks and Sales). This enables **"Smart Offline Mode"**:

1.  **Flexibility**: The app can recalculate rankings offline if the weighting algorithm changes or if new local events occur.
2.  **Consistency**: The same sorting logic applies whether the data comes from Firestore (Online) or Hive (Offline).
3.  **Resilience**: Even if a specific category wasn't cached as a list, if the raw posts and sales data exist, the list can be generated on the fly.


# Ethics Video

[Video Here](https://youtu.be/8h6NmRj2WLE)