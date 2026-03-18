Modern Dark Theme: To give the application a modern, professional, and tech-focused feel (especially considering the IT company context), we'll apply a consistent dark theme across all screens, with vibrant, complementary accent colors like deep blues, teals, or greens for links, buttons, and notifications.

1. Login Screen

The first screen is minimal and focuses purely on authentication.

Overall: A clean page with a modern dark gradient or subtle background pattern. A large, stylized application logo (e.g., a stylized open book combined with a circuit board element) is centered.

Content:

A brief welcome message: "Welcome to [App Name] Library Portal."

A prominent, standard Google Sign-In button with the recognizable logo. Below it, a very brief note about single-sign-on: "Sign in securely with your work Google account."

(Optional) A footer with basic company links or a copyright notice.

2. Main/Home Page

This is the central hub after login, designed for easy content discovery.

Overall:

Navigation Bar (Header):

Desktop: App logo on the left, horizontal navigation links (Books, Board Games, PS Games), a prominent search bar with an icon, and a user profile picture/icon on the far right (leading to the User Panel). A notification bell icon.

Mobile: App logo centered, a hamburger menu icon on the left (for navigation links and user profile), and a search icon on the right. User profile icon might be visible or accessible via the hamburger menu.

Content Area: A fluid, multi-section dashboard with significant whitespace.

Category Previews (Horizontal Scrolling Sections): Similar to the Play Market layout. Each section has a heading (e.g., "Trending Technical Books") and a "View All" link. Below, a carousel of clickable cards with small previews.

"Featured Tech Books" Section: Cards showing book covers, short titles, and authors. (e.g., Clean Code, Python Crash Course, Domain-Driven Design).

"Popular Board Games" Section: Cards with game box art, title, and player count (e.g., "3-5 Players").

"Trending PS Games" Section: Cards with game cover art, title, and platform logo (e.g., PS4/PS5).

3. Category Pages & Detailed Item Views

Clicking "View All" on a main page section or using the navigation links takes the user here.

3.1 Books Category Page

Overall:

Filter Panel:

Desktop: A fixed left sidebar with interactive accordions for Genres (Fiction: Sci-Fi, Fantasy, Mystery; Non-Fiction: Biographies, History) and a crucial "Technical" section (Programming: Python, Java, C++; Topics: AI, Web Development, DevOps). Checkboxes and sliders.

Mobile: A "Filter & Sort" button at the top that opens a fullscreen modal or bottom sheet with identical filter options.

Search & Sort: A combined search and sort dropdown (Popularity, Newest, A-Z) at the top of the main area.

Content Grid: A grid of detailed book cards. Each card has a slightly larger cover, full title, author, brief summary snippet, genre tags, and a subtle availability status.

Detailed Book Card (Screen/Modal): Triggers when a card is clicked.

Large book cover on one side, title, author, and full description on the other. Genre tags, publication date.

Crucially: A clear primary "Reserve/Borrow" button.

Action: When clicked, it turns into a "Reserved" state (perhaps a different color, grayed out in the catalog, and showing a confirmation message). The item is instantly linked to the user's account and the status updates on the back-end.

3.2 Board Games Category Page

Overall:

Filter Panel: Similar structure to Books, but with custom filters:

Player Count: A slider or range selection (e.g., 2-4, 5+ players).

Playtime: A range slider (e.g., 15-30 mins, 1-2 hours, 3+ hours).

Content Grid: Cards displaying game box art, title, player count, and playtime.

Detailed Game Card:

Large game box art, title, player count, playtime, full description.

A visible "View Rules" button (opens a modal with rules text/images or links to an external rule PDF).

A prominent "Reserve" button. (This functions identically to the book reservation).

3.3 PS Games Category Page

Overall:

Identical structure to Books & Board Games for filtering and grid layout.

Content Grid: Cards with game cover art, title, and platform.

Detailed Game Card:

Game cover art, title, platform (PS4, PS5, etc.), genre, full description.

Important: There is no reservation or borrowing button. The only user action is to "View Details." The card is purely informational.

4. User Panel/Profile Page

This screen provides personalized information and manages the user's interactions with the library. Accessible via the profile picture in the navigation.

Overall: A clean, multi-section page.

Header: User's profile picture from Google, name, and email. A prominent "Log Out" button.

Content Area:

Activity History: A tabular list or a series of activity cards showing recent actions: "Reserved 'Effective Java' on Oct 27," "Returned 'Catan' on Oct 20 (Marked by Admin)," "Reserved 'Fluent Python' on Oct 15."

Active Rentals: A critical section. A list of cards, each representing a currently borrowed item.

Each card has the item's name (linked to detailed view), a small image, rental date, and crucially, a highlighted "DUE DATE" (e.g., "Due on: Nov 10, 2023"). A status bar indicating how much time is left.

Note: As per requirements, users cannot directly return items from this screen. This action is reserved for the admin.

5. Admin Panel

This is a powerful, separate interface for library administrators to manage all inventory and rental operations. Access is restricted and requires different navigation.

Overall: A functional, data-centric dashboard, visually distinct from the user-facing side.

Dashboard Overview: Key stats are visible, such as total items, active rentals, pending returns, and recently added items.

Items Management:

A searchable and filterable master table/grid containing ALL items (Books, Board Games, PS Games). Columns include: Item Name, Category, Platform/Player Count, Stock Status.

Action buttons for each row: "Edit" and "Delete."

Prominent buttons to "Add New Book" or "Add New Game."

Add/Edit Form: When clicked, a comprehensive form appears, allowing the admin to input details for new items or update existing ones. Fields include: Category (dropdown), Title, Author/Maker, Platform/Genre, Description (rich text editor), Player Count/Play Time (as applicable), and an image upload field for the cover/box art.

Rentals Management:

Active Rentals Table: The key functionality. A comprehensive table with columns: User Name, Item Name, Rental Date, Due Date, Status (Active, Overdue).

Search/Filter: Admin can search by user, item, or status.

Mark as Returned Interaction: A large, primary "Mark as Returned" button in the actions column for each row. Clicking this action:

Updates the rental status to 'Returned'.

Logs the return date.

Frees up the item in the general catalog.

Updates the user's "Active Rentals" list and "Activity History."

Guest Checkout Functionality:

A "Process Guest Checkout" button in the rentals section. This opens a dedicated modal or form.

Form: Admins manually input guest details: Name, Contact Info (Email or Phone). They then select the item from the catalog via a search/dropdown (Books, Board Games, or PS Games) and specify the Checkout Date.
