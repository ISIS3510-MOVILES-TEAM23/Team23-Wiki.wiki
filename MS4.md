# Problem and Solution Description

## **Problem**
Within universities, students frequently buy, sell, and trade items such as textbooks, electronics, tutoring, and club merchandise. However, these exchanges are scattered across WhatsApp groups, social media, and word-of-mouth, making them unreliable, hard to find, and lacking trust. This fragmentation limits opportunities and leaves the community without a dependable way to connect.

## **Solution**
Our solution is a dedicated university marketplace app that brings all student exchanges into one secure and organized platform. Every user registers with a verified university email, creating a trusted environment and reducing scams. A reputation system with ratings and reviews further builds accountability, while listings are centralized into clear categories like textbooks, services, and electronics, making it simple to browse or search. To ensure safe communication, the app includes private in-app messaging so students can arrange transactions without sharing personal contact details. Altogether, the marketplace empowers the university community to trade confidently, save time, and strengthen connections across campus.

# Persona (Analytics)
<img width="950px" alt="AnalyticsPersona" src="https://github.com/user-attachments/assets/965ba4ea-4609-449d-919b-642112a87f24" />

# Problems-Alternative-Solutions (PAS)
|#|Problems|Alternatives|Solutions|
|-|---|---|---|
|1|I need a fast and reliable way to find specific items (books, electronics, or tutoring services) within the university. As of now, I waste time searching across WhatsApp groups, Instagram stories, or asking friends, which is exhausting and inefficient.|I normally check multiple WhatsApp groups or look through Instagram stories, but these methods are scattered and I might miss good opportunities.|A centralized marketplace app for the university that lists all currently available products and services with details, prices, and seller information, so students can easily search and choose what they need without relying on scattered sources.|
|2|I am worried about trust when buying or selling with other students. Sometimes I don’t know if a seller is reliable, if the product is as described, or if it’s safe to meet up.|I usually rely on recommendations from friends, or only buy from people I already know, which limits my options and keeps me from discovering better deals.|A university marketplace app where every user is authenticated with their student account. The app includes verified profiles, ratings, and reviews, increasing trust and making transactions safer.|
|3| I'm looking for a reliable tutor for my "Diseño y Análisis de Algoritmos" class, but finding someone trustworthy and with good experience is based purely on word-of-mouth. | I ask around in class or post in a group chat, but I have no way to verify the quality or reliability of the tutors who respond. | A "Services" category where tutors can list their offerings, complete with a public rating and review system from other students they've helped. |
|4| I'm selling my old IPad and need to coordinate the exchange with the buyer, but I'm not comfortable giving my personal WhatsApp number to a stranger, and want to do the sell in Los Andes because is a safe space. | I reluctantly share my personal contact information, or I use clunky social media messengers that I don't check often, leading to miscommunication or a scary meeting. | A secure, private in-app messaging feature that lets me chat with buyers and sellers to arrange details without ever exposing my personal phone number. |
|5|I’m moving apartments near campus and need affordable furniture or to quickly get rid of mine, but there’s no easy way to reach other Uniandes students who might want to buy or donate. | I post in random Facebook groups or ask roommates if they know anyone, but it’s slow and usually I end up selling cheap to strangers or throwing things away. | A marketplace app with a dedicated “Housing & Furniture” category, optimized for quick local exchanges and even donation posts (“free pickup near campus”).|
|6|As part of my student club, I need to promote and sell merchandise (t-shirts, mugs, event tickets), but communication channels are scattered, and our posts easily get lost in the noise.|We use Instagram posts, WhatsApp chains, or even physical posters on campus, but none give us a reliable way to track interest or manage payments.|A marketplace app that allows official university clubs to open “verified seller pages” where they can list merch, services, or event tickets, with integrated payments and visibility to all students.|
7 | I want to buy official merchandise from my faculty (like hoodies, mugs, or shirts), but there’s no centralized place to find out what’s available or how to order. | I ask classmates, check random Instagram stories, or hope to catch announcements from the faculty, but most of the time I miss opportunities or end up not buying at all. | A marketplace app where faculties and student clubs can list and sell official merchandise in one trusted, easy-to-access place, with clear visibility and secure in-app payments.
8 | I need a spot in a popular class that’s already full, and I’m willing to pay another student to switch or drop, but there’s no safe or reliable way to connect with those students. | I message friends, ask around in group chats, or email the professor, but usually it doesn’t work, or it feels risky to make deals informally. | A marketplace app with a “Course Exchange” category, where verified students can safely post requests or offers for class spots, backed by secure communication and university-only access.
9|I need to sell my old English books because I no longer use them and could really use the money, but there’s no easy way to reach students who might need them. |I try posting in WhatsApp groups or asking friends, but responses are slow and I often end up lowering the price too much or not selling at all. | A marketplace app with a dedicated “Books & Study Materials” category, where I can quickly list my textbooks and connect directly with students who are actively looking for them.
10|I want to sell a concert ticket urgently since I can’t attend and the event is happening soon, but there’s no trusted channel to find interested buyers quickly. |I post on Instagram stories or ask around in group chats, but messages get lost, and I risk scams or wasting time negotiating with strangers. | A marketplace app that includes an “Events & Tickets” section, allowing students to safely resell tickets with verified university users and secure in-app communication for fast transactions.


