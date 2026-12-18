# FER202_PE_FA26_LAPTOP

**Subject:** FER202 — Front-End Web Development with React  
**Duration:** 85 minutes

---

## INSTRUCTIONS

Please read the instructions carefully before doing the questions.

- You are **Not allowed** to use any device to share data with others.
- You must use **Visual Studio Code** as your IDE.
- Your work will receive **0 points** if your code contains anything unrelated to the test.
- Your work will receive **0 points** if your code does not store the API URL in the `.env` file.
- You are required to use either **Bootstrap** or **React-Bootstrap** for UI styling. Applications that do not use one of these libraries will be considered invalid (**0 points**).

---

## Project Setup

Create a new React application using either:
- `npx create-react-app` or
- `npm create vite@latest`

Name your project using your roll number (e.g., `se123456`).

The laptop data resource follows this schema (field name -> type):

| Field | Type |
|---|---|
| `id` | Object ID |
| `laptopName` | String |
| `brand` | String |
| `category` | String |
| `imageUrl` | String |
| `priceUSD` | Number |
| `isBestSeller` | Boolean |

---

## Task 1. Create the Data Resource (0.5 points)

1. Create a resource on [mockapi.io](https://mockapi.io/) whose name is your roll number (for example, `se123456`). The schema of the resource must match the laptop data above.
2. Copy all records in `laptops.json` into the resource.
3. Configure the API endpoint URL in the `.env` file.

---

## Task 2. Create the Laptop Collection Page (4 points)

1. Build a **Navbar** containing links to the following routes:
   - **Laptop Collection** (`/rollnumber/laptop-collection`)
   - **Laptop Management** (`/rollnumber/laptop-management`)
   *(Install `react-router-dom` if needed.)*
2. Implement the **Laptop Collection** page at `/rollnumber/laptop-collection` (for example, `/se123456/laptop-collection`), which must satisfy the following:
   - Fetch all laptops from the API and display them.
   - Sort the laptop list in **ascending alphabetical order (A -> Z)** by the `laptopName` property.
   - Present the laptops in a **card grid**. Each card must display `imageUrl`, `laptopName`, `brand`, `category`, `priceUSD`, and `isBestSeller`.
   - Format `priceUSD` in USD currency format (for example, `1299` -> `$1,299`).
   - When `isBestSeller` is `true`, display the label **"Best Seller"**.

### Optional Practice (Bonus)
- Add a **Search input** at the top of the page to filter laptops whose `laptopName` contains the keyword.
- Add a **Category filter dropdown** (`All`, `Gaming`, `Office`, `Ultrabook`, `Graphic`, `Student`) to filter laptops by `category`.

---

## Task 3. Implement Laptop Management (5.5 points)

1. Implement the **Laptop Management** page at `/rollnumber/laptop-management` (for example, `/se123456/laptop-management`) with the following requirements:
   - Show every laptop record in a **data table**.
   - Sort the records in **descending order** by their `id`.
   - Each row must display `id`, `laptopName`, `brand`, `category`, and `imageUrl`. Render `imageUrl` as a **70 x 70 pixel** thumbnail.
   - Provide an **Edit** link/icon and a **Delete** link/icon in each row.

2. **Delete action:**
   - When the user clicks **Delete**, display a confirmation prompt before the laptop is removed.
   - After a successful delete request, notify the user and reload the list without refreshing the whole page.

3. **Add Laptop action:**
   - On the **Laptop Management** page, provide an **Add Laptop** button/link that navigates to `/rollnumber/add-laptop` (for example, `/se123456/add-laptop`).
   - The form must satisfy the following requirements:
     - Validate every input of the form.
     - All fields (except the `isBestSeller` switch) are mandatory.
     - `laptopName` must contain at least **3 characters**.
     - `brand` must consist of at least **2 words**.
     - `imageUrl` must be a **valid URL**.
     - `priceUSD` must be a **positive integer between 100 and 5000** (inclusive).
     - `category` must use a select box offering exactly 5 options: `Gaming`, `Office`, `Ultrabook`, `Graphic`, and `Student`. Its default value must be empty so the user has to pick one.
     - `isBestSeller` must be rendered as a **switch control** with a default value of `false`.
   - After a successful add request, display the new laptop in the **Laptop Management** table.

4. **Update Laptop action:**
   - When the user clicks **Edit**, navigate to `/rollnumber/edit-laptop/:id` (for example, `/se123456/edit-laptop/1`).
   - Pre-fill the edit form with the selected laptop's current data.
   - Apply the same validation rules as the Add Laptop form.
   - After a successful update request, display the updated data in the **Laptop Management** table.

*-The end of test-*
