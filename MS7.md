# Value Proposition

Today, when a student wants to buy or sell something on campus—such as books, electronics, club merchandise, services, or tickets—they face a fragmented and unreliable process. WhatsApp groups, Instagram stories, and word of mouth are the most common solutions, but these channels are messy and insecure. Information quickly gets buried, there is no way to verify whether buyers or sellers are trustworthy, and scams or missed opportunities are common. General marketplace apps also fail to meet the needs of the university environment, since they are not designed for the specific context of student life and do not provide the trust, security, and convenience the community expects.

Our solution is a dedicated marketplace application created specifically for the university community. Access is restricted to members who verify their accounts with their institutional email, ensuring that only real students and staff can participate. Once inside, users benefit from a reputation system with ratings and reviews, which builds accountability and trust over time. Listings are organized into clear categories such as books, electronics, services, and events, while a search function helps users find what they need quickly, without the frustration of scrolling through endless, unstructured posts.

Smart features are central to the value of the platform. A personalized search and recommendation system reduces the time it takes for students to discover relevant items or services. In-app messaging allows safe communication between buyers and sellers without the need to share personal contact information. Most importantly, the system integrates an NFC-based confirmation of exchanges, allowing both parties to verify in person that a transaction was completed, while generating a secure digital record. This innovation makes in-person exchanges as safe as digital ones, reducing disputes and reinforcing accountability.

The integration of context aware systems further strengthens the experience. By recognizing the specific environment of the university, the platform adapts its features to the needs of students and staff. For example, it can highlight items or services depending on the academic calendar, promote club merchandise during events, or surface relevant offers based on location within campus. This context sensitivity makes interactions more timely, relevant, and useful, ensuring that the platform does not simply host transactions but actively supports the rhythms of university life.

By combining smart features with context aware systems, the application goes beyond being a simple marketplace. It becomes a digital ecosystem tailored to the university community, where trust is guaranteed, opportunities are easier to find, and every interaction is safer and more efficient. The result is a platform that transforms disorganized and risky informal exchanges into an organized, secure, and reliable experience that enhances collaboration and strengthens the bonds within the campus.

# UX/UI Design
## Color Palette
**Palette**
<img width="576" height="597" alt="image" src="https://github.com/user-attachments/assets/3d52a826-815b-4c2c-bd81-5a2e4203b422" />

* **Deep Navy — #0e172a**
* **Teal Blue — #0b7593**
* **University Gold — #eab308**
* **Off-White — #fafafa**

**Why these colors**

<img width="350" height="187" alt="image" src="https://github.com/user-attachments/assets/3c0436ae-0ee8-4d14-9a45-db22f8b5f53c" />

1. **Blue psychology for trust, calm, and “eco” signals**

   * Blues are consistently associated with **reliability, safety, and calm**, and its ideal for a student-to-student marketplace where lowering perceived risk matters.
   * The **deep navy** gives the interface a sense of credibility and security (great for navigation bars, headings, and system messages).
   * The **teal-blue** variant introduces warmth and approachability while still feeling professional. More importantly, because teal sits between blue and green, it subtly cues **environmental awareness** supporting a friendly, conscientious tone.

