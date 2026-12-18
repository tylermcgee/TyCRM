# TyCRM — Business Requirements: User Stories

**Document Type:** Business Requirements  
**Product:** TyCRM — Grain Market Customer Relationship Management Platform  
**Audience:** Development Team  
**Last Updated:** December 17, 2026

---

## Overview

TyCRM is a web-based CRM platform for grain merchandisers and sales representatives at an agricultural commodity company. It manages customer and lead accounts (growers and buyers), tracks interactions, records price targets, manages to-dos, surfaces AI-generated recommendations, and provides site-level performance reporting. The application is multi-user, multi-site, and supports six languages.

---

## Roles and Personas

| Role | Description |
|---|---|
| **Rep** | Sales representative assigned to one or more sites. Sees only customers and leads associated with their assigned sites or directly assigned to them. |
| **Admin** | Full access to all customers, all sites, all users, and all administrative functions. |

---

## Epic 1: Authentication

### US-001 — Sign In
**As a** user,  
**I want to** sign in with my email address and password,  
**so that** I can access the platform securely.

**Acceptance Criteria:**
- Login screen is displayed on first load and after sign-out
- User enters email and password; pressing Enter or clicking Sign In submits the form
- While authentication is in progress, the Sign In button transforms into an animated progress bar filling green over approximately 4 seconds with "Signing in…" text overlay
- On success, the user is taken to the Dashboard
- On failure, an inline error message reads "Invalid email or password"; the form returns to its normal state
- Failed login clears the progress bar and re-enables the button

---

### US-002 — Sign Out
**As a** user,  
**I want to** sign out of the platform,  
**so that** my session is ended and my account is protected.

**Acceptance Criteria:**
- Sign Out option is accessible from the user profile area in the sidebar
- Signing out clears the session, resets the login form, and returns the user to the login screen

---

### US-003 — Change Own Password
**As a** user,  
**I want to** change my own password,  
**so that** I can maintain account security.

**Acceptance Criteria:**
- Change Password option is accessible from the sidebar profile area
- User must enter their current password, a new password, and confirm the new password
- Validation ensures new password and confirm password match
- On success, a confirmation message is displayed

---

### US-004 — Admin Password Reset
**As an** admin,  
**I want to** reset any user's password,  
**so that** I can help users who are locked out.

**Acceptance Criteria:**
- Admin can initiate a password reset for any user from the Admin page
- Admin enters and confirms the new password on behalf of the user
- Change is applied immediately in Supabase auth

---

## Epic 2: Navigation and Global Layout

### US-005 — Desktop Sidebar Navigation
**As a** user on desktop,  
**I want to** navigate between pages using a persistent sidebar,  
**so that** I can reach any section of the application quickly.

**Acceptance Criteria:**
- Sidebar links: Dashboard, Leads, Customers, Interactions, To-Dos, Recommendations, Price Targets, Site Overview, Data In / Out
- Admin-only links (Admin, Site Admin) are shown only to admin users
- Active page link is visually highlighted
- User name and role are displayed at the bottom of the sidebar
- Sign Out button is accessible from the sidebar

---

### US-006 — Mobile Bottom Navigation
**As a** user on mobile,  
**I want to** navigate using a bottom navigation bar,  
**so that** I can reach key pages with one thumb tap.

**Acceptance Criteria:**
- Bottom nav contains: Dashboard, Customers, Interactions, More
- Tapping More opens a slide-up sheet containing: To-Dos (first item), Recommendations, Price Targets, Site Overview, Data In / Out, Admin (admin only), Site Admin (admin only)
- Active page is visually indicated on the bottom nav and within the More sheet
- More button shows active state when any More-menu page is active

---

### US-007 — Global Search
**As a** user,  
**I want to** search for customers and leads from any page,  
**so that** I can quickly navigate to a record or log an interaction without leaving my current context.

**Acceptance Criteria:**
- A search bar is persistently available at the top of every page
- Typing filters customers and leads by name in real time
- If a customer has a Cinch ID, it is displayed after their name separated by " - " (e.g., "John Smith - C12345")
- Search results show the customer name, type badge, and two action buttons:
  - **Log Interaction** — opens the Log Interaction modal with the customer pre-selected
  - **Call** — opens a Microsoft Teams call URL in a new tab
