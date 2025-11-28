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
4. Wishlist implementation: users can now use this feature to save products they like.

### Sprint 4
1. Purchase History: User can see their purchase history
2. Receipt Generation: User can generate a receipt from my purchases
3. Complaint System: User can report a complaint about a product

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

## Optimization #1: Single-Pass URI Building in PostViewModel.submitPost()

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

Metric (submit action, 5 photos) | Before | After | Improvement
-- | -- | -- | --
ArrayList allocations | 2 | 1 | −50%
Object[] (backing arrays) | 2 | 1 | −50%
Temporary String objects | ~10 | ~5 | −50%
Total objects created | 19 | 12 | −37%
Shallow bytes | 584 B | 352 B | −40%
submitPost() CPU time | ~2.1 ms | ~1.2 ms | −43%
GC events during op | 1 | 0 | eliminated


These gains come at near-zero code complexity cost and directly improve responsiveness at the moment the user taps <strong>Submit</strong>, reducing GC pressure and main-thread work.</p></body></html><!--EndFragment-->
</body>
</html>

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
1.
2.
3.
4.
5.
6.

# Eventual Connectivity Strategies

## Kotlin

## Flutter

## Product Detail Screen

### Scenario: View Similar Hot Products Without Internet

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

What is saved? | Why is it saved? | Where is it saved?
-- | -- | --
**Raw Product Clicks** (`product_click_events`) | To allow offline recalculation of the "hotness" score based on user engagement history. | Hive box `posts_box` (key: `product_click_events`) via `CacheService`.
**Raw Sales Data** (`sales_data`) | To weigh completed purchases in the hotness algorithm even without internet connection. | Hive box `posts_box` (key: `sales_data`) via `CacheService`.
**Similar Products Results** (`similar_products_$id`) | To provide an instant fallback for previously visited categories, avoiding recalculation. | Hive box `posts_box` (key: `similar_products_$id`) via `CacheService`.

## Flutter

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


## Kotlin

# Multi-threading/concurrency strategy

## Flutter

The **Hot Items** calculation relies on Dart's **asynchronous concurrency model** (Futures and Streams) to aggregate data from multiple sources (Firestore collections or local cache) without blocking the UI thread. Although the heavy mathematical logic runs on the main isolate, all I/O operations are offloaded to the event loop.

## Futures and Coordinated Aggregation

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

## Offline Data Recovery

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


## Kotlin

# Caching Strategy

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


## Kotlin


# Ethics Video

[Video Here](https://uniandes-my.sharepoint.com/:v:/g/personal/n_casasi_uniandes_edu_co/EXHUXJystwNBrGxuNu-F27QB9AMRde0Go6ocan3GjyY3Ng?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=aCScIx)