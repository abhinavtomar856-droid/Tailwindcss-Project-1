# Facebook Login Page

A clone of the Facebook login page built with **HTML** and **Tailwind CSS**. It recreates the original two-column layout: the logo and tagline on the left, and the login card on the right.

## Features

- Two-column layout, centered on the page
- Facebook logo with the tagline "Facebook helps you connect and share with the people in your life."
- White login card with rounded corners containing:
  - Email or phone number input
  - Password input
  - **Log in** button with a hover effect
  - **Forgotten password?** link with underline on hover
  - **Create New Account** button
- Blue focus outline on the input fields
- "Create a page for celebrity, brand or business" text placed below the card
- Custom favicon and page title

> This is a front-end design only. The login form is not connected to any backend, so nothing is submitted or saved.

## Tech Stack

- HTML5
- [Tailwind CSS v4](https://tailwindcss.com/) (loaded through the browser CDN, so no build step is needed)

## Tailwind Utilities Used

- **Layout**: `flex`, `flex-col`, `items-center`, `justify-center`
- **Spacing**: `p-8`, `px-3`, `my-2`, `mt-32`, `mx-10`
- **Sizing**: `w-[530px]`, `w-1/4`, `h-14`, `h-10`, `w-fit`
- **Colors**: `bg-white`, `bg-gray-200`, `bg-blue-600`, `bg-green-500`
- **Borders and shape**: `border`, `border-gray-300`, `rounded-md`, `rounded-xl`
- **Interaction**: `hover:bg-blue-700`, `hover:bg-green-600`, `hover:underline`, `outline-blue-400`, `cursor-pointer`
- **Positioning**: `relative`, `absolute`, `-bottom-12`

## Project Structure

```
Facebook-Login-Page/
├── index.html
├── fb.png
├── Favicon.webp
└── README.md
```

## How to View

Open `index.html` in your browser. An internet connection is needed because Tailwind loads from a CDN.

## Screenshot

_Add a screenshot of the login page here._

```markdown
![Facebook Login Page](screenshot.png)
```

## What I Learned

- Building a page layout with Tailwind utility classes instead of writing custom CSS
- Centering content using Flexbox
- Adding hover and focus states with variants such as `hover:` and `outline-`
- Using arbitrary values like `w-[530px]`
- Positioning an element under a card with `relative` and `absolute`

## Future Improvements

- Make the layout responsive for tablets and phones
- Add the sign-up form that opens from "Create New Account"
- Add form validation with JavaScript
- Add the footer with language and policy links like the original page

## Author

**Abhinav Tomar**
GitHub: [@abhinavtomar856-droid](https://github.com/abhinavtomar856-droid)