- Pressing Enter when exactly one result is shown logs an interaction for that result
- Results are hidden when the input is cleared or focus is lost
- Placeholder text reads "Search customers to log an interaction…"

---

### US-008 — In-App Notifications
**As a** user,  
**I want to** receive notifications about to-dos assigned to me and other relevant events,  
**so that** I am alerted to items that need my attention.

**Acceptance Criteria:**
- A notification bell icon is visible in the top bar on both desktop and mobile
- An unread count badge is shown when unread notifications exist
- Clicking the bell opens a dropdown listing notifications with timestamps
- Notifications can be marked as read; unread count updates accordingly

---

### US-009 — Language Selection
**As a** user,  
**I want to** switch the platform language,  
**so that** I can use the platform in my preferred language.

**Acceptance Criteria:**
- Language switcher is accessible from the sidebar or top bar
- Supported languages: English, Spanish, French, German, Portuguese, Chinese
- All UI labels, buttons, placeholders, and navigation items update immediately on selection
- Language selection persists for the session

---

## Epic 3: Dashboard

### US-010 — Dashboard KPI Summary
**As a** user,  
**I want to** see key metrics at a glance when I log in,  
**so that** I can quickly assess my current activity levels.

**Acceptance Criteria:**
- Four KPI tiles are displayed: Total Customers, Interactions (last 7 days), Open To-Dos, Active Price Targets
- Customers tile shows a breakdown of growers vs. buyers
- To-Dos tile shows count of high-priority open tasks
- Each tile is clickable and navigates to the corresponding page
- Counts reflect only records visible to the current user based on their site access

---

### US-011 — Dashboard Recent Activity Panels
**As a** user,  
**I want to** see recent interactions, upcoming to-dos, new recommendations, and active price targets on the dashboard,  
**so that** I have a prioritised view of what to action next.

**Acceptance Criteria:**
- **Recent Interactions** panel: shows the 6 most recent interactions for visible customers, with customer name (clickable, opens profile), type icon, summary, rep name, and date
- **Upcoming To-Dos** panel: shows the 5 highest-priority open to-dos with title, linked customer (clickable), due date, and priority badge
- **Recommendations** panel: shows up to 4 new recommendations with customer name (clickable), customer type badge, and recommendation text
- **Active Price Targets** panel: shows up to 6 active price targets with customer name (clickable), commodity, and target price per bushel
- Each panel has a "View All" link that navigates to the full page
- Empty state messages are shown when no records exist

---

### US-012 — New Recommendations Banner
**As a** user,  
**I want to** see a prominent banner on the dashboard when new recommendations are available,  
**so that** I am prompted to review them promptly.

**Acceptance Criteria:**
- Banner appears at the top of the dashboard when at least one recommendation has status "new"
- Banner shows the count of new recommendations and a subtitle
- A "Go to Recommendations" button navigates to the Recommendations page
- Banner is not shown when there are zero new recommendations

---

## Epic 4: Customers

### US-013 — View Customer List
**As a** user,  
**I want to** view a list of all my customers,  
**so that** I can see my entire book of business at a glance.

**Acceptance Criteria:**
- Rep users see only customers assigned to them or associated with their assigned sites
- Admin users see all customers
- Mobile view: displays customer cards with name, type, company, phone, and action buttons
- Desktop view: displays a sortable table with columns for Name, Type, Company, Email, Phone, Last Activity, Assigned Rep, Product Lines, Sites, and Actions
- Customer type is displayed with a coloured badge (Grower = green, Buyer = blue)
- Each row/card has Edit, Delete, and Log Interaction action buttons

---

### US-014 — Search and Filter Customers
**As a** user,  
**I want to** search and filter the customer list,  
**so that** I can quickly find specific customers.

**Acceptance Criteria:**
- Text search filters by customer name in real time
- Filter by customer type (All, Grower, Buyer)
- Filter by assigned rep (desktop)
- Filter by product lines (desktop)
- Filter by site (desktop)
- Filter by last activity date range (desktop) — a date range picker shows "last interaction between" From and To dates
- All filters can be combined
- Result count is displayed

