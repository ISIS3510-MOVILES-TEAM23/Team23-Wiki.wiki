# Problem and Solution Description

## **Problem**
Within universities, students frequently buy, sell, and trade items such as textbooks, electronics, tutoring, and club merchandise. However, these exchanges are scattered across WhatsApp groups, social media, and word-of-mouth, making them unreliable, hard to find, and lacking trust. This fragmentation limits opportunities and leaves the community without a dependable way to connect.

## **Solution**
Our solution is a dedicated university marketplace app that brings all student exchanges into one secure and organized platform. Every user registers with a verified university email, creating a trusted environment and reducing scams. A reputation system with ratings and reviews further builds accountability, while listings are centralized into clear categories like textbooks, services, and electronics, making it simple to browse or search. To ensure safe communication, the app includes private in-app messaging so students can arrange transactions without sharing personal contact details. Altogether, the marketplace empowers the university community to trade confidently, save time, and strengthen connections across campus.

# Persona (Analytics)
# Problems-Alternative-Solutions (PAS)
|#|Problems|Alternatives|Solutions|
|-|---|---|---|
|1|I need a fast and reliable way to find specific items (books, electronics, or tutoring services) within the university. As of now, I waste time searching across WhatsApp groups, Instagram stories, or asking friends, which is exhausting and inefficient.|I normally check multiple WhatsApp groups or look through Instagram stories, but these methods are scattered and I might miss good opportunities.|A centralized marketplace app for the university that lists all currently available products and services with details, prices, and seller information, so students can easily search and choose what they need without relying on scattered sources.|
|2|I am worried about trust when buying or selling with other students. Sometimes I don’t know if a seller is reliable, if the product is as described, or if it’s safe to meet up.|I usually rely on recommendations from friends, or only buy from people I already know, which limits my options and keeps me from discovering better deals.|A university marketplace app where every user is authenticated with their student account. The app includes verified profiles, ratings, and reviews, increasing trust and making transactions safer.|
# Context Canvas
<img width="1200" height="400" alt="canvas drawio - Page-1" src="https://github.com/user-attachments/assets/9357cc5e-fbe2-402b-b751-5b690deee594" />


# Business questions

## Type 1 Questions

* What is the average time from when a user opens the app until they perform their first interaction (e.g., search, click on a product)?

> This is a Type 1 question because it measures a core performance metric of the app's initial engagement. The answer provides insight into the app's loading speed and initial usability, which are technical telemetry points used by the development team to assess performance.

* At which steps of the registration process (email verification, profile completion, etc.) do most users drop off?

> This is a Type 1 question as it tracks the performance of a critical user funnel. It provides telemetry on the health of the onboarding process, allowing the team to identify technical or usability bottlenecks without directly asking the user for feedback.

* What is the success and failure rate for publishing a new item, and what are the most common causes of failure?

> This is a Type 1 question because it measures the performance and reliability of a key app feature. This data is internal telemetry that helps the development team understand technical issues or friction points in the listing process.

## Type 2 Questions

* On average, how long does it take for users to find a specific item using the search bar versus browsing through categories?

> This is a Type 2 question because it directly compares two methods of user interaction to determine which is more efficient. The answer can lead to direct improvements in the user experience, such as making the search bar more prominent or reorganizing categories.

* What percentage of negotiations initiated through the in-app chat result in a successful transaction (marked as complete or receiving a positive review)?

> This is a Type 2 question because it measures the effectiveness of the communication and transaction process from the user's perspective. A low success rate could indicate issues with the chat feature or problems in the negotiation flow that need to be improved for a better user experience.

* In which product categories do users spend the most time browsing before contacting a seller?

> This is a Type 2 question because it helps identify areas where users might be experiencing indecision or difficulty finding what they need. This insight can be used to improve the layout, filtering options, or information provided in those specific categories to enhance the user experience.

## Type 3 Questions

* What percentage of users actively use the search filter system (by price, category, seller reputation)?

> This is a Type 3 question because it measures the adoption and utility of an existing feature. If usage is low, the team might consider updating the feature to be more prominent or user-friendly, or even deprecating it if it's not providing value.

* Would a feature for university clubs to have an "official store" for their merchandise be useful, and how many clicks do club-related items currently receive?

> This is a Type 3 question because it explores the viability of a significant new feature. By analyzing current user behavior (clicks on club items) and posing the question, the team can gauge interest and decide whether to develop a dedicated storefront functionality.

## Type 4 Questions

* Can we identify trading patterns between different majors or faculties (e.g., do engineering students sell more calculators to first-year students)?

> This is a Type 4 question because it seeks to uncover insights from aggregated user data that are not immediately obvious. The answer could be used to create personalized marketing campaigns or promotions, thus deriving a new benefit from the existing data.

* What are the peak buying and selling activity periods during the semester (beginning, midterms, finals), and for which product categories?

> This is a Type 4 question because it analyzes user behavior data over time to find trends. This information can be used to launch targeted promotions, send timely notifications, or manage server load, creating strategic benefits from the data.

* What is the average lifecycle of a textbook on the platform (how long is it listed before being sold, and at what price compared to the original)?

> This is a Type 4 question because it involves analyzing historical data to understand market dynamics within the app. This insight could be used to provide pricing guidance to sellers or to create reports on the most valuable items, generating new benefits from the platform's data.

## Type 5 Questions

* What is the correlation between a seller's average response time in the chat and their final transaction success rate?

> This is a Type 1 question because it measures the performance of the communication system and its impact on a key metric (successful transactions). It is also a Type 2 question because the answer can directly improve the user experience. If fast responders sell more, the app could add a "Fast Responder" badge to profiles, helping buyers choose reliable sellers and encouraging sellers to reply quickly.

* In which categories do users post the most items immediately after the semester ends?

> This is a Type 2 question because the insight can be used to improve the user experience by sending targeted notifications like, "Ready to sell your chemistry textbook? List it now while demand is high!" It is also a Type 4 question because it identifies seasonal trends that can be leveraged for business benefit, such as running promotional campaigns (e.g., 0% commission on textbooks for the first week after finals) to capture the market.


# VD Map