2. **University Gold chosen on purpose (and tuned)**

   * We wanted to reflect the university’s color without the intensity of a neon yellow. This **muted, warm gold (#eab308)** represents the school spirit while staying **less “shouty”** and more sophisticated.
   * It works best as an **accent** for highlights, and status badges—energetic enough to draw attention, but controlled enough to keep the UI calm.

3. **Color theory: harmonious contrast and clear hierarchy**

   * The palette uses a classic **warm–cool balance**: cool blues contrasted with warm gold. This near-complementary relationship creates **visual energy without clashing**.
   * **Value contrast** is intentional: very **dark navy** versus **light off-white** yields strong readability for core UI, while **gold** pops against navy for primary actions. **Teal** bridges the two blues, supporting secondary actions and info states.

## Fonts

The app uses two fonts: Hero and Garet, each selected with a specific role in mind.

* Hero was chosen because it aligns with the brand’s identity, conveys its intended values, and serves as the main font for titles and sections where greater hierarchy and emphasis are needed.

<img width="529" height="84" alt="image" src="https://github.com/user-attachments/assets/9e95afc4-a218-479a-984f-6ad83b4b915e" />
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/ea5d9cf9-fa19-4cda-814a-788afdcb54cf" />


* Garet is applied to regular texts, notifications, and dialogues. Its clean and readable sans-serif style makes it ideal as a default font within the design system, ensuring clarity and consistency across the platform.

<img width="529" height="84" alt="image" src="https://github.com/user-attachments/assets/9fdccfdb-741e-4f74-a04a-5ba013c50b6f" />
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d80bfb29-d573-43d9-a0e0-36dbfa69c517" />


## Icons and Images
### Logo

<img width="577" height="652" alt="image" src="https://github.com/user-attachments/assets/80bc9cc8-4df8-4312-b0f4-3c20d564380f" />

### Icons
For the icons (see below),  due to our decision to follow the Material Design system for our UI model, we decided to use a package of "coolicons"found in figma in this link: https://www.figma.com/design/d9ASh0YWzBUTS1jCYjWbDj/coolicons-%7C-Free-Iconset--Community-?node-id=17102-2265&p=f&t=PiL4IG7kC0B2kDaO-0
We took this decision beacuse these icons seem to be minimalist and the give a feeling of an oganized app. Some examples are:

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/5559e439-193d-49d1-812f-ec471aa21b37" />

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/7eead4f7-8d9a-445f-bdad-5dee1c18e35b" />

Given that we maintained icon consistency across the app, we will be able to define a brand and generate familiarity and confort with users.

### Images
For the protoype, we used real images that simulate real-life scenarios. In this case, we wanted to represent some thingd that we supposed that students will post in the marketplace. For example we can see a bunch of books, calculators, backpacks, sneakers, etc. In addition, we shoe two "profile" pictures, simulating the case where the user does not have their photo in the profile.

<img width="448" height="473" alt="image" src="https://github.com/user-attachments/assets/f3f31a41-a11e-4aad-adf9-b514fde29024" />


## Prototype
[Figma Here](https://www.figma.com/proto/vVXt0tDfNqo5vYXh8z4MPN/MOVILES?node-id=238-573&t=PDglfYs6ymBLLS1u-1)
## Navigational Patterns
In the following section we proceed to explain and show the navigational patterns of our app prototype. The prototype performs more navigational patterns than the displayed here, but we will cover only the most relevant.

**Login and Sign-Up Navigation**

On this screen, users can log into the app. If they don't have an account, they can navigate to the sign-up screen to complete the registration form.

<img width="577" height="622" alt="image" src="https://github.com/user-attachments/assets/b214de18-cac0-4030-b006-05da5fcdf10b" />

**Sign In -> Home page**

After logging or registering, users are directed to the home screen.

<img width="626" height="654" alt="image" src="https://github.com/user-attachments/assets/b024986b-ae78-4b55-a2bf-522b4ba158dc" />

**Home Screen -> Categories**

Users can navigate to Categories page from the home screen using the bottom navigation bar. 

<img width="569" height="625" alt="image" src="https://github.com/user-attachments/assets/9ef024aa-34b9-4789-b465-b4d64df6f126" />

**Categories -> Products**

When you click a category (e.g., Books), a new screen opens that displays only products from that category.

<img width="500" height="515" alt="image" src="https://github.com/user-attachments/assets/3cdf4852-ebeb-4583-86b9-d7936f5db242" />

**View of product details**

After you click in one item a new screen will show up with product details.

<img width="512" height="518" alt="image" src="https://github.com/user-attachments/assets/4aa02b40-25e0-4fc5-9272-20a3a0e18376" />

**From product detail to contact the seller**

If you’re interested in buying a product, click the Contact button to open a screen where you can message the seller.

<img width="529" height="544" alt="image" src="https://github.com/user-attachments/assets/271875a5-640b-4582-a2c0-0a06df22a42f" />

**Profile view and edit profile functionality**

Whether you’re a buyer or a seller, you’ll have a profile screen where you can view your saved items and edit your personal information.

<img width="498" height="627" alt="image" src="https://github.com/user-attachments/assets/0b7b988a-306b-4345-b526-e157c3c36118" />

**From profile screen to sales view**

If you’re a seller, tap Sales button to see your ongoing sales and historical metrics. You can also confirm a sale from there.

<img width="507" height="642" alt="image" src="https://github.com/user-attachments/assets/d204ae1e-49ce-4263-9778-b986c220581e" />

**From the sales screen, marked an item as shipped using NFC scanning**

<img width="556" height="572" alt="image" src="https://github.com/user-attachments/assets/9c258008-0505-4ab1-8939-d34e2a07e7e3" />

**From the bottom bar, open Create Post (middle button)**

When you choose to create a post, a screen opens where you can upload photos, enter the product name, add a brief description, and set the price. Then click the Post button and that’s it

<img width="631" height="685" alt="image" src="https://github.com/user-attachments/assets/0c50a4f5-b06c-4a2a-8c2a-9695e19b100c" />

# Progress Native Prototype

## Flutter
|Resource|Link|
|----|-----|
|Github repository| [Github repo](https://github.com/ISIS3510-MOVILES-TEAM23/Team-23-Flutter) |
|Prototype Video | [Video demonstration of Flutter App](https://uniandes-my.sharepoint.com/:v:/g/personal/ma_ramirez23_uniandes_edu_co/EVAdbWVJ4JpMpp0Ysm8VxTIBiyBuwXqF7KHPyDECR-265g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=fWjCZE) |
|Release | [Release Link](https://github.com/ISIS3510-MOVILES-TEAM23/Team-23-Flutter/releases/tag/v.1.0.0) |


## Kotlin Prototype

|Resource|Link|
|----|-----|
|Github repository| [Github repo](https://github.com/ISIS3510-MOVILES-TEAM23/Team-23-Kotlin)|
|Prototype Evidence| [Evidence](https://uniandes-my.sharepoint.com/:f:/g/personal/lf_ruizo1_uniandes_edu_co/Ei_PR6kGMyxKkuZ63R7rRygBH_lkP6vO8xKNE_oNHTcVwA?e=9FUcqm) |
|Release | [Release](https://github.com/ISIS3510-MOVILES-TEAM23/Team-23-Kotlin/releases/tag/v.1.0.0) | 