---

### US-015 — Add Customer
**As a** user,  
**I want to** add a new customer record,  
**so that** I can begin tracking interactions and data for that account.

**Acceptance Criteria:**
- "Add Customer" button opens a modal form
- Required field: Name
- Optional fields: Type (Grower/Buyer), Company, Email, Phone, Atlas ID, Cinch ID, MDM ID, Location, Street, City, State, County, Zip, Notes, Assigned Rep, Parent Account, Product Lines (multi-select), Sites (multi-select)
- Saving creates the record in the database and adds it to the in-memory list
- Form is cleared after successful save

---

### US-016 — Edit Customer
**As a** user,  
**I want to** edit an existing customer record,  
**so that** I can keep account information up to date.

**Acceptance Criteria:**
- Edit button on the customer list row/card or customer profile opens the same form pre-populated with existing values
- All fields from Add Customer are editable
- Saving updates the record in the database and in the in-memory list

---

### US-017 — Delete Customer
**As a** user,  
**I want to** delete a customer record,  
**so that** I can remove stale or duplicate accounts.

**Acceptance Criteria:**
- Delete button on the customer list or profile triggers a confirmation prompt
- Confirmed deletion removes the record from the database and from the in-memory list

---

### US-018 — Customer Profile
**As a** user,  
**I want to** view a detailed profile page for a customer,  
**so that** I can see all information and history for that account in one place.

**Acceptance Criteria:**
- Profile is accessible by clicking a customer's name from any list or search result
- Displays all account fields: name, type, company, email, phone, Atlas/Cinch/MDM IDs, address, notes, assigned rep, product lines, sites
- Phone number displayed as a clickable Teams call link
- Displays child accounts if the customer is a parent
- Displays parent account name if the customer has a parent
- **Interactions sidebar:** shows the 5 most recent interactions for the customer; "View All" link navigates to the full Interactions list filtered to that customer
- **Price Targets sidebar:** shows active price targets for the customer; Add Price Target button is accessible here
- **MyLDC Usage section:** chart of page visit activity by month (hidden for lead accounts)
- **Open Contracts section:** placeholder for contract data (hidden for lead accounts)
- **Transaction History section:** placeholder for transaction data (hidden for lead accounts)
- Back button returns to the previous list (Customers or Leads)

---

### US-019 — Export Customers to Excel
**As a** user,  
**I want to** export the customer list to a CSV file,  
**so that** I can analyse the data in Excel or share it.

**Acceptance Criteria:**
- "Export to Excel" button is available in the Customers page header
- Export includes the currently filtered customer list
- CSV columns: Name, Type, Company, Email, Phone, Assigned Rep, Product Lines, Sites, Notes
- File is downloaded as `customers.csv`

---

## Epic 5: Leads

### US-020 — View Leads List
**As a** user,  
**I want to** view a list of all leads in my pipeline,  
**so that** I can manage prospective accounts separately from confirmed customers.

**Acceptance Criteria:**
- Leads page is a separate section showing only records flagged as leads (`isLead = true`)
- Mobile view: cards with an amber "Lead" badge, customer name, type, company, phone, and Convert/Edit/Delete buttons
- Desktop view: table with columns for Name, Type, Company, Phone, and Actions; Assigned Rep, Product Lines, and Sites columns are hidden
- Search bar filters leads by name
- Empty state message when no leads are found

---

### US-021 — Add Lead
**As a** user,  
**I want to** add a new lead,  
**so that** I can track prospective accounts before converting them to customers.

**Acceptance Criteria:**
- "Add Lead" button opens a modal form with the same fields as Add Customer
- Record is saved with `isLead = true`
- Lead appears in the Leads list, not the Customers list

---

### US-022 — Edit Lead
**As a** user,  
**I want to** edit a lead record,  
**so that** I can update prospecting information.

**Acceptance Criteria:**
- Edit button opens a pre-populated form
- All fields are editable
- Record is updated in the database and in-memory list

---

### US-023 — Convert Lead to Customer
**As a** user,  
**I want to** convert a lead to a customer,  
**so that** I can promote an account once it has been won.

