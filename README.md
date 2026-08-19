# Login Form Project

A responsive authentication interface built with HTML, CSS, and vanilla JavaScript. The project includes a welcome-back login page and a create-account registration page, both styled with a shared visual design and reusable form components.

## Key Features

### Login Page

- Email and password input fields with browser validation.
- Floating labels for a clear, compact form layout.
- Show and hide password functionality using the eye icon.
- Remember-me checkbox and forgot-password link.
- Social sign-in interface for Google, Facebook, and Apple.
- Link to the registration page for new users.

### Sign-Up Page

- Full name, email address, phone number, and password fields.
- Phone number validation requiring 10 to 14 digits.
- Required Terms & Conditions confirmation.
- Show and hide password functionality.
- Loading state displayed while registration details are submitted.
- Social registration interface for Google, Facebook, and Apple.
- Link back to the login page for existing users.

### Design and User Experience

- Responsive layout for desktop and mobile screens.
- Shared styling between login and registration pages.
- Floating input labels and focus states.
- Animated decorative blob graphics.
- Consistent buttons, spacing, borders, shadows, and typography.
- Google Fonts integration using Montserrat.

## File Structure

```text
Login Form Project/
├── index.html          # Login page
├── signup.html         # Registration page
├── README.md           # Project documentation
└── assets/
		├── style.css       # Shared styles for both pages
		├── apple.svg       # Apple social icon
		├── blob.svg        # Decorative form graphic
		├── facebook.svg    # Facebook social icon
		└── google.svg      # Google social icon
```

## Technologies Used

- **HTML5** - Provides the page structure, forms, labels, and navigation.
- **CSS3** - Handles responsive layout, visual styling, floating labels, animations, and transitions.
- **JavaScript** - Implements password visibility toggling, the registration loading state, and registration status handling.
- **Google Fonts** - Provides the Montserrat typeface.

## Setup and Installation

This project is a static website and does not require a build tool, package manager, or server-side runtime.

### 1. Clone or download the project

Place the project folder on your computer, or clone it from your source repository:

```bash
git clone <repository-url>
cd "Login Form Project"
```

Replace `<repository-url>` with the URL of your repository.

### 2. Run the project locally

Choose either of the following options:

- Open `index.html` directly in a web browser.
- Serve the folder with a local development server. For example, if Python is installed:

	```bash
	python -m http.server 8000
	```

	Then open [http://localhost:8000](http://localhost:8000) in your browser.

### 3. Navigate between pages

- Login page: `index.html`
- Registration page: `signup.html`

The registration form currently submits to the external webhook configured in `signup.html`. Update the form `action` URL before using the project with a different backend or production service.

## Usage Notes

- The login form is currently a front-end interface and does not authenticate users by itself.
- The social sign-in buttons are visual controls and require provider integrations to become functional.
- A browser with JavaScript enabled is required for password visibility toggling and the registration loading behavior.

## License

No license has been specified for this project. Add a license file and update this section before distributing the project publicly.