# Context Canvas
<img width="1200" height="500" alt="canvas drawio - Page-1" src="https://github.com/user-attachments/assets/9357cc5e-fbe2-402b-b751-5b690deee594" />


# Business questions

## Type 1 Question

* **What is the average image upload time and success rate for users creating a new product listing?**
    > This is a **Type 1** question because it measures a core technical performance metric related to the app's stability and speed. The answer is internal data used by the development team to ensure a crucial feature (listing an item) is reliable and efficient.

***

## Type 2 Questions

* **Based on a user's search history, what relevant textbook or equipment listings can we recommend to them on the home screen?**
    > This is a **Type 2** question because its answer is used to provide personalized, helpful content directly to the user. The goal is to improve their in-app discovery experience.

* **Can we send a push notification to a user when a new item is listed that matches one of their previously saved searches (e.g., "Calculus 1 Textbook")?**
    > This is a **Type 2** question because it involves a direct, timely communication (a notification) to the user. It helps them accomplish their goal (finding a specific item) without needing to constantly check the app.

* **For a user viewing an item, what are three other active listings in the same sub-category that are priced lower?**
    > This is a **Type 2** question because it provides contextual information directly to the user during their browsing session to aid their decision-making and improve their shopping experience.

* **How many days has a user's listing been active without any messages, and should we suggest they lower the price or add more photos?**
    > This is a **Type 2** question because the answer triggers a direct suggestion to the user, helping them manage their listings more effectively and increase their chances of making a sale.

***

## Type 3 Questions

* **Would implementing a "saved items" or "wishlist" feature increase the likelihood of a user returning to purchase an item later?**
    > This is a Type 3 question as it directly assesses the potential impact of a new feature. Answering this would likely involve A/B testing or user surveys to decide whether to invest development resources into building this functionality.

* **Would a feature for university clubs to have an "official store" for their merchandise be useful, and how many clicks do club-related items currently receive?**
    > This is a Type 3 question because it explores the viability of a significant new feature. By analyzing current user behavior (clicks on club items) and posing the question, the team can gauge interest and decide whether to develop a dedicated storefront functionality.

* **What percentage of users actively use the search filter system (by price, category, seller reputation)?**
    > This is a Type 3 question because it measures the adoption and utility of an existing feature. If usage is low, the team might consider updating the feature to be more prominent or user-friendly, or even deprecating it if it's not providing value.

***

## Type 4 Question

* **Which specific textbook are most frequently listed and sold on the platform at the beginning of each semester?**
    > This is a **Type 4** question because its primary purpose is to generate aggregated, anonymized data that has commercial value to a third party, such as the official university bookstore. The main benefit is monetizing the platform's data.

***

## Type * Question

* **For users who frequently browse the "Tutoring Services" category, can we partner with the university's official Academic Success Center to promote their free resources, while also offering a "Verified Tutor" premium placement for top-rated student tutors for a small fee?**
    > This is a **Type*** question because it serves a dual purpose. It aims to improve the user experience by connecting students with helpful academic resources (**Type 2**), while simultaneously creating a new revenue stream through partnerships and premium listings (**Type 4**).

# VD Map