**Acceptance Criteria:**
- "Convert to Customer" button is available on each lead card/row
- Conversion sets `isLead = false` on the record
- The account disappears from the Leads list and appears in the Customers list
- No data is lost during conversion

---

### US-024 — Delete Lead
**As a** user,  
**I want to** delete a lead record,  
**so that** I can remove stale prospects.

**Acceptance Criteria:**
- Delete button triggers a confirmation prompt
- Confirmed deletion removes the record from the database and in-memory list

---

### US-025 — Lead Profile — Hidden Sections
**As a** user viewing a lead profile,  
**I want** MyLDC Usage, Open Contracts, and Transaction History to be hidden,  
**so that** sections irrelevant to leads do not create confusion.

**Acceptance Criteria:**
- These three sections are not rendered when `selectedCustomer.isLead === true`
- All other profile sections display normally

---

### US-026 — Export Leads to Excel
**As a** user,  
**I want to** export the leads list to a CSV file,  
**so that** I can share or analyse pipeline data.

**Acceptance Criteria:**
- "Export to Excel" button is available to the left of the "Add Lead" button
- CSV columns: Name, Type, Company, Email, Phone, Assigned Rep, Product Lines, Sites, Notes
- File is downloaded as `leads.csv`

---

## Epic 6: Interactions

### US-027 — View Interactions Log
**As a** user,  
**I want to** view a log of all interactions,  
**so that** I can review activity history across my customers.

**Acceptance Criteria:**
- Rep users see only interactions for customers in their visible customer set
- Interactions are listed with: date, customer name (clickable to profile), interaction type icon, summary, notes snippet, and logged-by user
- Sorted by date descending by default
- Search bar filters by customer name or summary
- Filter by interaction type (Call, Visit, Email, Meeting, Other)
- Filter by rep
- Filter by date range

---

### US-028 — Log Interaction
**As a** user,  
**I want to** log a new interaction with a customer,  
**so that** I can keep an accurate record of my communications.

**Acceptance Criteria:**
- Modal is opened via the "Log Interaction" button (global search, customer profile, customer list, Recommendations page)
- **Customer** (required): dropdown of visible customers; if the customer has a Cinch ID it displays as "Name - CinchID (Type)"
- **Type** (required): Call, Visit, Email, Meeting, Other
- **Date** (required): defaults to today
- **Summary** (optional): free text; if left blank, auto-generated as "[Type] logged on [Date]." (e.g., "Call logged on December 17, 2026.")
- **Price Target / Volume** section: Commodity (dropdown), Price Target ($/bu), Symbol/Year, Volume — optional; if a price target is entered a price target record is created automatically
- **Seasonal Data Capture** section: Spring (planting intent corn/soy %, planting start date, soil moisture, % sold), Summer (midseason activities, crop health, soil moisture, % sold), Fall (grain moisture, harvest start date, crop quality, estimated yield, % sold)
- **Notes** (full-width, above follow-up): free text
- **Follow-up reminder**: checkbox "Remind me to follow up on this in [N days]" — creates a to-do if checked
- Save validates required fields and shows an inline error if missing
- Saving writes the record to the database, prepends it to the in-memory list, and closes the modal

---

### US-029 — View Interaction Detail
**As a** user,  
**I want to** view the full detail of a logged interaction,  
**so that** I can review all captured information.

**Acceptance Criteria:**
- Clicking an interaction row opens a read-only detail modal
- Displays all fields: customer, type, date, summary, notes, rep, price target/volume data if captured, seasonal data if captured, follow-up info if set

---

### US-030 — Edit Interaction (Inline)
**As a** user,  
**I want to** edit a previously logged interaction,  
**so that** I can correct or supplement interaction records.

**Acceptance Criteria:**
- Edit button on an interaction row opens an inline edit form within the interaction record
- All fields are editable
- Notes field is full-width and positioned above the follow-up section
- Save updates the record in the database and in the in-memory list

---

### US-031 — Delete Interaction
**As a** user,  
**I want to** delete an interaction record,  
**so that** I can remove incorrectly logged entries.

**Acceptance Criteria:**
- Delete button triggers a confirmation prompt
- Confirmed deletion removes the record from the database and in-memory list

---

### US-032 — Export Interactions to Excel
**As a** user,  
**I want to** export the interaction log to a CSV file,  
**so that** I can report on activity.

**Acceptance Criteria:**
- "Export to Excel" button is in the Interactions page header
- Export respects active search/filter state
- File is downloaded as `interactions.csv`

---

### US-033 — Auto-Refresh Interactions
**As a** user,  
**I want to** enable auto-refresh on the Interactions page,  
**so that** new interactions logged by other team members appear without a manual page reload.

**Acceptance Criteria:**
- A toggle switch labelled "Auto Refresh" is displayed to the left of the Export button in the Interactions header
- When enabled, the interactions list reloads from the database every 60 seconds
- A countdown timer "(Ns)" is shown next to the label while active, decrementing from 60 each cycle
- Toggling off cancels the refresh timer immediately
- The toggle state does not persist across sessions

---

## Epic 7: To-Dos

### US-034 — View To-Do List
**As a** user,  
**I want to** view my to-do list,  
**so that** I can manage my follow-up tasks.

**Acceptance Criteria:**
- Displays all to-dos assigned to or created by the current user
- Each to-do shows: title, linked customer (clickable), due date, priority badge (High/Medium/Low), completion status, and assigned-to info if assigned to someone else
- Filter by: All, Mine, Assigned to Others
- Sorted by priority (High first) then due date

---

### US-035 — Add To-Do
**As a** user,  
**I want to** add a new to-do,  
**so that** I can track a follow-up task.

**Acceptance Criteria:**
- "Add To-Do" button opens a modal
- Fields: Title (required), Link to Customer (optional dropdown), Due Date, Priority (High/Medium/Low, default Medium), Notes, Assign To (shown when multiple users exist; selecting another user triggers a notification to them)
- Saving creates the record and adds it to the in-memory list

---

### US-036 — View To-Do Detail
**As a** user,  
**I want to** view the full detail of a to-do,  
**so that** I can review associated notes and customer context.

**Acceptance Criteria:**
- Clicking a to-do opens a detail modal showing all fields

---

### US-037 — Complete To-Do
**As a** user,  
**I want to** mark a to-do as complete,  
**so that** I can clear finished tasks from my list.

**Acceptance Criteria:**
- Checkbox or Complete button on each to-do marks it complete
- Completed to-dos can be shown/hidden via a filter toggle
- Completing updates the record in the database

---

### US-038 — Edit and Delete To-Do
**As a** user,  
**I want to** edit or delete a to-do,  
**so that** I can correct or remove tasks.

**Acceptance Criteria:**
- Edit opens the same form pre-populated
- Delete triggers confirmation and removes the record

---

## Epic 8: Recommendations

### US-039 — View Recommendations
**As a** user,  
**I want to** view AI-generated recommendations for my customers,  
**so that** I can prioritise which accounts to follow up on.

**Acceptance Criteria:**
- Recommendations page shows cards for visible customers' recommendations
- Each card displays: customer name (linked to profile), customer type badge, recommendation text
- Filter tabs: **New**, **Interaction Logged**, **Dismissed**
- "Interaction Logged" tab shows recommendations with status `actioned` or `reviewed`
- Empty state message adapts to the active filter tab

---

### US-040 — Log Interaction from Recommendation
**As a** user,  
**I want to** log an interaction directly from a recommendation card,  
**so that** I can action a recommendation without manually selecting the customer.

**Acceptance Criteria:**
- Each New recommendation card has a "Log Interaction" button
- Clicking it marks the recommendation as actioned and opens the Log Interaction modal with:
  - The customer pre-selected
  - Notes pre-filled with "Created as follow up based on AI Recommendation."
- The modal scrolls to the top on open

---

### US-041 — Dismiss Recommendation
**As a** user,  
**I want to** dismiss a recommendation,  
**so that** I can remove irrelevant suggestions from my view.

**Acceptance Criteria:**
- A "Dismiss" button is on each New recommendation card
- Clicking sets the recommendation status to `dismissed`
- The card moves to the Dismissed filter tab

---

## Epic 9: Price Targets

### US-042 — View Price Targets
**As a** user,  
**I want to** view all price targets for my customers,  
**so that** I can monitor where customers are relative to market prices.

**Acceptance Criteria:**
- Table shows: Customer, Commodity, Target Price ($/bu), Symbol/Year, Volume, Status, Notes
- Filter by commodity
- Filter by status: All, Active (includes Active, Soft, Firm), Soft, Firm, Hit, Missed, Cancelled
- When status filter is "Active", records with status `active`, `soft`, or `firm` are all returned
- In the status dropdown, "Soft" and "Firm" options are indented with a "- " prefix to indicate they are subtypes of Active

---

### US-043 — Add Price Target
**As a** user,  
**I want to** add a price target for a customer,  
**so that** I can track their pricing goals.

**Acceptance Criteria:**
- "Add Price Target" button (on the Price Targets page and customer profile) opens a modal
- Fields: Customer (required), Commodity, Target Price ($/bu), Symbol/Year, Volume, Notes
- Status defaults to Active
- Saving creates the record and adds it to the in-memory list

---

### US-044 — Edit Price Target
**As a** user,  
**I want to** edit a price target,  
**so that** I can update it as market conditions change.

**Acceptance Criteria:**
- Edit button opens the same form pre-populated
- All fields including Status are editable
- Saving updates the record

---

### US-045 — Delete Price Target
**As a** user,  
**I want to** delete a price target,  
**so that** I can remove obsolete records.

**Acceptance Criteria:**
- Delete triggers confirmation and removes the record

---

### US-046 — Export Price Targets to Excel
**As a** user,  
**I want to** export price targets to a CSV file,  
**so that** I can share or analyse target data.

**Acceptance Criteria:**
- Export button in the Price Targets header exports the filtered list
- File is downloaded as `price-targets.csv`

---

## Epic 10: Site Overview

### US-047 — View Site Overview
**As a** user,  
**I want to** view an aggregate summary of activity for a selected site,  
**so that** I can understand site-level performance at a glance.

**Acceptance Criteria:**
- Site selector dropdown at the top of the page
- If the user is assigned to only one site, it is pre-selected
- Admin users can select any site

---

### US-048 — Site Overview KPI Pills
**As a** user,  
**I want to** see at-a-glance stats for the selected site,  
**so that** I can quickly gauge activity levels.

**Acceptance Criteria:**
- Stat pills displayed: Customers, Interactions (last 7 days), Active Price Targets, Open To-Dos, Recommendations

---

### US-049 — Louie AI 7-Day Site Summary
**As a** user,  
**I want to** see an auto-generated plain-language summary of the last 7 days of activity for the selected site,  
**so that** I can quickly brief myself or a manager.

**Acceptance Criteria:**
- Summary is generated from live data: interaction count, customer count, top rep by interaction count, active price target count and average price, open to-do count and high-priority count, recommendation count
- Displays as a readable paragraph under the "Louie's 7-Day Site Summary" heading

---

### US-050 — Generate Daily Wire
**As a** user,  
**I want to** generate a Daily Grain Market Wire,  
**so that** I can share market commentary and site activity with my team.

**Acceptance Criteria:**
- "Generate Daily Wire" button opens a modal containing a formatted market wire report
- Report includes: overnight futures prices, market commentary by commodity, site activity summary (last 7 days), indicative basis, and talking points
- A "Copy to Clipboard" button copies the full report text
- Report is currently a placeholder; AI generation is planned

---

### US-051 — Generate Weekly Report
**As a** user,  
**I want to** generate a Weekly Activity Report,  
**so that** I can review and share a structured summary of the week's work.

**Acceptance Criteria:**
- "Generate Weekly Report" button opens a modal with a formatted weekly report
- Includes site activity summary, top interactions, price target movements, and rep leaderboard
- A "Copy to Clipboard" button copies the report text
- Report is currently a placeholder; AI generation is planned

---

### US-052 — Active Price Targets Chart
**As a** user,  
**I want to** see a chart of active price targets for the selected site,  
**so that** I can visualise where customers' targets are clustered relative to market prices.

**Acceptance Criteria:**
- Scatter chart shows price targets by Symbol/Year (x-axis) and target price (y-axis)
- Each dot is coloured by commodity
- Hovering over a dot shows a tooltip: "Customer Name — Commodity $X.XX/bu (Symbol)"
- Legend shows all commodities with their colours
- All user-entered values (commodity names, customer names, symbol/year) are HTML-escaped before rendering

---

### US-053 — Weekly Interaction Volume Chart
**As a** user,  
**I want to** see a bar chart of interaction volume by week for the selected site,  
**so that** I can identify trends in customer engagement.

**Acceptance Criteria:**
- Bar chart shows the last 13 weeks of interaction count for the site
- Current year and prior year bars are shown side by side for each week
- X-axis shows week start dates; y-axis shows interaction count
- Legend distinguishes current year vs. prior year

---

### US-054 — Rep Leaderboard
**As a** user,  
**I want to** see a leaderboard of reps by interaction count for the site,  
**so that** I can understand team activity distribution.

**Acceptance Criteria:**
- Lists all reps assigned to the selected site
- Shows interaction count for the last 7 days per rep
- Sorted by count descending

---

### US-055 — Ask Louie AI Assistant
**As a** user,  
**I want to** ask Louie questions about my customers and market conditions,  
**so that** I can get AI-assisted insights quickly.

**Acceptance Criteria:**
- An "Ask Louie" panel is accessible from the Site Overview page (desktop and mobile)
- On mobile, an "Ask Louie" icon button appears in the top search header
- The panel opens as a slide-in side panel on desktop
- Louie's opening message is pre-displayed; chat interface accepts user input
- Feature is marked as coming soon; full AI generation is planned

---

## Epic 11: Admin

### US-056 — View Users
**As an** admin,  
**I want to** view all platform users,  
**so that** I can manage the team's access.

**Acceptance Criteria:**
- Admin page shows a table of all users with: Name, Email, Role, Assigned Sites, Assigned Product Lines, Assigned Customer count
- Accessible to admin users only

---

### US-057 — Add User
**As an** admin,  
**I want to** add a new user to the platform,  
**so that** I can onboard new team members.

**Acceptance Criteria:**
- "Add User" button opens a modal
- Fields: Name (required), Email (required), Role (Rep/Admin), Password (required)
- For Rep role: Product Lines (multi-select), Sites (multi-select)
- Saving creates the user in Supabase auth and in the profiles table

---

### US-058 — Edit User
**As an** admin,  
**I want to** edit a user's profile,  
**so that** I can update their name, role, or site/product line assignments.

**Acceptance Criteria:**
- Edit button opens the user form pre-populated
- All fields except password are editable (password is changed separately via reset)
- Saving updates the profile record

---

### US-059 — Delete User
**As an** admin,  
**I want to** delete a user,  
**so that** I can remove departed team members.

**Acceptance Criteria:**
- Delete button triggers confirmation
- Deletion removes the user from Supabase auth and profiles

---

### US-060 — Admin Dashboard Stats
**As an** admin,  
**I want to** see platform-wide statistics,  
**so that** I can monitor overall usage.

**Acceptance Criteria:**
- Stats row on Admin page shows: Total Users, Total Customers, Total Interactions, Active Price Targets

---

## Epic 12: Site Administration

### US-061 — Manage Sites
**As an** admin,  
**I want to** add, edit, and delete sites,  
**so that** I can keep the site list accurate.

**Acceptance Criteria:**
- Site Admin page (admin only) lists all sites
- Inline edit: clicking the edit icon on a site replaces the label with an input; saving updates the site name in the database
- Add site: input field + Save button adds a new site
- Delete site: confirmation prompt then removes the site

---

### US-062 — Manage Product Lines
**As an** admin,  
**I want to** add, edit, and delete product lines,  
**so that** I can keep the commodity/product list accurate.

**Acceptance Criteria:**
- Product Lines section on the Site Admin page lists all product lines
- Inline edit, add, and delete — same behaviour as Sites (US-061)

---

## Epic 13: Data In / Out

### US-063 — Import Customers via CSV
**As an** admin,  
**I want to** import customers in bulk from a CSV file,  
**so that** I can populate the platform without manual data entry.

**Acceptance Criteria:**
- "Download CSV Template" button downloads a blank template with correct column headers
- "Upload Filled-In CSV" button opens a file picker; on file selection, a preview modal shows the parsed rows
- Preview modal allows the user to confirm before importing
- On confirmation, records are upserted into the database

---

### US-064 — Import Interactions via CSV
**As an** admin,  
**I want to** import interactions in bulk from a CSV file,  
**so that** I can migrate historical interaction records.

**Acceptance Criteria:**
- Same flow as US-063: download template, upload CSV, preview, confirm
- Records are inserted into the interactions table

---

### US-065 — Download Data Backups
**As an** admin,  
**I want to** download a full backup of customer and interaction data,  
**so that** I have an offline copy for safekeeping.

**Acceptance Criteria:**
- "Download Customer Data Backup" downloads all visible customer records as CSV
- "Download Interaction Data Backup" downloads all visible interaction records as CSV

---

### US-066 — Nuke Customer Data
**As an** admin,  
**I want to** permanently erase all customer records,  
**so that** I can reset the platform for a clean start.

**Acceptance Criteria:**
- Password confirmation is required before deletion proceeds
- On confirmation, all customer records are permanently deleted from the database
- An error message is shown if the password is incorrect

---

### US-067 — Nuke Interaction Data
**As an** admin,  
**I want to** permanently erase all interaction records,  
**so that** I can clear historic data when needed.

**Acceptance Criteria:**
- Same flow as US-066: password confirmation required
- All interaction records are permanently deleted on confirmation

---

## Epic 14: Access Control and Data Visibility

### US-068 — Rep Data Scoping
**As a** rep user,  
**I want** the platform to automatically scope all data to my assigned sites and customers,  
**so that** I only see records relevant to my territory.

**Acceptance Criteria:**
- `visibleCustomers` is the union of:
  - Customers directly assigned to the current user (`assignedTo === currentUser.id`)
  - Customers whose sites array overlaps with the current user's assigned sites
- All pages that show customer-related data (interactions, to-dos, recommendations, price targets) derive their scope from `visibleCustomers`
- Admin users bypass scoping and see all records

---

### US-069 — Admin Full Access
**As an** admin,  
**I want to** see all customers, users, and site data regardless of site assignment,  
**so that** I can manage the entire platform.

**Acceptance Criteria:**
- Admin role bypasses all site/assignment filters
- Admin-only navigation items (Admin, Site Admin) are only visible to admin users
- Danger Zone actions (nuke data) require password confirmation even for admins

---

## Appendix A: Data Model Summary

| Entity | Key Fields |
|---|---|
| **Customer / Lead** | id, name, type (grower/buyer), company, email, phone, atlasId, cinchId, mdmId, address fields, notes, assignedTo (user id), parentId, productLines[], sites[], isLead |
| **Interaction** | id, customerId, type, summary, notes, date, user (rep name), commodity, priceTarget, symbolYear, volume, season, seasonal data fields, followUpCheck, followUpDays |
| **To-Do** | id, customerId, title, notes, dueDate, priority, completed, assignedTo, createdBy |
| **Price Target** | id, customerId, commodity, targetPrice, symbolYear, volume, unit, status, notes |
| **Recommendation** | id, customerId, text, status (new/reviewed/actioned/dismissed) |
| **User Profile** | id, name, email, role (rep/admin), productLines[], sites[] |
| **Site** | name (string) |
| **Product Line** | name (string) |

---

## Appendix B: Interaction Types

| Value | Display |
|---|---|
| call | 📞 Call |
| visit | 🤝 Visit |
| email | 📧 Email |
| meeting | 📅 Meeting |
| other | 📋 Other |

---

## Appendix C: Price Target Statuses

| Value | Notes |
|---|---|
| active | Standard active target |
| soft | Soft interest; shown under Active filter |
| firm | Firm commitment; shown under Active filter |
| hit | Target was reached |
| missed | Target was not reached |
| cancelled | Target was withdrawn |

---

*End of Document*
